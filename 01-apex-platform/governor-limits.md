# Governor limits

> Month 1 · Apex and platform depth · Priority: High  
> **Last reviewed:** 2026-12-01 · **Confidence (1-5):** 4

---

## 1. In one line
It is a Runtime resource boundary which is enforced by the Salesforce multi-tenant execution engine over each indivudial Apex transaction so that no single tenant can monopolize shared CPU, memory, or database resources.

---

## 2. My explanation
Because Salesforce runs thousands of customer orgs on shared infrastructure (multi-tenant architecture), one badly written trigger or infinite loop in Org A could starve Org B of database connections, CPU cycles, or RAM. To guarantee predictable performance for everyone, Salesforce acts like a strict referee: every time a transaction starts (a button click, record save, API call, or scheduled job), Salesforce hands it a fixed budget of queries, DML operations, CPU time, and heap memory. 

If your code exceeds any single limit during that transaction, Salesforce immediately throws an **uncatchable `LimitException`** and rolls back the entire transaction—meaning partial data is never left behind. Designing around governor limits isn't about "tricking" the platform; it's about thinking in sets (collections) instead of individual records, deferring heavy work asynchronously, and only querying or holding in memory what you strictly need.

---

## 3. What to cover
- [x] Per-transaction limits: SOQL (100 sync / 200 async)
- [x] DML (150)
- [x] Rows queried (50k)
- [x] DML rows (10k)
- [x] Callouts (100)
- [x] CPU time (10s sync / 60s async)
- [x] Heap (6MB sync / 12MB async)
- [x] Know why each exists and how to design around it
- [x] Runtime monitoring via the `Limits` class & `Test.startTest()` / `Test.stopTest()`
- [x] Advanced patterns: SOQL For Loops, `Database.Stateful` / Batch Apex, Platform Events, and `Queueable` chaining

---

## 4. Key facts

### Core Per-Transaction Governor Limits
| Resource / Limit | Synchronous Limit | Asynchronous Limit | Why It Exists | How to Design Around It |
| :--- | :--- | :--- | :--- | :--- |
| **Total SOQL Queries** | **100** | **200** | Prevents database connection pool exhaustion and excessive disk I/O. | Never query inside loops; query once into a `Map<Id, SObject>` before iterating; cache static/reference data in a Singleton or Platform Cache. |
| **Total Records Retrieved by SOQL** | **50,000** | **50,000** | Prevents massive result sets from saturating DB bandwidth and memory. | Use selective `WHERE` clauses on indexed fields, `LIMIT`, aggregate queries (`COUNT()`, `SUM()`), or **Batch Apex** (`Database.QueryLocator` allows up to **50 million** rows). |
| **Total SOSL Queries** | **20** | **20** | Full-text search indexing is computationally expensive across objects. | Consolidate multi-object searches into a single `FIND` query returning multiple sObject lists. |
| **Total Records Retrieved by SOSL** | **2,000** | **2,000** | Caps search engine result payload sizes. | Narrow search groups (`IN NAME FIELDS`), filter with `WHERE` per object inside `RETURNING`. |
| **Total DML Statements** | **150** | **150** | Prevents excessive database locks, transaction log bloat, and cascade triggers. | Collect records into `List<SObject>` or `Map<Id, SObject>` and perform one DML statement per object type outside loops. |
| **Total Records Processed by DML** | **10,000** | **10,000** | Protects row-level locking and trigger/flow execution cascades. | Chunk large data volumes into **Batch Apex** (default 200 records/chunk) or **Queueable** jobs. |
| **Maximum CPU Time** | **10,000 ms (10s)** | **60,000 ms (60s)** | Prevents runaway loops and heavy algorithmic processing from starving app servers. | Avoid nested `for` loops ($O(n^2)$); use `Map`/`Set` lookups ($O(1)$); prevent trigger recursion; consolidate Flows/Triggers. |
| **Maximum Heap Size** | **6 MB** | **12 MB** | Prevents Out-Of-Memory (OOM) crashes on shared JVM application servers. | Use **SOQL `for` loops** (streams batches of 200 records), null out large variables when done, and query only required fields. |
| **Total Callouts (HTTP / Web Service)** | **100** | **100** | Prevents external network latency from tying up Salesforce worker threads. | Batch payloads into a single bulk API call; use `@future(callout=true)` or `Queueable` with `Database.AllowsCallouts`. |
| **Max Callout Timeout (Cumulative)** | **120 seconds** | **120 seconds** | Caps total wait time across all callouts in a single transaction. | Set explicit `req.setTimeout()` values; handle slow endpoints asynchronously. |
| **Max Future Calls** | **50** | **0** (cannot call `@future` from `@future` or Batch) | Prevents exponential async queue flooding. | Prefer `Queueable` Apex over `@future` (supports complex types, job IDs, and controlled chaining). |
| **Max Queueable Jobs Added** | **50** | **1** (per executing async job) | Prevents infinite async fork-bombs. | Batch work into single Queueable jobs or use `Finalizer` (`System.Finalizer`) for safe recovery/chaining. |
| **Email Invocations (`Messaging.sendEmail`)** | **10** | **10** | Protects outbound mail relay throughput. | Pass a `List<Messaging.SingleEmailMessage>` to a single `Messaging.sendEmail()` call. |

### What Counts vs. What Does NOT Count Toward CPU Time
* **Counts toward CPU time:** Apex code execution, Formula field evaluations, Record-Triggered Flows, Validation Rules, Assignment/Auto-Response/Escalation Rules, JSON serialization/deserialization.
* **Does NOT count toward CPU time:** Database wait time (time spent waiting for SOQL/DML to return from Oracle), HTTP callout wait time (network latency waiting for external server response), `System.debug()` overhead (though excessive logging slows execution and hits log size caps).

---

## 5. Code

### A. Basic Bulkification (SOQL & DML in Loops)

**Bad version:**
```apex
// ANTI-PATTERN: Queries and DML inside a loop.
// Fails with LimitException: Too many SOQL queries: 101 if > 100 Opportunities are updated.
trigger OpportunityTrigger on Opportunity (after update) {
    for (Opportunity opp : Trigger.new) {
        if (opp.StageName == 'Closed Won') {
            // 1 SOQL per record!
            Account acc = [SELECT Id, Rating FROM Account WHERE Id = :opp.AccountId];
            acc.Rating = 'Hot';
            // 1 DML per record!
            update acc;
        }
    }
}
```

**Fixed version:**
```apex
// BULKIFIED: 1 SOQL query and 1 DML statement regardless of batch size (up to 200 records per trigger chunk).
trigger OpportunityTrigger on Opportunity (after update) {
    Set<Id> accountIds = new Set<Id>();
    
    for (Opportunity opp : Trigger.new) {
        Opportunity oldOpp = Trigger.oldMap.get(opp.Id);
        // Only process records where StageName actually changed to Closed Won
        if (opp.StageName == 'Closed Won' && oldOpp.StageName != 'Closed Won' && opp.AccountId != null) {
            accountIds.add(opp.AccountId);
        }
    }
    
    if (accountIds.isEmpty()) {
        return;
    }
    
    // Query only needed fields; Map eliminates duplicate Account updates in the same batch
    Map<Id, Account> accountsToUpdate = new Map<Id, Account>();
    for (Account acc : [SELECT Id, Rating FROM Account WHERE Id IN :accountIds]) {
        if (acc.Rating != 'Hot') {
            acc.Rating = 'Hot';
            accountsToUpdate.put(acc.Id, acc);
        }
    }
    
    if (!accountsToUpdate.isEmpty()) {
        update accountsToUpdate.values();
    }
}
```

---

### B. Intermediate: Avoiding $O(n^2)$ CPU Timeouts with Maps

**Bad version:**
```apex
// ANTI-PATTERN: Nested loops cause exponential CPU burn.
// With 2,000 Accounts and 10,000 Contacts = 20,000,000 iterations -> Apex CPU time limit exceeded!
public void assignPrimaryContactsBad(List<Account> accounts, List<Contact> contacts) {
    for (Account acc : accounts) {
        for (Contact con : contacts) {
            if (con.AccountId == acc.Id) {
                acc.Description = 'Has contact: ' + con.LastName;
                break;
            }
        }
    }
}
```

**Fixed version:**
```apex
// OPTIMIZED: O(n + m) linear time complexity using a Map for O(1) lookups.
public void assignPrimaryContactsGood(List<Account> accounts, List<Contact> contacts) {
    Map<Id, Contact> firstContactByAccountId = new Map<Id, Contact>();
    
    for (Contact con : contacts) {
        if (con.AccountId != null && !firstContactByAccountId.containsKey(con.AccountId)) {
            firstContactByAccountId.put(con.AccountId, con);
        }
    }
    
    for (Account acc : accounts) {
        Contact matchedContact = firstContactByAccountId.get(acc.Id);
        if (matchedContact != null) {
            acc.Description = 'Has contact: ' + matchedContact.LastName;
        }
    }
}
```

---

### C. Advanced: Heap Management with SOQL `for` Loops & Runtime `Limits` Guardrails

**Bad version:**
```apex
// ANTI-PATTERN: Loads all records into heap at once.
// Large text/blob fields or 40k records easily breach the 6MB synchronous heap limit.
public void processLargeDatasetBad() {
    List<Case> allCases = [SELECT Id, Subject, Description FROM Case WHERE Status = 'New'];
    for (Case c : allCases) {
        // Process case...
    }
}
```

**Fixed version:**
```apex
// OPTIMIZED: SOQL For Loop streams records in internal chunks of 200 via queryMore(),
// keeping heap memory flat and predictable. Includes runtime Limits monitoring.
public void processLargeDatasetGood() {
    List<Case> casesToUpdate = new List<Case>();
    
    for (List<Case> caseChunk : [SELECT Id, Subject, Description FROM Case WHERE Status = 'New']) {
        // Proactive limit check before continuing heavy processing
        if (Limits.getCpuTime() > (Limits.getLimitCpuTime() * 0.80)) {
            System.debug(LoggingLevel.WARN, 'Approaching 80% CPU limit; deferring remaining work.');
            break;
        }
        
        for (Case c : caseChunk) {
            c.Priority = 'Medium';
            casesToUpdate.add(c);
        }
        
        // Flush DML in safe chunks if needed to free heap references
        if (casesToUpdate.size() >= 2000) {
            update casesToUpdate;
            casesToUpdate.clear(); // Allow GC to reclaim heap memory
        }
    }
    
    if (!casesToUpdate.isEmpty()) {
        update casesToUpdate;
    }
}
```

---

### D. Advanced: Scaling Beyond 50k Query / 10k DML Limits with Batch Apex

```apex
// BATCH APEX: Bypasses the 50,000 query row limit (up to 50M rows via QueryLocator)
// and resets all governor limits fresh for every execute() chunk.
public class AccountRealignmentBatch implements Database.Batchable<SObject>, Database.Stateful {
    
    // Database.Stateful preserves instance variables across chunks (watch heap size!)
    private Integer totalProcessed = 0;
    private Integer totalFailed = 0;

    public Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator([
            SELECT Id, Industry, Rating 
            FROM Account 
            WHERE IsDeleted = false
        ]);
    }

    public void execute(Database.BatchableContext bc, List<Account> scope) {
        // Every execute() call gets a brand-new set of governor limits!
        for (Account acc : scope) {
            if (acc.Industry == 'Technology') {
                acc.Rating = 'Hot';
            }
        }
        
        // Partial success handling so one bad record doesn't fail the entire 200-record chunk
        Database.SaveResult[] results = Database.update(scope, false);
        for (Database.SaveResult sr : results) {
            if (sr.isSuccess()) {
                totalProcessed++;
            } else {
                totalFailed++;
            }
        }
    }

    public void finish(Database.BatchableContext bc) {
        System.debug('Batch complete. Processed: ' + totalProcessed + ', Failed: ' + totalFailed);
    }
}
```

---

## 6. Gotchas
1. **`LimitException` CANNOT be caught:** Wrapping code in `try { ... } catch (Exception e)` or `catch (LimitException e)` will **never** catch a governor limit breach. The platform immediately aborts and rolls back all uncommitted database changes (even partial `Database.insert(list, false)` operations).
2. **All automation shares ONE transaction budget:** If your Apex trigger uses 40 SOQL queries, and an `update` fires a Record-Triggered Flow that runs 61 Get Records elements, the transaction fails at 101 SOQL queries. **One transaction = Triggers + Flows + Validation Rules + Managed Packages (unless in a separate namespace).**
3. **Managed Packages get their own limit pool (mostly):** Certified ISV managed packages with their own namespace have separate limits for SOQL (100), DML (150), and heap—**EXCEPT** for **CPU Time (10s/60s)** and **Total Records Retrieved**, which are shared across the entire transaction!
4. **DML chunking creates multiple trigger invocations:** If you insert 450 records in one DML statement, Salesforce splits them into 3 trigger chunks (`200`, `200`, `50`). All 3 trigger executions run inside the **same transaction** and share the same 100 SOQL / 150 DML limit pool!
5. **`Test.startTest()` and `Test.stopTest()` reset limits:** Inside unit tests, setup data creation consumes limits from the test's main context. Calling `Test.startTest()` gives your tested code a fresh, isolated set of governor limits, and `Test.stopTest()` forces asynchronous operations (`@future`, `Queueable`, `Batch`) to execute synchronously before assertions run.
6. **Subqueries count differently than you might expect:** A parent-to-child subquery (`SELECT Id, (SELECT Id FROM Contacts) FROM Account`) counts as **1 SOQL query**, but every parent AND every child record returned counts toward the **50,000 retrieved rows** limit.

---

## 7. Interview Q&A

**Q1: Why can't you catch a `LimitException` in Apex, and how do you proactively prevent hitting limits at runtime?**  
**A1 (2-minute answer):**  
"Salesforce intentionally prevents developers from catching `LimitException` because allowing code to catch and continue after breaching a resource boundary would defeat the purpose of protecting the shared multi-tenant infrastructure—a developer could simply wrap an infinite loop in a `try-catch` block and keep burning CPU or memory. When a limit is hit, the runtime immediately terminates execution and rolls back the entire database transaction to preserve data integrity.  

To handle limits proactively, we use the `Limits` system class—methods like `Limits.getQueries()`, `Limits.getLimitQueries()`, `Limits.getCpuTime()`, and `Limits.getHeapSize()`. Before executing an optional or heavy operation, we can check if consumption has crossed a safety threshold (for example, 80% of `Limits.getLimitCpuTime()`). If we're close to the ceiling, we can gracefully pause processing and offload the remaining records into an asynchronous `Queueable` job or publish a Platform Event so the work finishes in a fresh transaction without rolling back what has already been completed."

---

**Q2: You have a Batch Apex job processing 1 million records, and it is hitting the 10,000 DML row limit or 12 MB heap limit. How do you troubleshoot and fix it?**  
**A2:**  
"First, I'd check the batch scope size passed to `Database.executeBatch(batchInstance, scopeSize)`. Even though `Database.QueryLocator` can retrieve up to 50 million records, each `execute()` method still has a hard cap of 10,000 DML rows and 12 MB of heap. If the default scope size of 200 triggers downstream automation (like Flows or triggers that create 60 child records per parent), $200 \times 60 = 12,000$ DML rows—breaching the 10k limit. Reducing the scope size (e.g., to `50`) keeps each chunk safely under the threshold.  

Second, for heap issues, I'd inspect if `Database.Stateful` is being used unnecessarily—storing large lists or maps in instance variables across chunks accumulates memory until it breaches 12 MB. Removing `Database.Stateful` or only storing primitive counters/IDs, selecting only required fields in `start()`, and explicitly clearing temporary collections at the end of `execute()` resolves heap bloat."

---

**Q3: What is the difference between Synchronous and Asynchronous governor limits, and when should you choose `Queueable` over `@future`?**  
**A3:**  
"Asynchronous contexts—like Batch Apex, Queueable, `@future`, and Scheduled Apex—run in the background when system resources are available, so Salesforce grants them higher ceilings: **200 SOQL queries** (vs. 100), **60 seconds of CPU time** (vs. 10s), and **12 MB of heap** (vs. 6 MB), though DML statements (150), DML rows (10k), and retrieved rows (50k) remain the same.  

I almost always choose `Queueable` over `@future` because `@future` only accepts primitive data types (forcing expensive JSON serialization for sObjects), does not return a job ID for monitoring, and cannot be chained. `Queueable` accepts complex sObjects and custom Apex types directly, returns an `AsyncApexJob` ID via `System.enqueueJob()`, supports job chaining (up to depth limits), and can attach a `TransactionFinalizer` to handle errors or retry failed jobs cleanly."

---

## 8. References and my repos
- **Salesforce Apex Developer Guide:** *Execution Governors and Limits* (`developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm`)
- **Trailhead:** *Apex Basics & Database* / *Asynchronous Apex* modules
- **Related project repo:** *(Add your GitHub link here)*