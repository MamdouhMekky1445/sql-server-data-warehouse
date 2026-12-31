# ETL methods

My notes from the course lesson *ETL Methods*. Items marked **(added)** are not in the lesson; I added them
because they are common in current practice.

**To remember it:** Extract = get it. Transform = fix it. Load = store it.

```mermaid
flowchart LR
    E[Extract<br/>get it] --> T[Transform<br/>fix it] --> L[Load<br/>store it]
```

## Extract

**Who starts it?**

| Method | Meaning |
|--------|---------|
| Pull | The warehouse asks the source for data |
| Push | The source sends data to the warehouse |

**How much?**

| Type | Meaning |
|------|---------|
| Full | Everything, every time |
| Incremental | Only new or changed rows |
| Watermark **(added)** | Remembers the last row loaded, so an incremental extract knows where to start |

**Which way?**

| Technique | Meaning |
|-----------|---------|
| Manual | A person exports the data |
| Database query | SQL against the source system |
| File parsing | Read CSV, JSON, XML or Excel files |
| API calls | Request data from an application |
| Event streaming | Read events as they happen |
| CDC (change data capture) | Read inserts, updates and deletes from the source |
| Web scraping | Collect data from web pages |
| Webhooks **(added)** | An application calls you when data changes |
| Zero-ETL **(added)** | A managed service copies the source for you |

## Transform

The examples come from this project's data, except the one for aggregations.

| Method | Example |
|--------|---------|
| Remove duplicates | The same customer appears twice: keep the latest row |
| Filtering | Leave out rows with no customer ID |
| Missing data | An empty product cost becomes 0 |
| Invalid values | Recalculate sales when it is not quantity × price |
| Unwanted spaces | `" Jon"` becomes `"Jon"` |
| Data type casting | `20101229` becomes the date `2010-12-29` |
| Outliers | A birthdate in the future is set to `NULL` |
| Normalization and standardization | `DE` becomes `Germany` |
| Derived columns | Get the category ID from the product key |
| Integration | Join CRM and ERP customers |
| Enrichment | Add country and birthdate to the customer |
| Business rules | If gender differs, trust the CRM |
| Aggregations | Total sales per month |
| Data tests **(added)** | Check for empty or repeated keys on every run |
| Data contracts **(added)** | Agree with the source team on columns, meaning and freshness |

## Load

**How often?**

| Type | Meaning |
|------|---------|
| Batch | On a schedule, such as every night |
| Micro-batch **(added)** | Small loads every few minutes |
| Stream | Each event as it arrives |

**How much?**

| Load | Method | Meaning |
|------|--------|---------|
| Full | Truncate and insert | Empty the table, then fill it again |
| Full | Drop, create, insert | Rebuild the table itself too |
| Full | Upsert | Compare every row, then update or insert it |
| Incremental | Append | Only add new rows |
| Incremental | Upsert | Update rows that exist, insert the rest |
| Incremental | Merge | One command that can insert, update and delete |
| Incremental | Partition overwrite **(added)** | Replace one slice, such as one day |

**What about history?** Example: a customer moves from Cairo to Alexandria.

| Slowly changing dimension | What the table shows |
|---------------------------|----------------------|
| SCD 0, keep the first | Cairo |
| SCD 1, overwrite | Alexandria |
| SCD 2, keep all | Cairo (old row) and Alexandria (current row) |

## ETL or ELT?

- **ETL** transforms data before loading it.
- **ELT (added)** loads raw data first, then transforms it inside the warehouse. Bronze, Silver and Gold work this way.

## What this project uses

| Stage | Choice |
|-------|--------|
| Extract | Pull, full extraction, file parsing |
| Transform | Cleaning in Silver, integration in Gold |
| Load | Batch, full load with truncate and insert, no history |
