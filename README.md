# 🚀 Open Source Contribution Log

> A collection of my contributions to high-performance systems and frameworks (Vitess, Django, etc.).

---

### PR: Restrict 2PC commit path to only modified shards (Vitess)
* **PR:** [#19256](https://github.com/vitessio/vitess/pull/19256)
* **Status:** 🟢 Approved (by Maintainers)
* **Tech Stack:** Go, Distributed Transactions (2PC), Sharding

**Summary:**
* Optimized the Two-Phase Commit (2PC) protocol in `vtgate` by filtering out non-modified shards from the commit path.
* Reduced network round-trips and locking overhead for multi-shard transactions.
* Validated by Vitess maintainers (Harshit Gangal & Arthur Schreiber).

**Reflections:**
* Solved a "tail latency" problem in distributed databases.
* Learned how to safely modify critical transaction paths without breaking atomicity.

---

### PR: Added Transform.process_lhs() (Django)
* **Ticket:** [#24886](https://code.djangoproject.com/ticket/24886)
* **PR:** [#19885](https://github.com/django/django/pull/19885)
* **Status:** 🟢 Approved
* **Tech Stack:** Python, SQL Compiler, ORM Internals

**Summary:**
* Implemented `process_lhs()` hook in the `Transform` class, allowing custom SQL generation for the left-hand side of expressions.
* This enables advanced database functions and custom lookups that were previously impossible in the ORM.

**Reflections:**
* This is pure compiler design; I didn't just use the ORM, I extended its grammar.
* Understanding how high-level Python code translates to raw SQL strings is the essence of database engineering.

---

### PR: Fix memory leak in ModelState (Django)
* **Ticket:** [#36701](https://code.djangoproject.com/ticket/36701)
* **PR:** [#20380](https://github.com/django/django/pull/20380)
* **Status:** 🟣 Merged
* **Tech Stack:** Python, Memory Management

**Summary:**
* Diagnosed a memory leak where `ModelState` references were not being cleared during model operations.
* Implemented a fix to ensure `__dict__` attributes are garbage collected correctly.
* Verified using memory profiling to prove reference count drops.

**Reflections:**
* Debugging memory leaks requires a deep understanding of the language runtime (Python GC) and object lifecycles.

---

### PR: Prevent N+1 queries in RelatedManager (Django)
* **Ticket:** [#35442](https://code.djangoproject.com/ticket/35442)
* **PR:** [#20495](https://github.com/django/django/pull/20495)
* **Status:** 🟣 Merged
* **Tech Stack:** Python, SQL Optimization

**Summary:**
* Fixed a performance regression where `RelatedManager` triggered N+1 queries when used with `.only()`.
* Modified query construction to respect deferred fields without triggering immediate refetches.

**Reflections:**
* Optimizing query patterns is critical for high-scale applications; this fix prevents database thrashing.

---

### PR: Avoid quantizing integers in DecimalField on SQLite (Django)
* **Ticket:** [#36233](https://code.djangoproject.com/ticket/36233)
* **PR:** [#20346](https://github.com/django/django/pull/20346)
* **Status:** 🟣 Merged
* **Tech Stack:** Python, SQLite Adapter

**Summary:**
* Fixed data integrity issue where integers were being wrongly quantized in SQLite backends.
* Enforced stricter type handling in the database adapter layer.

**Reflections:**
* Learned the nuances of dynamic typing in SQLite vs strict typing in Postgres.

---

### PR: Fix merging of query strings in RedirectView (Django)
* **Ticket:** [#36488](https://code.djangoproject.com/ticket/36488)
* **PR:** [#19833](https://github.com/django/django/pull/19833)
* **Status:** 🟣 Merged
* **Tech Stack:** Python, HTTP Standards, URL Parsing

**Summary:**
* Fixed incorrect appending of `?` in `RedirectView` when the target URL already had query parameters.
* Used `urllib.parse` to detect existing query strings and append `&` or `?` appropriately, ensuring RFC compliance.

**Reflections:**
* First deep dive into Django's generic views and HTTP redirect logic.

---

### PR: Documented unique constraint for M2M through models (Django)
* **Ticket:** [#35877](https://code.djangoproject.com/ticket/35877)
* **PR:** [#19891](https://github.com/django/django/pull/19891)
* **Status:** 🟣 Merged
* **Tech Stack:** Database Schema, Migrations

**Summary:**
* Clarified complex constraints when migrating a `ManyToManyField` to use a custom intermediate (`through`) model.
* Documented the database-level implications of unique constraints during schema migrations.

**Reflections:**
* Clarifying *how* the schema changes helps other engineers avoid data integrity issues.
