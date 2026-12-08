# Trigger Framework

> Month 1 · Apex and platform depth · Priority: High  
> **Last reviewed:** December 9, 2026 · **Confidence (1-5):** (rate after explaining aloud without notes)

## 1. In one line

A Trigger Framework is a standardized architectural pattern that keeps triggers logic-free ("logicless triggers") by routing all execution to dedicated Apex Handler classes—giving you strict control over execution order, recursion prevention, dynamic bypasses, and clean testability.

## 2. My explanation

In Salesforce, if you write business logic directly inside `.trigger` files or create multiple triggers on the same object (like `AccountTrigger1` and `AccountTrigger2`), Salesforce **does not guarantee which trigger runs first**. Even worse, logic inside triggers cannot be reused easily, becomes impossible to unit test in isolation, and quickly turns into spaghetti code as the org grows.

To solve this, we follow the **One Trigger Per Object** rule. The trigger itself acts strictly as a traffic cop—it checks the context (`Trigger.isBefore`, `Trigger.isAfter`, `Trigger.isInsert`, `Trigger.isUpdate`, `Trigger.isDelete`, `Trigger.isUndelete`) and delegates the work to a **Trigger Handler class**. A mature framework also includes a **Base Virtual Class** (so every handler inherits standard methods and only overrides the events it actually needs), **Recursion Control** (so an `after update` doesn't accidentally re-trigger itself endlessly), and **Bypass Switches** (using Custom Metadata or Custom Permissions so admins/integrations can turn off triggers during massive data migrations without deploying code).

## 3. What to cover

* [x] **One trigger per object** (guaranteed execution order)
* [x] **Handler pattern & Base Virtual Class** (logicless triggers, clean context routing)
* [x] **Recursion guards** (`Set<Id>` per context vs. broken `Boolean` flags)
* [x] **Bypass switches** (Custom Metadata / Custom Permissions / Static Apex bypasses)
* [x] **Trigger Context Variables** (`Trigger.new`, `Trigger.old`, `Trigger.newMap`, `Trigger.oldMap`, `Trigger.operationType`)
* [x] **Domain / Service Layer separation** (keeping handlers thin in large enterprise orgs)

## 4. Key facts

| Item | Value / Rule | Notes |
|---|---|---|
| **One Trigger Per Object** | **1 `.trigger` file** per SObject | Salesforce executes multiple triggers on the same object in **random/unpredictable order**. One trigger guarantees exact top-to-bottom sequence. |
| **Trigger Context Availability** | `Trigger.new` is **null** in `delete`; `Trigger.old` is **null** in `insert` | `Trigger.newMap` is **null** in `before insert` because record IDs aren't generated until Step 7 (Transient Save). |
| **Cleanest Context Switch** | `switch on Trigger.operationType` | Introduced in Summer '18 (`BEFORE_INSERT`, `AFTER_UPDATE`, etc.)—much cleaner and less error-prone than nested `if/else` blocks. |
| **Recursion Guard Best Practice** | Use **`Set<Id>`** per trigger event | Never use a single `static Boolean isFirstRun = true`—it breaks bulk batches over 200 records! |
| **Admin / Integration Bypass** | **Custom Permissions** or **Custom Metadata** | Allows turning off triggers for Data Loader users or specific profiles/integrations via configuration (no code deployment needed). |
| **Static Test Bypass** | `TriggerHandler.bypass('AccountTriggerHandler')` | Lets unit tests insert prerequisite test data (e.g., 50 Accounts) fast without firing heavy trigger logic until the actual test runs. |
| **Trigger Context Read-Only Rule** | `Trigger.new` is **read-only** in `after` triggers | Trying to modify `acc.Name = 'X'` inside an `after update` throws `System.FinalException: Record is read-only`. You must query/instantiate new records and run explicit DML. |

## 5. Code

**Bad version (Multiple triggers, logic inside trigger, broken boolean recursion flag):**

```apex
// ❌ ANTI-PATTERN 1: Logic directly in trigger + unpredictable order if another trigger exists
trigger AccountTrigger on Account (before insert, after update) {
    // ❌ ANTI-PATTERN 2: Static boolean skips records 201-400 in bulk uploads!
    if (RecursionHelper.hasRun) {
        return;
    }
    RecursionHelper.hasRun = true;

    if (Trigger.isBefore && Trigger.isInsert) {
        for (Account acc : Trigger.new) {
            if (acc.Industry == null) {
                acc.Industry = 'Technology';
            }
        }
    }
    if (Trigger.isAfter && Trigger.isUpdate) {
        // Direct SOQL/DML mixed into trigger file -> hard to maintain & test
        List<Contact> cons = [SELECT Id FROM Contact WHERE AccountId IN :Trigger.newMap.keySet()];
        // ...
    }
}
```

**Fixed version (Enterprise Base `TriggerHandler` + Logicless Trigger + Clean Object Handler):**

```apex
// ✅ PART 1: Reusable Base TriggerHandler (Virtual Class)
public virtual class TriggerHandler {
    // Static set to dynamically bypass handlers in Apex/Tests
    @TestVisible
    private static Set<String> bypassedHandlers = new Set<String>();

    public static void bypass(String handlerName) {
        bypassedHandlers.add(handlerName);
    }

    public static void clearBypass(String handlerName) {
        bypassedHandlers.remove(handlerName);
    }

    public void run() {
        String handlerName = String.valueOf(this).substring(0, String.valueOf(this).indexOf(':'));

        // Check programmatic bypass OR Custom Permission bypass (e.g., Bypass_All_Triggers)
        if (bypassedHandlers.contains(handlerName) || FeatureManagement.checkPermission('Bypass_All_Triggers')) {
            return;
        }

        // Route cleanly using Trigger.operationType
        switch on Trigger.operationType {
            when BEFORE_INSERT { this.beforeInsert(); }
            when BEFORE_UPDATE { this.beforeUpdate(); }
            when BEFORE_DELETE { this.beforeDelete(); }
            when AFTER_INSERT  { this.afterInsert(); }
            when AFTER_UPDATE  { this.afterUpdate(); }
            when AFTER_DELETE  { this.afterDelete(); }
            when AFTER_UNDELETE { this.afterUndelete(); }
        }
    }

    // Virtual methods: Subclasses only override the events they actually need!
    protected virtual void beforeInsert() {}
    protected virtual void beforeUpdate() {}
    protected virtual void beforeDelete() {}
    protected virtual void afterInsert() {}
    protected virtual void afterUpdate() {}
    protected virtual void afterDelete() {}
    protected virtual void afterUndelete() {}
}
```

```apex
// ✅ PART 2: Logicless Trigger (1 line of code!)
trigger AccountTrigger on Account (
    before insert, before update, before delete,
    after insert, after update, after delete, after undelete
) {
    new AccountTriggerHandler().run();
}
```

```apex
// ✅ PART 3: Specific Object Handler with Typecasting & Set<Id> Recursion Guard
public with sharing class AccountTriggerHandler extends TriggerHandler {
    private List<Account> newAccounts;
    private Map<Id, Account> oldAccountMap;

    // Safe recursion guard: tracks specific record IDs per operation
    private static Set<Id> processedAfterUpdateIds = new Set<Id>();

    public AccountTriggerHandler() {
        this.newAccounts = (List<Account>) Trigger.new;
        this.oldAccountMap = (Map<Id, Account>) Trigger.oldMap;
    }

    protected override void beforeInsert() {
        for (Account acc : this.newAccounts) {
            if (String.isBlank(acc.Rating)) {
                acc.Rating = 'Warm';
            }
        }
    }

    protected override void afterUpdate() {
        List<Account> recordsToProcess = new List<Account>();
        for (Account acc : this.newAccounts) {
            if (!processedAfterUpdateIds.contains(acc.Id)) {
                processedAfterUpdateIds.add(acc.Id);
                recordsToProcess.add(acc);
            }
        }
        if (!recordsToProcess.isEmpty()) {
            // Delegate complex business logic to a Service class
            AccountService.syncChildContacts(recordsToProcess, this.oldAccountMap);
        }
    }
}
```

## 6. Gotchas

* **The `static Boolean isFirstRun` Trap (Most Famous Interview Gotcha):** If you use a single `static Boolean` to block recursion, and someone uploads **400 records** via Data Loader, Salesforce splits it into two chunks of 200 in the same transaction. Chunk 1 sets `isFirstRun = false`, and **Chunk 2 (records 201–400) never runs at all**, silently corrupting data! Always use `Set<Id>` per event, or reset flags carefully.
* **Workflow Field Updates & Recursion:** Remember from the Order of Execution: when a Workflow Rule performs a Field Update, Salesforce re-fires `before update` and `after update` triggers **one more time**. If your `Set<Id>` recursion guard blocks `after update` on that re-run, legitimate logic triggered by the Workflow's field change might get skipped! Often, checking *"Did the specific field I care about actually change (`newAcc.Status != oldAcc.Status`)?"* is a better guard than blindly blocking IDs.
* **Why `Trigger.newMap` is Null in `Before Insert`:** Records do not have a Salesforce `Id` until Step 7 (Transient Save). In `before insert`, `Trigger.new` exists (so you can modify field values directly without DML), `Trigger.newMap` is `null`, and `Trigger.old` / `Trigger.oldMap` are `null`.
* **Over-engineering / Fat Handlers:** If your `AccountTriggerHandler` reaches 1,500 lines of code, it becomes hard to read. In enterprise frameworks (like FFLIB / Apex Enterprise Patterns), the Trigger Handler stays thin and delegates actual business logic to **Service Classes** (e.g., `AccountService`) and queries to **Selector Classes** (e.g., `AccountSelector`).
* **Deployment Hazard with Metadata-Driven Frameworks:** Some custom frameworks store active/inactive handler switches in Custom Objects (`Trigger_Setting__c`). During unit tests, Custom Objects are invisible unless `SeeAllData=true` is used (bad practice!), causing tests to fail unless the framework defaults to "enabled" when no setting record is found or uses **Custom Metadata Types (`__mdt`)** (which *are* visible in tests).

## 7. Interview Q&A

**Q1: Why do we need a Trigger Framework in Salesforce, and what are the core components of a good one?**
**A1 (2-minute answer):**
"Salesforce does not guarantee the order of execution if you have multiple triggers on the same object, and writing logic directly inside `.trigger` files makes code untestable, tightly coupled, and impossible to reuse. A Trigger Framework enforces the **One Trigger Per Object** rule so execution order is 100% deterministic, while keeping the `.trigger` file completely logicless.

In my experience, a solid trigger framework has four core pillars:
1. **A Virtual Base `TriggerHandler` Class:** It inspects `Trigger.operationType` and routes execution to clean virtual methods like `beforeInsert()` or `afterUpdate()`. Child handlers extend this base class and only override the events they need.
2. **Bulkified Context Casting:** Inside the object handler constructor, we cast `Trigger.new` and `Trigger.oldMap` into strongly typed lists and maps once, then pass them to dedicated **Service classes** so business logic stays decoupled from trigger context variables.
3. **Smart Recursion Control:** Instead of a naive `static Boolean` flag—which breaks chunks 2 and 3 when loading more than 200 records—we check whether target fields actually changed via `oldMap` and track processed record IDs using a `Set<Id>` per trigger event.
4. **Dynamic Bypass Mechanism:** We check a **Custom Permission** (like `Bypass_Triggers`) or **Custom Metadata** inside the base `run()` method, plus provide a static `TriggerHandler.bypass()` method. This lets admins disable triggers during large data migrations without code deployments, and lets developers speed up unit test data setup."

---

**Q2: How do you bypass triggers during a massive Data Loader migration without deploying code or changing profiles manually?**
**A2:**
"I build a **Custom Permission** (e.g., `Bypass_All_Triggers` or `Bypass_Account_Trigger`) and check `FeatureManagement.checkPermission('Bypass_All_Triggers')` right at the top of the base `TriggerHandler.run()` method. 

During a data migration, an admin simply assigns a **Permission Set** containing that Custom Permission to the integration/migration user, runs the load, and removes the Permission Set afterward. Because `FeatureManagement.checkPermission()` is cached by Salesforce, it costs **zero SOQL queries** and requires zero code changes."

---

**Q3: What is the difference between modifying records in `Before` triggers vs. `After` triggers?**
**A3:**
"- **`Before` Triggers (`before insert`, `before update`):** Used for **same-record field updates and complex validations**. The record hasn't been saved to the database yet, so you modify fields directly on `Trigger.new` (e.g., `acc.Rating = 'Hot'`), and Salesforce saves those changes automatically in Step 7 with **zero extra DML statements**.
- **`After` Triggers (`after insert`, `after update`):** Used when you need the record's generated **`Id`** (on insert), or when you are **creating/updating related records** (like creating a default Task or updating child Contacts), or making async callouts. In `after` triggers, `Trigger.new` is **read-only**, so any database changes require explicit DML."

---

**Q4: How do Record-Triggered Flows fit into a modern Trigger Framework strategy?**
**A4:**
"With Salesforce's modern automation guidance, we treat **Before-Save Flows** as ideal for simple, declarative same-record updates (since they run in Step 3 before Before-Apex Triggers and are very fast), while **Apex Triggers** remain the standard for complex cross-object orchestration, heavy bulk operations, high-volume objects, and strict execution order control. 

When both exist on the same object, we coordinate them carefully—remembering that Before-Save Flows run *before* Before-Apex Triggers, while After-Apex Triggers run *before* After-Save Flows—and we share the same Custom Permission bypass switch across both Flows and Apex so a single toggle disables all automation on that object."

## 8. References and my repos

* **Docs / Trailhead:**
  * [Apex Developer Guide: Triggers and Order of Execution](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_order_of_execution.htm)
  * [Salesforce Architects: Record-Triggered Automation Guide](https://architect.salesforce.com/decision-guides/trigger-automation)
  * [Kevin O'Hara's SFDC Trigger Framework (Classic Open-Source Reference)](https://github.com/kevinohara80/sfdc-trigger-framework)