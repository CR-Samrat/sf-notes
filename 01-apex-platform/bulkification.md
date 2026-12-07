# Bulkification

> Month 1 · Apex and platform depth · Priority: High
> **Last reviewed:** December 7, 2026 · **Confidence (1-5):** 4

## 1. In one line
Bulkification is writing Apex code so it processes **lists or maps of records in a single transaction** rather than one record at a time—protecting your code from hitting Salesforce's multi-tenant Governor Limits during Data Loader runs, API batches, or mass UI edits.

## 2. My explanation
Because Salesforce runs on a shared multi-tenant cloud, no single org is allowed to hog CPU, database queries, or memory. Whenever a user saves 1 record in the UI, `Trigger.new` has 1 item—so sloppy code with a SOQL query inside a `for` loop seems to work fine. The moment someone uploads 200 records via Data Loader, updates records via an integration API, or runs a Flow/Batch job, `Trigger.new` holds up to 200 records per chunk. If your query or DML sits inside the loop, Salesforce throws an uncatchable `LimitException` (`Too many SOQL queries: 101`) and rolls back the entire transaction.

To prevent this, we follow a **Collect → Query → Map → Process → DML** pattern: gather all needed IDs first, run **one** SOQL query outside the loop, store results in a `Map<Id, SObject>` for instant $O(1)$ lookup, build a list or map of records to insert/update, and run **one** DML statement at the end.

## 3. What to cover
- [x] Collections (`Set`, `List`, `Map`) instead of loops with SOQL/DML
- [x] Maps for $O(1)$ lookups (avoiding nested `for` loops that burn CPU time)
- [x] One trigger handler per object (centralized execution order and static recursion control)
- [x] **Batching / Chunking & Partial Success (`Database.insert/update(..., false)`)**
- [x] **Async & Integration Bulkification** (Queueable chaining, Batch Apex, Composite/Bulk API, Invocable Apex for Flows)
- [x] **Heap Size & Selective Queries** (preventing memory crashes on huge datasets)

## 4. Key facts
| Item | Value / Rule | Notes |
|---|---|---|
| **Trigger Chunk Size** | **200 records** max per trigger execution | A 1,000-record Data Loader job fires your trigger **5 separate times** (200 each) within the same transaction or across batches depending on API/batch settings. |
| **Synchronous SOQL Limit** | **100 queries** per transaction | Async limit is **200**. Always aim for 1 query per object type, never inside a loop. |
| **SOQL Rows Retrieved** | **50,000 rows** max per transaction | Filter with `WHERE Id IN :recordIds` and only select fields you actually use. |
| **DML Statements Limit** | **150 DML statements** per transaction | Counts `insert`, `update`, `upsert`, `delete`, `undelete`, `merge`, `Database.*`, and `EventBus.publish`. |
| **DML Rows Limit** | **10,000 rows** max per transaction | Total records processed across all DML calls in one transaction. |
| **CPU Time Limit** | **10,000 ms** (Sync) / **60,000 ms** (Async) | Nested `for` loops ($O(N^2)$) kill CPU time even with zero SOQL/DML inside them. Use `Map` ($O(1)$). |
| **Heap Size Limit** | **6 MB** (Sync) / **12 MB** (Async) | Don't hold massive lists in memory unnecessarily; use SOQL `for` loops (`for (Account a : [SELECT...])`) for large datasets. |
| **Invocable Apex (`@InvocableMethod`)** | Accepts `List<Request>` and returns `List<Response>` | Flows automatically bulkify interviews—your Apex method receives a list of inputs and MUST return a list of the exact same size and order. |

## 5. Code

**Bad version (Classic Anti-Patterns: SOQL in loop, DML in loop, Nested loop CPU trap):**

```apex
// ❌ FAILS AT 101+ RECORDS (LimitException) & BURNS CPU TIME
trigger OpportunityTrigger on Opportunity (after update) {
    for (Opportunity opp : Trigger.new) {
        // 1. SOQL inside loop -> Crashes at 101 records
        Account parentAcc = [SELECT Id, Rating FROM Account WHERE Id = :opp.AccountId LIMIT 1];
        
        if (opp.Amount > 100000 && opp.StageName == 'Closed Won') {
            parentAcc.Rating = 'Hot';
            // 2. DML inside loop -> Crashes at 151 records & causes recursion
            update parentAcc;
        }
    }
}
```

**Fixed version (Production-ready: Collect → Query → Map → Process → DML):**

```apex
// ✅ HANDLES 1 OR 200 RECORDS WITH 1 SOQL AND 1 DML
public with sharing class OpportunityTriggerHandler {
    
    public static void handleAfterUpdate(List<Opportunity> newOpps, Map<Id, Opportunity> oldOppMap) {
        Set<Id> accountIdsToQuery = new Set<Id>();

        // STEP 1: Filter only records where relevant fields actually changed
        for (Opportunity opp : newOpps) {
            Opportunity oldOpp = oldOppMap.get(opp.Id);
            if (opp.AccountId != null 
                && opp.StageName == 'Closed Won' 
                && opp.Amount > 100000
                && (opp.StageName != oldOpp.StageName || opp.Amount != oldOpp.Amount)) {
                accountIdsToQuery.add(opp.AccountId);
            }
        }

        // Guard clause: Exit early if nothing qualifies (saves SOQL)
        if (accountIdsToQuery.isEmpty()) {
            return;
        }

        // STEP 2: Single SOQL query into a Map for O(1) lookup
        Map<Id, Account> accountsToUpdateMap = new Map<Id, Account>(
            [SELECT Id, Rating FROM Account WHERE Id IN :accountIdsToQuery]
        );

        // STEP 3: Update values in memory (no DML yet)
        for (Account acc : accountsToUpdateMap.values()) {
            if (acc.Rating != 'Hot') {
                acc.Rating = 'Hot';
            } else {
                // Remove records that don't actually need a DB update
                accountsToUpdateMap.remove(acc.Id);
            }
        }

        // STEP 4: Single DML outside the loop
        if (!accountsToUpdateMap.isEmpty()) {
            update accountsToUpdateMap.values();
        }
    }
}
```

## 6. Gotchas
- **Nested Loops ($O(N^2)$ CPU Timeout):** Candidates remove SOQL from loops, then put a `for (Contact c : allContacts)` inside `for (Account a : Trigger.new)`. With 200 Accounts × 5,000 Contacts = 1,000,000 iterations, you hit the **10,000 ms CPU limit**. Always group child records into `Map<Id, List<Contact>>`.
- **Duplicate IDs in DML List (`System.ListException: Duplicate id in list`):** If two Opportunities belong to the *same* Account and you add `new Account(Id = opp.AccountId)` to a `List<Account>` twice, `update accList` crashes. Always deduplicate using a **`Map<Id, Account>`** before running DML.
- **Broken Static Boolean Recursion Flags (`isFirstRun = true`):** If you use a single `public static Boolean hasRun = false;` flag to stop trigger recursion, and a user uploads **400 records**, chunk 1 (records 1–200) sets `hasRun = true`, and **chunk 2 (records 201–400) gets skipped completely!** Use a `Set<Id>` of already-processed record IDs per operation instead.
- **Uncatchable `LimitException`:** You cannot wrap SOQL/DML in `try { ... } catch (LimitException e)` to recover—Salesforce immediately terminates the transaction. You must check `Limits.getQueries()` / `Limits.getLimitQueries()` *before* executing if building dynamic frameworks.
- **Platform Events & Flows share your transaction:** Publishing a Platform Event counts toward the 150 DML limit. Record-Triggered Flows running in the same transaction share the exact same 100 SOQL / 150 DML pool as your Apex triggers.

## 7. Interview Q&A

**Q1: Explain bulkification from basic to advanced, and how you handle a scenario where one bad record shouldn't fail the entire batch.**
**A1 (2-minute answer):**
"At a basic level, bulkification means designing Apex to handle collections of records—typically up to 200 per trigger chunk—rather than single records, so we never hit Salesforce's multi-tenant Governor Limits like 100 SOQL queries or 150 DML statements per transaction.

In practice, I follow a strict five-step pattern: first, filter `Trigger.new` by comparing against `Trigger.oldMap` so I only process records where relevant fields changed. Second, collect parent or lookup IDs into a `Set<Id>`. Third, run one SOQL query using `WHERE Id IN :setIds` directly into a `Map<Id, SObject>`. Fourth, process business logic in memory using `Map` lookups to keep time complexity at $O(N)$ instead of $O(N^2)$ nested loops, and store records to update in a `Map<Id, SObject>` to prevent duplicate ID exceptions. Finally, execute a single DML operation outside all loops.

At an advanced level, if we are processing bulk data where partial success is required—like an integration sync or batch job—standard `update list` rolls back everything if one record fails a validation rule. Instead, I use **`Database.update(records, false)`**, iterate over the returned `Database.SaveResult[]` array, inspect `sr.isSuccess()`, and log `sr.getErrors()` into a custom Error Log object without blocking valid records. I also ensure recursion guards track `Set<Id>` rather than a simple static boolean, so multi-chunk transactions over 200 records don't skip chunks 2 and 3."

---

**Q2: Your trigger has zero SOQL and zero DML inside loops, yet it still fails with `Apex CPU time limit exceeded` during bulk loads. Why, and how do you fix it?**
**A2:**
"That usually happens because of hidden $O(N^2)$ complexity or heavy recursive execution:
1. **Nested `for` loops:** Iterating over a queried list of child records inside the `Trigger.new` loop. **Fix:** Pre-group child records into a `Map<Id, List<Child__c>>` in a single pass before the main loop.
2. **Repeated `Schema.getGlobalDescribe()` calls:** Calling `Schema.getGlobalDescribe()` inside a loop or helper method is notoriously slow in Apex. **Fix:** Cache describe results in a `static` map or use `Type.forName()` / `SObjectType` tokens directly.
3. **Unfiltered trigger execution:** Running logic on every update even when irrelevant fields changed, or re-triggering workflows/flows. **Fix:** Check `Trigger.oldMap` early and exit immediately if target fields didn't change."

---

**Q3: How do you bulkify an `@InvocableMethod` called from a Salesforce Flow?**
**A3:**
"When a Flow runs in bulk (e.g., triggered by a mass update of 200 records), Salesforce groups all Flow interviews and invokes the `@InvocableMethod` **once**, passing a `List<Request>` of size 200. 
To bulkify it properly:
1. Never query or run DML inside the loop iterating over `List<Request>`.
2. Collect all input parameters first, run bulk SOQL/DML once, and map results back to each request.
3. **Critical rule:** The returned `List<Response>` must have the **exact same number of elements in the exact same order** as the input `List<Request>`—even if a particular record had nothing to do (insert an empty `Response` object at that index), otherwise the Flow throws a runtime mismatch error."

---

**Q4: How do you handle datasets larger than 50,000 records (SOQL limit) or 10,000 DML rows?**
**A4:**
"Once a single transaction needs to read over 50,000 rows or write over 10,000 rows, synchronous bulkification isn't enough—we shift to asynchronous chunking:
- **Batch Apex (`Database.Batchable`):** Uses `Database.getQueryLocator` (supports up to **50 million** records) and breaks execution into fresh transactions of 200 records each (configurable up to 2,000), resetting Governor Limits for every `execute()` chunk.
- **SOQL `for` Loops (`for (List<Account> chunk : [SELECT ...])`):** Queries records in batches of 200 using internal query cursors (`queryMore`), keeping heap size low instead of loading 50,000 SObjects into memory at once.
- **Queueable Chaining:** If processing large API payloads or complex dependencies, process a safe slice of records in one Queueable job and enqueue the next slice with the remaining items."

## 8. References and my repos
- **Docs / Trailhead:**
  - [Apex Developer Guide: Execution Governors and Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm)
  - [Trailhead: Apex Triggers — Bulk Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers/apex_triggers_bulk)
  - [Salesforce Architect: Record-Triggered Automation Decision Guide](https://architect.salesforce.com/decision-guides/trigger-automation)