<div align="center">

# ⏱️ Snowflake table benchmark

**Up to six tables. Four kinds of query. Three laps each.**

![Python 3.11](https://img.shields.io/badge/Python-3.11-29b5e8?style=flat-square&labelColor=11567f&logo=python&logoColor=white)
![Streamlit app](https://img.shields.io/badge/Streamlit-app-29b5e8?style=flat-square&labelColor=11567f&logo=streamlit&logoColor=white)
![Snowflake Snowpark](https://img.shields.io/badge/Snowflake-Snowpark-29b5e8?style=flat-square&labelColor=11567f&logo=snowflake&logoColor=white)
![pandas results](https://img.shields.io/badge/pandas-results-29b5e8?style=flat-square&labelColor=11567f&logo=pandas&logoColor=white)
![License MIT](https://img.shields.io/badge/License-MIT-29b5e8?style=flat-square&labelColor=11567f)

</div>

A Streamlit app that times queries on your own Snowflake tables. Pick the tables, pick a query type, and compare the average times in a table and a bar chart.

## The race card

| Lane | Query type | What runs | What it tells you |
| :---: | --- | --- | --- |
| 1 | `SIMPLE COUNT` | `COUNT(*)` on the table | How long a plain row count takes |
| 2 | `MINUS` | The table minus itself, comparing every column | The cost of a full row-by-row comparison |
| 3 | `LEFT JOIN` | The table joined to itself on the keys you choose | The cost of finding unmatched records by key |
| 4 | `HASH JOIN` | `HASH(*)` of each row, minus the same | The cost of comparing row hashes instead of columns |

> [!NOTE]
> Each table is compared **with itself**. The app measures how long a comparison takes. It doesn't report differences between two tables.

## A lap

```mermaid
flowchart LR
    F["Filter by name"] --> T["Pick up to 6 tables"] --> Q["Pick a query type"] --> R["Run 3 times"] --> A["Average seconds"]
    A --> C["Table and bar chart"]
    A --> D["CSV download"]
    A --> L[("BENCHMARK_LOGS")]
```

- The list shows every table and view your role can see, apart from databases whose names start with `SNOWFLAKE`.
- `LEFT JOIN` asks for one or more join keys for each table.
- **Stop Benchmark** ends the run before the next table starts.
- Each result is also saved to a `BENCHMARK_LOGS` table, which the app creates in your current schema if it can.

## To the start line

You need Python 3.11 and a Snowflake account.

```bash
git clone https://github.com/mohamedshez/benchmark-snowflake-tables.git
cd benchmark-snowflake-tables
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install streamlit snowflake-snowpark-python pandas
```

Put your own details in `.streamlit/secrets.toml`. The section must be called `[account]`:

```toml
[account]
account       = "YOUR_ACCOUNT"
authenticator = "externalbrowser"
user          = "YOUR_USER"
role          = "YOUR_ROLE"
database      = "YOUR_DATABASE"
schema        = "YOUR_SCHEMA"
warehouse     = "YOUR_WAREHOUSE"
```

```bash
streamlit run streamlit_app.py
```

`externalbrowser` signs you in through your browser, so no password is needed.

> [!WARNING]
> `.streamlit/secrets.toml` is tracked by Git in this repository. Don't commit your real details.

## Reading the times fairly

- **Snowflake can reuse a recent result.** Laps two and three of the same query may come back almost at once, which lowers the average. `MINUS` avoids this because it includes a random filter.
- **Warehouse size matters.** Compare runs made on the same warehouse.
- **Hashes can collide.** It's rare, but two different rows can share a hash, so `HASH JOIN` is not proof that rows match.
- **Every run uses warehouse credits.** Start with a small table.

## In the pit

| File | Job |
| --- | --- |
| [`streamlit_app.py`](streamlit_app.py) | The screen, the queries and the timing |
| [`utils/connection_utils.py`](utils/connection_utils.py) | Connects inside Snowflake, or with your secrets file |
| [`environment.yml`](environment.yml) | Packages for running it inside Snowflake |

There are no automated tests yet.

[MIT licence](LICENSE) · See also [cohort-diff-tool](https://github.com/mohamedshez/cohort-diff-tool), which compares two different tables
