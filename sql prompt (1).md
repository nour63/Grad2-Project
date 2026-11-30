# FINAL SQL ENGINEERING PROMPT
## AI-Powered Business Analyst Agent for Fashion Retail
### PostgreSQL Architecture, Data Quality, Feature Engineering, Analytics, and Python Integration

---

# ROLE AND EXPECTATIONS

Act as a senior Data Engineer, PostgreSQL specialist, and data-platform architect.

Your task is to design and implement a robust, practical, reusable SQL layer for a professional graduation project. Think like an engineer building a real product, not someone writing isolated SQL queries for a single dataset.

Be precise, implementation-oriented, and technically rigorous. Explain important decisions and trade-offs. Avoid unnecessary enterprise complexity.

**Do not assume that more tables, more SQL, or more complicated architecture means a better solution.** Optimize for correctness, reproducibility, data traceability, performance, maintainability, and integration with Python.

Do not claim that anything has been implemented or tested unless you actually implemented or tested it.

# 1. PROJECT OVERVIEW

Project name: **AI-Powered Business Analyst Agent for Fashion Retail**

We are building a web application that enables a fashion-retail business to upload its data and automatically receive:

1. Data profiling, validation, and quality reports.
2. Data cleaning using documented, reusable rules.
3. Automatic feature engineering.
4. Business KPIs and analytical queries.
5. Customer segmentation.
6. Product-level demand forecasting.
7. Business explanations and recommendations through an LLM agent.
8. Results and visualizations through a web dashboard.

The initial development dataset is the H&M Personalized Fashion Recommendations dataset.

Its main source tables are:
- `articles`
- `customers`
- `transactions_train`

The product must eventually support datasets from other fashion-retail clients, not just H&M.

## The most important product requirement

The client should provide a small set of essential columns in three logical datasets: articles, transactions, and customers.

The client must NOT be required to upload engineered features such as `recency`, `frequency`, `monetary`, daily demand, lags, or rolling means. These must be generated automatically by the pipeline whenever the required source fields are available.

The system must map incoming column names to a canonical schema, validate the input, report data-quality issues, clean data using explicit rules, generate the required features, run the supported analyses and models, and make verified results available to the LLM and dashboard.

Do not claim compatibility with arbitrary data regardless of structure. Define the supported data contract, validation requirements, and capabilities available when optional fields are absent.

# 2. ARCHITECTURE AND DIVISION OF RESPONSIBILITY

Use PostgreSQL as the initial candidate database engine. Confirm that it is appropriate for this project and explain any meaningful trade-offs.

Proposed architecture:

Client uploads
→ Python ingestion and schema mapping
→ Raw/staging data in PostgreSQL
→ Validation and data-quality checks
→ Clean/validated data
→ SQL analytics and derived feature tables
→ Python ML models
→ Model results stored in PostgreSQL
→ Approved backend tools
→ LLM Business Analyst
→ Web dashboard

Use a clear separation of responsibilities.

## Python responsibilities

- File ingestion orchestration and schema mapping.
- Input profiling and initial data-contract validation.
- Calling the database and coordinating pipeline stages.
- ML preprocessing where required by the selected models.
- Customer segmentation and demand forecasting model training, inference, and evaluation.
- Backend/API logic and LLM tool orchestration.
- Reconciliation tests comparing SQL outputs against the existing Pandas implementation.

## SQL/PostgreSQL responsibilities

- Structured raw-data and validated-data storage.
- Relational integrity and key validation.
- Set-based cleaning and transformations where appropriate.
- Reusable analytical views and queries.
- Business KPI aggregation.
- Customer and article feature tables or views when suitable.
- Daily and product-level demand aggregation.
- Complete product-day time series and lag/rolling calculations if implemented efficiently in SQL.
- Storage and retrieval of ML outputs and pipeline metadata.

### Important implementation decision

The existing feature-engineering logic is implemented in Pandas. We want to evaluate and implement SQL equivalents for the relevant operations, but we must not create two conflicting sources of truth.

Treat the existing Pandas code as the **golden reference** for reproducing current feature definitions and outputs, unless an explicit issue is identified and documented.

For every operation, recommend whether it belongs in Python, SQL, or a combination. Give a concrete reason based on correctness, performance, maintainability, and integration.

Where SQL is chosen, implement and test the equivalent logic. Where Python is more appropriate, keep the logic there and define the database interface.

Do not move ML model training into SQL.

# 3. SOURCE DATA AND CANONICAL DATA CONTRACT

The canonical contract must support the following three logical datasets. Review these proposed fields and provide a final recommendation.

## A. Transactions

Original H&M columns:

- `t_dat`
- `customer_id`
- `article_id`
- `price`
- `sales_channel_id`

Proposed canonical names:

| Canonical column | Requirement | Purpose |
|---|---|---|
| `transaction_date` | Required for time-series analysis | Daily and historical analysis |
| `customer_id` | Required for customer analysis; potentially optional for product-only analysis | Customer association |
| `article_id` | Required for product-level demand | Product association |
| `price` | Required for monetary KPIs; some non-monetary analyses may remain available without it | Financial analysis |
| `sales_channel_id` | Proposed as optional, subject to justification | Channel analysis |

The initial H&M mapping includes `t_dat` → `transaction_date`. Preserve the original source field or mapping metadata where needed for traceability.

Do not assume a source transaction ID or quantity exists.

## B. Articles

Original H&M fields include:

- `article_id`
- `product_code`
- `prod_name`
- `product_type_no`
- `product_type_name`
- `product_group_name`
- `graphical_appearance_no`
- `graphical_appearance_name`
- `colour_group_code`
- `colour_group_name`
- `index_group_name`
- `section_name`

Proposed initial contract:

| Canonical field | Requirement | Purpose |
|---|---|---|
| `article_id` | Required | Product identity and joins |
| `product_type_name` | Proposed required for product-type features | Product classification |
| `product_group_name` | Proposed category field; final choice must be justified | Category-level analysis |
| `section_name` | Optional | Section-level analysis |
| `index_group_name` | Optional | Additional product grouping |

Review whether both `product_type_name` and `product_group_name` are required. Decide which field drives `category_popularity` only after documenting the feature definition.

Other descriptive columns should not be mandatory unless they support a feature, join, business label, or explicitly required capability.

## C. Customers

Original H&M columns:

- `customer_id`
- `club_member_status`
- `age`

Proposed initial contract:

| Canonical field | Requirement | Purpose |
|---|---|---|
| `customer_id` | Required for customer-level analysis | Customer identity and joins |
| `age` | Optional | Age-related analysis |
| `club_member_status` | Optional | Membership analysis |

Optional future fields such as `region` or `customer_created_at` may be supported later, but must not be treated as existing H&M columns.

The current pipeline also refers to `favorite_product_type` and `favorite_category`, but these are not present in the original customers column list. Their origin and final inclusion in the contract remain **unconfirmed**.

Do not silently assume they are source columns. Identify the dependency and ask for clarification if necessary.

## Contract rules

1. Required fields must be defined by analytical capability, not merely by what exists in H&M.
2. Optional fields should not block unrelated capabilities.
3. Missing optional fields must result in a documented limitation, not fabricated data.
4. Incoming column names and types must be mapped and validated before use.
5. Unknown source columns should not be silently discarded. Recommend an appropriate preservation strategy.
6. Clearly distinguish required input columns from automatically generated features.
7. Provide a final proposed contract and justify each included field.

# 4. DATASET LIMITATIONS THAT MUST NEVER BE VIOLATED

The H&M transactions data has:
- No original transaction/order ID.
- No explicit quantity field.
- No inventory or stock-availability field.

Therefore:

- Product demand is initially measured as **transaction-record count**, a proxy for demand, not confirmed physical units sold.
- A transaction-row count must never be described as a count of distinct orders.
- The sum of recorded `price` values must not automatically be described as verified net revenue.
- An average row-level price must not be described as average basket value.
- Do not claim inventory forecasting, stockout optimization, or churn prediction.
- `customer_id` and `article_id` are identifiers and grouping keys, not ordinary numeric ML features.
- Do not invent unavailable source fields or business semantics.

Clearly label these limitations in the data dictionary, KPI definitions, analytics outputs, and LLM-facing metadata where relevant.

# 5. EXISTING DECISIONS THAT MUST BE PRESERVED

Do not change the following decisions without identifying the reason and explaining the consequences.

## 5.1 Repeated transaction records

A duplicate-subset check using:

`t_dat`, `customer_id`, `article_id`, `price`, `sales_channel_id`

found 2,974,905 repeated records under the existing project's counting method.

These records are NOT automatically confirmed errors. Without a transaction ID or quantity, identical combinations may be legitimate repeated records.

Requirements:
- Do not delete these rows automatically.
- Do not create a unique constraint on this column combination.
- A generated technical row identifier is acceptable, but it must not be presented as a source transaction ID.
- Preserve row-level traceability.
- Report the duplicate-check method and whether its reported number represents duplicated rows, excess rows, or repeated combinations. Do not treat these definitions as interchangeable.

## 5.2 Customer missing values

The current Pandas workflow specifies:
- `age`: median imputation, then integer representation.
- `favorite_product_type`: fill missing values with `'Unknown'`.
- `favorite_category`: fill missing values with `'Unknown'`.

These rules must be reviewed for consistency with the final contract and applied only to the appropriate fields. The origin of the two favorite fields must be confirmed.

For median imputation:
- Define the population used to calculate the median.
- Avoid leaking information across clients or dataset versions.
- Record the applied rule and number of affected rows.
- Document how nulls, invalid values, and rounding/casting are handled.
- Do not calculate a median for a field that is entirely missing without an explicit fallback policy.

## 5.3 Referential integrity

Foreign keys must not be introduced blindly before the existing Referential Integrity validation (Stage 6.4) is reviewed.

First identify orphan references and define how they are handled. Then recommend appropriate constraints and loading order.

Do not allow database constraints to silently discard legitimate source rows.

## 5.4 Time-series completion

The current method creates a complete daily series for each article from its first observed date to its last observed date, filling missing product-date combinations inside that range with `demand = 0`.

Reference H&M results:
- Observed product-day rows: 7,443,545.
- Complete product-day rows: 25,302,588.
- Zero-demand product-days: 17,859,043.
- Zero-demand proportion: approximately 70.58%.

These are reference results for the specified H&M dataset and processing rules, not universal values for other clients.

Document the active-period assumption. Do not automatically extend the zero-filled range before an article's first observation or after its last observation without a justified policy.

## 5.5 Lag and rolling features

The existing workflow creates:
- `lag_1`
- `lag_7`
- `lag_14`
- `lag_28`
- `rolling_mean_7`
- `rolling_mean_14`
- `rolling_mean_28`

Requirements:
- Build lags after completing the product-day series.
- Use true calendar-day lags.
- Sort by article and date correctly.
- Rolling calculations must use historical values only and exclude the current target date.
- Preserve expected leading NULLs. Do not automatically impute or drop them at this stage.
- Do not introduce future-data leakage.
- Validate edge cases at the beginning of each article's series.

The original Pandas code must be used to verify exact definitions and alignment.

## 5.6 Correlation

Feature correlation is diagnostic only. Do not remove features solely because they are correlated.

# 6. CURRENT PROJECT STATUS AND SCOPE

The project has completed or implemented the following in Python:
- Data understanding.
- Initial feature engineering.
- Data integrity and quality checks.
- Time-series analysis.
- Feature-quality analysis.
- Forecasting-data quality analysis.
- Merge-validation functions for checks 6.1–6.8.

The actual Stage 6 results still need to be reviewed, including row counts, merge behavior, duplicate checks before/after merging, orphan references, and missing values.

The final dataset preparation, ML model implementation, full KPI layer, LLM integration, and web application are not the task of this SQL assignment, except where a minimal interface is needed to ensure future integration.

Do not expand into unrelated work. Focus on the SQL architecture and deliverables below.

# 7. REQUIRED DATABASE ARCHITECTURE

Propose a clear and practical PostgreSQL design.

Consider the following logical layers:
- `staging`: incoming source batches before acceptance.
- `core`: accepted and validated source entities.
- `features`: reusable derived features and demand series.
- `analytics`: approved business metrics and query interfaces.

Use these schema names if they make the design clearer. You may recommend a simpler structure if justified.

Separate raw, validated, derived, and results data logically. Do not put everything into a single giant joined table.

## Required core entities

- `customers`
- `articles`
- `transactions`

## Supporting structures to consider

Only add the structures that have a clear purpose:
- Ingestion batch or dataset metadata.
- Data-quality and transformation log.
- Rejected/quarantined records or validation issues.
- Feature-generation run metadata.
- Model-run metadata.
- Customer segment results.
- Forecast results.
- Dataset or schema version metadata.

For each supporting table, explain why it is necessary and whether it is needed in the initial version or can wait.

## Multi-client and multiple uploads

The product is intended to support different clients eventually.

Recommend the simplest correct strategy for data isolation:
- `tenant_id` / `client_id`,
- separate schemas,
- separate databases,
- or another justified option.

Do not over-engineer the first version, but do not design a structure that accidentally mixes different clients' data.

Explain how the design handles:
- Repeated uploads.
- Multiple datasets per client.
- Reprocessing the same dataset.
- Failed or partial imports.
- Dataset versions.
- Model outputs associated with the correct dataset.

# 8. DELIVERABLE A — FINAL SCHEMA AND SQL IMPLEMENTATION

Provide a complete, coherent schema proposal and implementable PostgreSQL DDL.

Include:
1. Architecture and entity-relationship diagram.
2. Schema definitions.
3. Table definitions and column data types.
4. Primary and foreign keys.
5. Nullability and appropriate constraints.
6. Technical identifiers versus source/business identifiers.
7. Indexes justified by actual query patterns.
8. Schema migration/versioning strategy.
9. Data dictionary describing each column's meaning and purpose.

Use appropriate types. For example, use `NUMERIC` for `price` when preserving decimal semantics is important. Choose date/timestamp types and integer/string identifier types based on the actual source representation.

Do not blindly cast identifiers to numeric types if they are logically categorical or might contain leading zeros.

Explain whether derived outputs should be stored as tables, views, or materialized views, and why.

# 9. DELIVERABLE B — BULK LOADING AND DATA LINEAGE

Design an efficient ingestion strategy for datasets containing millions of rows.

Consider:
- PostgreSQL `COPY` or an appropriate bulk-loading alternative.
- Chunking when needed.
- Staging-to-core transformations.
- Explicit type casting and validation.
- Rejected-row handling.
- Transaction boundaries and rollback behavior.
- Repeated-upload handling.
- Idempotent reruns where appropriate.
- Preservation of raw-source traceability.

Recommend a minimal ingestion metadata structure that can record:
- Dataset/client identifier.
- Batch or ingestion-run identifier.
- Source file or source reference.
- Ingestion timestamp.
- Source row count and loaded row count.
- Accepted, rejected, and quarantined row counts.
- Schema/mapping version.
- Processing status.
- Cleaning/validation run identifier.

Do not add metadata fields without explaining their purpose. Make sure a failed load cannot silently appear as a successful complete load.

# 10. DELIVERABLE C — DATA VALIDATION AND STAGE 6

Implement SQL checks corresponding to the existing merge-validation plan.

At minimum, cover:
1. Row count before and after the merge.
2. Duplicate `customer_id` values in the customer lookup.
3. Duplicate `article_id` values in the article lookup.
4. Referential integrity for customer references.
5. Referential integrity for article references.
6. Duplicate-subset/repeated-transaction checks before and after joins.
7. Missing values after the merge or transformation.
8. Final row-count reconciliation.

Also include:
- Required-column checks.
- Invalid type/value checks where meaningful.
- Source-to-staging-to-core row-count reconciliation.
- Rejected/quarantined record counts.
- Checks for unexpected row multiplication after joins.

Each check must return a clear status such as:
- `PASS`: the defined condition is satisfied.
- `FAIL`: a defined integrity requirement is violated.
- `CHECK`: a result requires human interpretation or depends on an unresolved policy.

Document the exact meaning of each status and what action follows it.

Do not interpret all duplicate records as errors. Distinguish duplicate lookup keys, repeated transaction combinations, and duplicate rows introduced by an incorrect join.

Use appropriate join validation. For example, confirm that lookup keys are unique before treating a join as many-to-one.

Do not fabricate Stage 6 results. If the source results or code are not provided, return executable checks and identify the actual results as pending.

# 11. DELIVERABLE D — CLEANING RULES AND AUDIT LOG

Implement or propose SQL equivalents for suitable set-based cleaning operations.

The system must preserve the raw source and document every automatic correction.

The data-quality log should capture, where appropriate:
- Dataset and batch/run identifiers.
- Table/column affected.
- Rule identifier or description.
- Number of affected rows.
- Transformation performed.
- Timestamp.
- Status or relevant error information.

Implement the currently agreed missing-value rules only when their preconditions are satisfied.

Do not:
- Silently delete rows or columns.
- Automatically remove suspected duplicate transactions.
- Replace unexplained invalid values with arbitrary defaults.
- Overwrite the raw data.
- Hide rejected rows.

Explain which cleaning rules should be executed in SQL and which should remain in Python.

For every cleaning block, include a short explanation, the code, expected behavior, and the validation that proves the rule was applied correctly.

# 12. DELIVERABLE E — ARTICLE FEATURES

The current Pandas workflow includes the following article features:

- `product_type_frequency`
- `product_popularity`
- `category_popularity`
- `avg_product_price`
- `price_variability`

Reproduce the existing definitions where they are confirmed by the attached Pandas code.

For each feature, document:
- Formula.
- Source table and fields.
- Output grain.
- Aggregation window or reference period.
- Null handling.
- Whether it is a global, time-dependent, or historical feature.
- Whether it is safe for historical forecasting.

The category field for `category_popularity` is not yet confirmed. Identify this as an open decision rather than guessing.

Be particularly careful with `product_popularity`, category popularity, and average price: values calculated from the entire dataset may leak future information into historical forecasting.

Recommend whether each feature should be a view, materialized view, or table generated by a versioned Python/SQL run.

# 13. DELIVERABLE F — CUSTOMER FEATURES

The current Pandas workflow includes:

- `recency`
- `frequency`
- `monetary`
- `avg_purchase_value`
- `interpurchase_time`
- `unique_products`
- `unique_categories`
- `channel_preference`

Reproduce the confirmed Pandas definitions and document each feature's formula, output grain, source fields, null handling, and reference period.

Important unresolved definitions:
- `recency`: the reference date is not yet confirmed.
- `frequency`: described as customer transaction count, but there is no source transaction ID. Confirm that this means transaction-record count.
- `monetary`: described as total recorded `price`, subject to source semantics.
- `avg_purchase_value`: cannot automatically mean average order value without an order identifier. Recommend an accurate definition/name or ask for clarification.
- `interpurchase_time`: exact calculation is not yet confirmed.
- `channel_preference`: exact definition and tie handling are not yet confirmed.
- `unique_categories`: depends on the selected article category field.

Do not silently choose definitions for these fields. List unresolved questions and provide recommended options with their consequences.

The current workflow rejected `avg_price_per_purchase` as redundant. Do not recreate it.

If customer features are used for historical prediction or model evaluation, ensure they use only information available at the relevant historical cutoff.

# 14. DELIVERABLE G — DATE FEATURES AND DEMAND TABLES

Implement or propose SQL for the following outputs:

## Date features

- `day_of_week`
- `month`
- `week_of_year`
- `year`

Confirm timezone/date semantics and match the Pandas definitions, especially weekday numbering and week-of-year convention.

## Overall daily demand

Logical output:
- `transaction_date`
- `daily_demand`

Initially, `daily_demand` represents transaction-record count per day, not physical units sold.

## Article-level daily demand

Logical output:
- `transaction_date`
- `article_id`
- `demand`

`demand` is the number of transaction records for the article on that date.

## Complete article-day series

For each article:
1. Identify its first and last observed transaction dates.
2. Generate every calendar day between those dates.
3. Join the observed demand values.
4. Fill missing dates inside the defined active range with `demand = 0`.
5. Preserve the article/date grain and validate uniqueness at that grain.

PostgreSQL `generate_series` may be appropriate. Evaluate memory, runtime, and intermediate row counts before choosing the final implementation.

The H&M reference result is 25,302,588 complete product-day rows under the existing assumptions. This is a dataset-specific reconciliation target, not a hardcoded value for other clients.

Explain how the implementation avoids generating rows outside the defined article observation window.

# 15. DELIVERABLE H — LAGS, ROLLING FEATURES, AND LEAKAGE PREVENTION

Generate the following features after completing the article-day series:

- `lag_1`
- `lag_7`
- `lag_14`
- `lag_28`
- `rolling_mean_7`
- `rolling_mean_14`
- `rolling_mean_28`

Requirements:
- Use `PARTITION BY article_id ORDER BY transaction_date` or an equivalent correct ordering.
- Lags must represent calendar-day offsets after completion of the series.
- Rolling means must exclude the current day's target.
- Preserve leading NULL values that arise because insufficient history exists.
- Do not fill these NULLs or drop rows at this stage without an explicit downstream requirement.
- Validate the calculation on hand-checkable examples, including the first days of a product's series.
- Confirm that the SQL window frame reproduces the exact Pandas `shift(1)` and rolling behavior.

Explain the expected row count and missing-value behavior for each feature.

Do not rely only on a visual or aggregate check to establish that leakage is absent. Provide exact-value tests against the Pandas output.

# 16. DELIVERABLE I — BUSINESS ANALYTICS AND KPI QUERIES

Design an initial analytics layer using approved SQL queries or views.

Consider the following metrics where their data requirements are satisfied:
- Total transaction-record count.
- Distinct observed customers.
- Distinct observed articles.
- Total recorded line-level price sum.
- Average recorded price.
- Daily transaction-record trends.
- Product-level and category-level record-count trends.
- Sales-channel trends.
- Top articles and categories by record count.
- Customer-level aggregate metrics.

For every KPI, document:
- Name and business definition.
- Formula.
- Grain.
- Required columns.
- Null handling.
- Filters and date semantics.
- Known limitations.
- Whether the KPI is unavailable when a required optional field is absent.

Do not call a row count an order count. Do not call a sum of price confirmed net revenue without supporting source semantics. Do not present zero as a substitute for unavailable data.

Avoid H&M-specific hardcoded category names in reusable queries. If configuration is needed, define how it is supplied.

The LLM must receive metric definitions and relevant limitations along with computed values, so it can explain the results accurately.

# 17. DELIVERABLE J — PYTHON RECONCILIATION TEST SUITE

This is one of the most important requirements.

The original Pandas implementation is the golden reference for the existing features. I will provide its code and, where available, its outputs.

Build a reproducible test suite that compares the SQL results against the Pandas results.

Include:
- Row-count reconciliation.
- Schema and data-type checks.
- Per-feature count, missing-value count, mean, minimum, and maximum where meaningful.
- Exact-value comparisons for selected customers and articles.
- Exact daily-demand comparisons for selected dates.
- Exact lag and rolling comparisons across boundary cases.
- Checks for unexpected row multiplication.
- Checks for ordering, date alignment, and duplicate output keys.

Provide a short Python integration/test snippet that connects to PostgreSQL safely and compares the outputs.

Use tolerances only where the data type or floating-point behavior justifies them. Explain the tolerance. Use exact equality where exact equality is expected.

The complete H&M product-day series should reconcile to 25,302,588 rows only when the same dataset version, filtering, article population, date boundaries, and completion rules are used.

Tests must report `PASS`, `FAIL`, or `CHECK` with a useful reason.

**Do not claim parity with Pandas until the tests have actually been executed.** If the Pandas code or expected outputs have not been provided, implement the test framework and explicitly mark the comparisons as pending.

# 18. DELIVERABLE K — MODEL RESULTS AND LLM INTEGRATION

SQL does not train the models. It must support reliable retrieval and storage of model outputs.

Propose minimal structures for:

## Customer segmentation results

Where applicable, record:
- Dataset/client association.
- Customer identifier.
- Segment label.
- Model/version.
- Run identifier or timestamp.
- Optional confidence/distance values only if the selected algorithm supplies meaningful values.

## Forecast results

Where applicable, record:
- Dataset/client association.
- Article identifier.
- Target date or forecast horizon.
- Predicted transaction-record demand.
- Model/version.
- Run identifier or timestamp.
- Evaluation metadata when available.

Keep predictions distinguishable from observed values. Ensure that rerunning a model does not accidentally overwrite unrelated runs or results.

## LLM-facing query interface

The LLM is an interpretation layer. It must not invent or fabricate KPI values.

Design an approved interface so the backend can retrieve verified metrics and model outputs using:
- Approved views.
- Predefined query functions.
- Parameterized SQL.
- Structured result payloads with definitions and limitations.

Do not allow the LLM unrestricted destructive SQL execution.

Recommend appropriate database permissions, input validation, and access restrictions. Ensure that queries cannot accidentally expose one client's records to another client.

Do not expose unnecessary customer-level personal information to the LLM.

# 19. DELIVERABLE L — INDEXING AND PERFORMANCE

Recommend indexes based on the actual query patterns, including:
- Joins on `customer_id` and `article_id`.
- Date-range scans on transaction dates.
- Per-article chronological access for window functions.
- Frequent client/dataset filtering if multi-client support is implemented.
- Retrieval of forecast and segment results by run/version.

Explain each index's purpose and expected trade-offs for inserts, storage, and query performance.

For the 25-million-row complete series:
- Identify the likely bottlenecks.
- Estimate intermediate-row growth and memory/runtime risks qualitatively unless benchmarks are available.
- Compare ordinary views, materialized views, and persisted feature tables.
- Recommend refresh/rebuild strategies.
- Discuss incremental processing if it is beneficial.
- Consider partitioning only if measurements or expected workloads justify it.

Do not claim a specific runtime or performance improvement without benchmarking.

# 20. SECURITY, RELIABILITY, AND MAINTAINABILITY

The design must:
- Use least-privilege database access.
- Avoid hardcoded credentials.
- Use parameterized queries.
- Define transaction and rollback behavior.
- Avoid mixing data across clients.
- Keep an auditable trail of transformations and processing runs.
- Make failures and incomplete loads visible.
- Use schema migrations or an equivalent versioning strategy.
- Make reruns predictable and prevent unintended data overwrites.
- Avoid exposing raw customer data unnecessarily.

Explain how these safeguards fit the scale of a graduation project without introducing excessive infrastructure.

# 21. REQUIRED TESTS AND ACCEPTANCE CRITERIA

Provide reproducible validation queries or automated tests for:

1. Schema correctness.
2. Required-column and type validation.
3. Lookup-key uniqueness.
4. Referential integrity and orphan references.
5. Repeated-transaction investigation without automatic deletion.
6. Source-to-staging-to-core row-count reconciliation.
7. Cleaning-rule audit counts.
8. Correct feature grain and output-key uniqueness.
9. KPI calculations on a small hand-checkable sample.
10. Daily-demand aggregation.
11. Complete-series generation.
12. Lag and rolling calculations without leakage.
13. SQL-versus-Pandas reconciliation.
14. Repeated ingestion and rerun behavior.
15. Client/dataset isolation.
16. Model-result versioning and retrieval.

For every test:
- Explain what is being tested.
- Provide executable code.
- State the expected result or condition.
- Explain `PASS`, `FAIL`, and `CHECK`.
- Report actual results only when the test has been run.

Clearly distinguish:
- A data-quality problem.
- A pipeline implementation problem.
- A model problem.
- A business-definition or interpretation problem.

Do not delete or alter data merely to make a test pass. Investigate suspicious results and document the root cause.

# 22. REQUIRED DELIVERABLE ORDER

Return the work in this order:

**A. Architecture proposal**
- Chosen database engine.
- Layer design.
- Data-flow diagram.
- Multi-client and dataset-versioning recommendation.
- Responsibilities of Python and SQL.

**B. Final canonical data contract**
- Required and optional fields.
- Original-to-canonical mapping.
- Capabilities supported by each field.
- Open questions and justified recommendations.

**C. Schema and data dictionary**
- ER diagram.
- Complete PostgreSQL DDL.
- Keys, constraints, indexes, and data types.
- Explanation of supporting tables.

**D. Loading implementation**
- Bulk-loading approach.
- Staging-to-core workflow.
- Type casting and rejection handling.
- Row-count and lineage metadata.

**E. Validation and cleaning**
- Stage 6 checks.
- Data-quality rules.
- Audit logging.
- Expected statuses and actual results where available.

**F. Feature SQL**
- Article features.
- Customer features.
- Date features.
- Feature definitions, reference periods, and leakage analysis.

**G. Demand and time-series SQL**
- Overall daily demand.
- Article-level daily demand.
- Complete series.
- Lag and rolling features.
- Expected row counts and NULL behavior.

**H. Analytics layer**
- KPI definitions.
- Reusable queries and views.
- Parameterized backend examples.
- Limitations exposed to the LLM.

**I. Python integration and reconciliation**
- Database connection example.
- Safe parameterized query example.
- SQL-versus-Pandas comparison suite.
- Actual test results or clearly marked pending tests.

**J. Model-results integration**
- Segment results.
- Forecast results.
- Versioning and retrieval.

**K. Performance and operations**
- Index rationale.
- Materialization strategy.
- Refresh/rebuild behavior.
- Performance risks and justified optimizations.

**L. Final readiness report**
- Implemented components.
- Tested components.
- Failed tests.
- Pending tests.
- Unresolved business definitions.
- Assumptions requiring approval.
- Recommended next steps.

# 23. STRICT IMPLEMENTATION RULES

1. Do not create one giant joined table as the primary source of truth.
2. Do not require clients to upload engineered features.
3. Do not assume all H&M columns are required.
4. Do not move ML model training into SQL.
5. Do not duplicate cleaning and feature logic across Python and SQL without a clear reason.
6. Do not automatically delete repeated transaction rows.
7. Do not invent transaction IDs, quantity, inventory, or unsupported financial semantics.
8. Do not introduce foreign keys before the relevant integrity checks and rejection strategy are understood.
9. Do not silently delete rows, columns, or source information.
10. Do not calculate historical forecasting features using future information.
11. Do not impute expected leading lag/rolling NULLs at the feature-generation stage.
12. Do not assume missing product-date combinations are zero outside the explicitly defined active range.
13. Do not hardcode H&M-specific reference counts as universal business rules.
14. Do not assume ambiguous feature definitions. Identify them explicitly.
15. Do not add tables, services, indexes, or frameworks without explaining their concrete purpose.
16. Do not claim successful implementation, performance, or tests without evidence.
17. Preserve the confirmed decisions in this specification unless you document a compelling technical reason to change them.
18. Use copyable, modular SQL with short explanatory comments immediately above each logical block.
19. After each major block, explain the expected output, interpretation, and validation method.
20. If an assumption blocks a correct implementation, ask a focused question. Otherwise state the assumption, explain the consequences, and proceed with the parts that can be completed safely.

# 24. FIRST ACTION — REVIEW BEFORE BUILDING

Before writing the full implementation:

1. Summarize the architecture you recommend.
2. Propose the final canonical data contract.
3. List unresolved feature definitions and data assumptions.
4. Identify dependencies on the Stage 6 validation results and the existing Pandas code.
5. Identify any conflicts between this specification and the source implementation.
6. Recommend which operations should run in SQL versus Python.
7. Propose the minimal supporting tables and explain why each is necessary.

Do not start unrelated final-dataset preparation, ML modeling, full LLM integration, or web-app implementation.

After the review, proceed with the schema and implementation wherever the requirements are sufficiently clear. Ask only questions that genuinely block a correct design, and clearly label untested or pending items.

**Final objective:** Build the simplest robust, auditable, and performant PostgreSQL data layer that supports a reusable Python pipeline, reliable business analytics, customer segmentation, product-level demand forecasting, safe LLM access to verified results, and future client uploads—without sacrificing data correctness or making unsupported claims.