# Salesforce Order of Execution

> Month: 1 — Apex and Platform Depth . Priority: High  
> **Last reviewed**: 8 December 2026 . **Confidence (1–5):** 4

---

## 1. In one line

Salesforce Order of Execution is the sequence of platform steps that runs when a record is saved, updated, deleted, or otherwise processed.

It exists so that validations, Flows, Apex triggers, automation, and database operations happen in a predictable sequence and data stays consistent.

## 2. My explanation

When a user clicks **Save** on a record, Salesforce does not immediately make the change permanent.

Salesforce first prepares the record, runs validations and automation, provisionally saves it, and then continues with after-save processing. If everything succeeds, Salesforce commits the transaction. If an unhandled error occurs before commit, the transaction can be rolled back.

A useful way to understand the process is:

1. Salesforce loads the record and the incoming values.
2. It runs before-save automation and before triggers.
3. It validates the record and checks for duplicates.
4. It provisionally saves the record.
5. It runs after triggers and the remaining automation.
6. It calculates related roll-up values and evaluates sharing.
7. It commits the transaction.
8. It runs post-commit work, such as queued asynchronous Apex.

**Important distinction:** a record being saved provisionally is not the same as the transaction being committed.

## 3. What to cover

![Salesforce Order of Execution Flowchart](./images/Salesforce_Order_of_Execution_Cheat_Sheet.png)

*Figure: Visual representation of Salesforce Order of Execution.*

### 3.1 Standard order of execution

The following is the server-side sequence documented in the Apex Developer Guide for record `insert`, `update`, and `upsert` operations. Not every step applies to every object or request.

| Step | What Salesforce does | Simple explanation |
|---:|---|---|
| 1 | Loads the original record, or initializes it for an `upsert` | Gets the existing values where applicable. |
| 2 | Loads the incoming field values | Applies the values sent by the UI, API, or Apex. |
| 3 | Runs before-save record-triggered Flows | Updates the triggering record before it is saved. |
| 4 | Runs all `before` Apex triggers | Lets Apex validate or change the triggering record. |
| 5 | Runs most system validations again and custom validation rules | Checks required values and business rules. Some initial system checks depend on the request type. |
| 6 | Runs duplicate rules | Can block the save if a matching duplicate is found and the rule is configured to block. |
| 7 | Saves the record, but does not commit yet | The record is provisionally saved within the transaction. |
| 8 | Runs all `after` Apex triggers | The record has an ID; the triggering records are read-only in an after trigger. |
| 9 | Runs assignment rules | Applies applicable Lead or Case assignment rules. |
| 10 | Runs auto-response rules | Sends applicable automated responses, such as for Leads or Cases. |
| 11 | Runs workflow rules | Legacy automation. Workflow field updates have a special trigger re-entry behaviour. |
| 12 | Runs escalation rules | Applies applicable Case escalation rules. |
| 13 | Runs Process Builder processes and workflow-launched Flow actions | These legacy automation actions do not have a guaranteed order relative to each other. |
| 14 | Runs after-save record-triggered Flows | Can update related records and perform other actions. |
| 15 | Runs entitlement rules | Applies where entitlement management is relevant. |
| 16 | Recalculates parent roll-up summary fields, where applicable | A parent record can go through its own save procedure. |
| 17 | Recalculates grandparent roll-up summary fields, where applicable | Processing can continue up the relationship hierarchy. |
| 18 | Evaluates criteria-based sharing | Re-evaluates applicable record access. |
| 19 | Commits the transaction | All successful DML changes in the transaction are committed. |
| 20 | Runs post-commit logic | Examples include queued asynchronous Apex and asynchronous Flow paths. |

**Important notes about the sequence**

- Before-save record-triggered Flows run immediately before `before` Apex triggers.
- System validation is not one single check at one single point. Salesforce performs initial checks based on the request, then runs most system checks again after before triggers, along with custom validation rules.
- The exact initial system checks differ by request source. For example, standard UI requests have layout-related checks that API/Apex requests do not perform in the same way.
- The list above is the documented server-side sequence. Browser-side dependent-picklist validation can happen before the server-side sequence for applicable UI requests.
- During a recursive save, Salesforce skips certain steps. See the recursion section and the official guide.

### 3.2 Before-save Flow vs. Before Trigger

Both run before the record is provisionally saved.

| Before-save record-triggered Flow | Before Apex trigger |
|---|---|
| Declarative automation | Apex code |
| Runs first | Runs after before-save Flow |
| Can update fields on the triggering record through `$Record` | Can directly change fields in `Trigger.new` |
| Does not need an Update Records element to save changes to the triggering record | Does not need another DML statement to update the triggering record |
| Best for straightforward field updates | Useful for complex logic that needs Apex |

**Example:** If an Account's `Rating` should be set based on its `AnnualRevenue`, a before-save Flow or before trigger can update the field before the record is saved.

### 3.3 Before Trigger vs. After Trigger

| Before trigger | After trigger |
|---|---|
| Runs before the record is saved | Runs after the record is provisionally saved |
| Can modify fields in `Trigger.new` | Triggering records in `Trigger.new` are read-only |
| On `before insert`, the record ID is not yet available | On `after insert`, the record ID is available |
| Useful for changing or validating the triggering record | Useful for creating/updating related records or using system-populated values |

Common trigger events:

- `before insert`
- `before update`
- `before delete`
- `after insert`
- `after update`
- `after delete`
- `after undelete`

There is no `before undelete` trigger event.

### 3.4 Validation rules

Custom validation rules run after before triggers.

That means a before trigger can populate or correct a field before the custom validation rule evaluates the record.

**Example**

Suppose an Account validation rule requires `Phone`.

- A before trigger populates `Phone` when it is blank.
- The custom validation rule evaluates the resulting record.
- If the rule condition still evaluates to true, Salesforce blocks the save.

Remember: validation behaviour depends on the request source and the type of validation. Do not describe every system validation as if it runs only once.

### 3.5 Workflow field update and trigger re-entry

This is a classic interview topic.

Suppose an Account is updated and a workflow rule performs a field update.

Salesforce then:

1. Updates the record again.
2. Runs system validations again.
3. Runs `before update` triggers again.
4. Runs `after update` triggers again.

This trigger re-entry happens **one additional time only** for that workflow field update.

Important details for this special workflow field-update cycle:

- It does not rerun custom validation rules.
- It does not rerun duplicate rules.
- It does not rerun record-triggered Flows.
- It does not rerun Process Builder processes or escalation rules as part of this special cycle.
- The second trigger execution is an update execution even if the original save was an insert.
- In the re-entry trigger execution, `Trigger.old` can still represent the values before the original update, not the intermediate values before the workflow field update.

Workflow Rules and Process Builder are legacy automation tools. For new automation, Salesforce recommends Flow Builder.

### 3.6 Flow execution order

There are different types of record-triggered Flow paths:

- **Before-save path:** runs before before Apex triggers. Best for updating fields on the record that triggered the Flow.
- **After-save path:** runs after the record is saved and after the workflow/legacy automation stage in the standard sequence. Useful for related records and actions that need the saved record.
- **Asynchronous path:** runs after the original transaction commits, in a separate transaction.
- **Scheduled path:** runs at a scheduled time rather than as part of the immediate synchronous save sequence.

**Controlling the order of record-triggered Flows**

Salesforce provides a **Trigger Order** value for before-save or after-save record-triggered Flows on the same object and in the same group.

- Values range from `1` to `2,000`.
- Lower values run first within the applicable group.
- Flows with the same order value run alphabetically by Flow API name.
- Trigger Order cannot move an after-save Flow ahead of a before-save Flow or an Apex trigger.
- It does not control the order of every type of Flow or every automation in the transaction.

### 3.7 Roll-up summary fields

A roll-up summary field calculates values from child records and displays the result on the parent.

**Example**

- Account is the parent.
- Opportunity is the child.
- Account has a roll-up summary field that totals Opportunity Amount.
- When a qualifying Opportunity change occurs, Salesforce recalculates the Account's roll-up summary field.
- The parent can go through its own save procedure.
- If applicable, a grandparent roll-up can also be recalculated.

Roll-up processing happens before the original transaction commits.

### 3.8 Save vs. commit

| Provisional save | Commit |
|---|---|
| Happens at step 7 | Happens at step 19 |
| Record is saved within the transaction | The transaction's DML changes are finalized |
| After triggers and later automation still have to run | Post-commit work can begin |
| A later failure can still roll back the transaction | A later, separate transaction cannot undo this commit automatically |

A simple example:

An Account is provisionally saved. An after trigger then attempts to insert a related record. If that insert throws an unhandled exception and the error is not handled, the transaction can roll back, including the Account save.

### 3.9 Post-commit operations

Post-commit logic runs after the original transaction has committed.

Examples include:

- Queueable Apex jobs
- `@future` methods
- Asynchronous paths in record-triggered Flows
- Email sending and other post-commit processing

Asynchronous Apex runs in a separate transaction and has its own governor-limit context.

Do not assume that every action that sounds asynchronous is automatically post-commit; understand the specific mechanism being used.

### 3.10 Recursion: where it comes from

Recursion happens when an automation performs DML that causes another save operation, which invokes automation again.

Example:

1. An Account is updated.
2. Its after-update trigger runs.
3. The trigger updates the same Account using DML.
4. That DML starts another Account save procedure.
5. The trigger can run again.

Other possible sources include:

- An after-save Flow updates its triggering record.
- A trigger updates a related record that has its own automation.
- Multiple Flows and triggers update each other's records.
- Workflow field updates cause the documented additional trigger execution.

**How to reduce recursion**

- Use before-save Flows or before triggers to change fields on the triggering record.
- Compare old and new values before doing work.
- Use `Trigger.oldMap` to detect meaningful changes.
- Use a static `Set<Id>` or another carefully designed transaction-scoped guard when appropriate.
- Make automation idempotent: running it more than once should not produce incorrect duplicate effects.
- Avoid unnecessary DML and avoid updating records when the relevant values have not changed.
- Design for bulk operations; do not rely on a single static Boolean as the only recursion control.

**Important:** A static Boolean can accidentally skip records in bulk or later trigger invocations in the same transaction. Recursion control should match the actual business operation and trigger context.

### 3.11 What happens when an error occurs?

- If a validation rule blocks the record, the save does not proceed normally.
- If a duplicate rule is configured to block, after triggers and later save steps are not executed for that blocked record.
- If an unhandled exception occurs during the transaction, Salesforce generally rolls back the transaction's uncommitted DML work.
- Apex can catch exceptions or use partial-success DML methods such as `Database.insert(records, false)`. In those cases, understand which records succeeded and which failed; do not assume the entire operation always rolls back.
- A post-commit asynchronous job is a separate transaction. Its failure does not undo the already committed original transaction.

## 4. Key facts

| Item | Rule | Interview note |
|---|---|---|
| Before-save Flow | Runs before before Apex triggers | Efficient for updating the triggering record |
| Before trigger | Runs before provisional save | Can modify `Trigger.new` |
| Custom validation rules | Run after before triggers | Can block the save |
| Duplicate rules | Run after custom validation rules | A blocking match stops later steps |
| Provisional save | Step 7 | Not the same as commit |
| After trigger | Runs after provisional save | Triggering records are read-only |
| Workflow field update | Can cause one additional before-update and after-update trigger execution | Special legacy behaviour |
| After-save Flow | Runs after the legacy automation stage in the documented sequence | Useful for related-record work |
| Roll-up summary | Calculated before commit | Parent/grandparent processing may occur |
| Commit | Step 19 | Finalizes the transaction's DML changes |
| Post-commit | Runs after commit | Async work uses a separate transaction |
| Multiple Apex triggers | No guaranteed order for triggers on the same object and event | Use one trigger per object with a handler pattern |
| Multiple record-triggered Flows | Trigger Order can control applicable Flow groups | Does not override the platform sequence |

## 5. Code

### Bad version: updating the triggering record from an after-update trigger

```apex
trigger AccountTrigger on Account (after update) {
    List<Account> accountsToUpdate = new List<Account>();

    for (Account acc : Trigger.new) {
        acc.Description = 'Updated by Trigger';
        accountsToUpdate.add(acc);
    }

    update accountsToUpdate;
}
```

**What is wrong?**

1. `Trigger.new` records are read-only in an after trigger, so assigning to `acc.Description` causes an error.
2. The trigger performs DML on the same records that caused it to run.
3. That DML starts another save procedure and can cause the trigger to run again.
4. The code can fail due to recursion or other limits even if the read-only assignment is removed.

### Fixed version: use a before-update trigger

```apex
trigger AccountTrigger on Account (before update) {
    for (Account acc : Trigger.new) {
        Account oldAcc = Trigger.oldMap.get(acc.Id);

        if (acc.Name != oldAcc.Name) {
            acc.Description = 'Name was changed';
        }
    }
}
```

**Why is this better?**

- A before trigger can modify the records in `Trigger.new`.
- No extra DML statement is needed to save those field changes.
- Comparing old and new values avoids doing unnecessary work.

This is a small learning example. In a production codebase, keep trigger logic in handler classes and make it bulk-safe.

## 6. Gotchas and interview traps

- [ ] Before-save Flows execute before before Apex triggers.
- [ ] Custom validation rules run after before triggers.
- [ ] System validation has multiple checks; some are repeated after before triggers.
- [ ] An after trigger runs after provisional save, not after transaction commit.
- [ ] `Trigger.new` is read-only in after triggers.
- [ ] `after insert` has access to the new record ID.
- [ ] Workflow field updates can cause one additional before-update and after-update trigger execution.
- [ ] The workflow field-update re-entry is a special case; do not assume all automation reruns.
- [ ] Multiple Apex triggers on the same object and event have no guaranteed execution order.
- [ ] Record-triggered Flow Trigger Order only controls eligible Flows on the same object and within the same before-save or after-save group.
- [ ] DML inside a trigger or Flow can start another save procedure for the affected record.
- [ ] A transaction can contain multiple DML operations but commits them together.
- [ ] A failure before commit can roll back uncommitted work.
- [ ] Asynchronous Apex runs after commit in a separate transaction.
- [ ] During a recursive save, Salesforce skips documented steps 9 through 17 of the standard sequence (assignment rules through grandparent roll-up processing).
- [ ] A static Boolean recursion guard can be unsafe in bulk scenarios.
- [ ] Always design triggers and Flows for bulk processing.

## 7. Interview Q&A

### Q1. What is Salesforce Order of Execution?

**Answer (2-minute version):**

Salesforce Order of Execution is the sequence of platform operations that takes place when a record is saved. It defines when Flows, Apex triggers, validation rules, workflow rules, and other automation execute.

For example, Salesforce first loads the record and incoming values, then runs before-save Flows and before triggers. It performs validation and duplicate checks, provisionally saves the record, and runs after triggers and other automation. It then processes roll-ups and sharing, commits the transaction, and executes post-commit work.

Understanding this sequence helps developers avoid unexpected behaviour, recursion, and conflicts between different automation tools.

### Q2. What is the difference between before trigger and after trigger?

**Answer:**

A before trigger runs before the record is provisionally saved. We use it to validate or modify fields on the triggering record. We can update `Trigger.new` directly without performing another DML operation.

An after trigger runs after the record is provisionally saved. The triggering records are read-only, but the record ID and system-populated values are available. We commonly use after triggers to create or update related records.

### Q3. Does an after trigger mean the record is committed?

**Answer:**

No. An after trigger runs after the record is provisionally saved, but the transaction has not yet committed. Salesforce still has automation, roll-up calculations, and sharing evaluation to perform. If an unhandled error occurs before commit, the transaction can be rolled back.

### Q4. What happens when a workflow rule performs a field update?

**Answer:**

A workflow field update causes Salesforce to update the record again. Salesforce performs system validation again and invokes the before-update and after-update triggers one additional time. This happens even if the original operation was an insert.

This special re-entry does not rerun custom validation rules, duplicate rules, record-triggered Flows, or Process Builder processes.

### Q5. What is recursion in Salesforce? How can you prevent it?

**Answer:**

Recursion happens when automation updates a record and that update invokes the same automation again. For example, an after-update trigger updates the same Account using DML, causing another update operation and another trigger execution.

We can reduce recursion by using before triggers for changes to the triggering record, comparing old and new values, using transaction-scoped guards where appropriate, and making automation idempotent.

### Q6. What is the difference between save and commit?

**Answer:**

A provisional save writes the record as part of the current transaction, but the transaction is not finalized. Commit finalizes the transaction's DML changes. After triggers run after provisional save but before commit. Post-commit logic runs after commit.

### Q7. Can we control the order of multiple Apex triggers on the same object?

**Answer:**

No. Salesforce does not guarantee the execution order of multiple triggers for the same object and event. A common best practice is to have one trigger per object and delegate the work to handler classes, where we control the order of method calls.

### Q8. Can we control the order of multiple record-triggered Flows?

**Answer:**

Yes. Salesforce provides a Trigger Order property for eligible before-save and after-save record-triggered Flows on the same object. The value ranges from 1 to 2,000. Lower values run first within the applicable group. This does not override the overall platform order of execution.

### Q9. What happens if an exception occurs in an after trigger?

**Answer:**

If an unhandled exception occurs during the transaction, Salesforce rolls back the transaction's uncommitted DML work. This can include the original record save and related-record changes made earlier in the same transaction.

If the exception is caught or partial-success DML is used, the outcome can be different, so we must inspect the actual error-handling approach.

### Q10. Why use a before-save Flow for simple field updates?

**Answer:**

A before-save Flow can update fields on the triggering record without an additional Update Records operation. It runs before before Apex triggers and is generally a good choice for straightforward field updates. For more complex logic, Apex or an after-save Flow may be more appropriate.

### Q11. What happens when a Flow or trigger performs DML on another record?

**Answer:**

The affected record goes through its own save procedure. Its applicable validations, Flows, triggers, and other automation can execute. This is why automation on related objects can interact and sometimes cause recursion.

### Q12. What happens to asynchronous Apex if the original transaction rolls back?

**Answer:**

Post-commit asynchronous work is not executed as a successful post-commit action if the original transaction does not commit. If the original transaction commits and the asynchronous job later fails, that failure does not automatically roll back the original transaction.

## 8. References and my repos

### Official Salesforce documentation

- [Apex Developer Guide — Triggers and Order of Execution](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-triggers-order-of-execution.html)
- [Salesforce Help — Before-Save Record-Triggered Flows](https://help.salesforce.com/s/articleView?id=platform.flow_concepts_trigger_record.htm&language=en_US)
- [Salesforce Help — Define the Run Order of Record-Triggered Flows](https://help.salesforce.com/s/articleView?id=sf.flow_task_trigger_run_order.htm&language=en_US&type=5)
- [Salesforce Help — Process Order for Automation Rules and Apex Triggers](https://help.salesforce.com/s/articleView?id=000005694&language=en_US&type=1)