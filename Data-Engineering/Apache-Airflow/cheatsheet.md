## Operators (Classic / Non-Decorator Syntax)

### 1. Execution & Scripting

**`PythonOperator`** — Executes a standard Python function and passes arguments via `op_kwargs`.

```python
from airflow.providers.standard.operators.python import PythonOperator

def extract_data(limit, **kwargs):
    print(f"Fetching {limit} rows for {kwargs['ds']}")
    return {"rows": limit}  # Automatically pushed to XCom as 'return_value'

extract_task = PythonOperator(
    task_id="extract_data",
    python_callable=extract_data,
    op_kwargs={"limit": 100},
)

```

**`BashOperator`** — Executes shell commands or scripts.

```python
from airflow.providers.standard.operators.bash import BashOperator

run_script = BashOperator(
    task_id="run_etl_script",
    bash_command="python /opt/scripts/load.py --date {{ ds }}",
)

```

---

### 2. Flow Control & Orchestration

**`BranchPythonOperator`** — Evaluates a function and returns the `task_id`(s) of the downstream path to run, skipping all other branches.

```python
from airflow.providers.standard.operators.python import BranchPythonOperator
from airflow.providers.standard.operators.empty import EmptyOperator

def choose_branch(**kwargs):
    ti = kwargs["ti"]
    data = ti.xcom_pull(task_ids="extract_data")
    return "process_data" if data["rows"] > 0 else "skip_pipeline"

branch = BranchPythonOperator(
    task_id="check_row_count",
    python_callable=choose_branch,
)

# Always set trigger_rule when merging branches back together
join = EmptyOperator(
    task_id="join",
    trigger_rule="none_failed_min_one_success",
)

```

**`ShortCircuitOperator`** — Halts and skips all downstream tasks if the callable returns `False`.

```python
from airflow.providers.standard.operators.python import ShortCircuitOperator

def is_weekday(**kwargs):
    return kwargs["logical_date"].weekday() < 5

check_weekday = ShortCircuitOperator(
    task_id="only_weekdays",
    python_callable=is_weekday,
)

```

**`TriggerDagRunOperator`** — Triggers a separate downstream DAG.

```python
from airflow.providers.standard.operators.trigger_dagrun import TriggerDagRunOperator

trigger_downstream = TriggerDagRunOperator(
    task_id="trigger_reporting",
    trigger_dag_id="daily_bi_refresh",
    wait_for_completion=True,
)

```

---

### 3. Databases, Containers & APIs

**`SQLExecuteQueryOperator`** — Runs SQL against any configured database connection.

```python
from airflow.providers.common.sql.operators.sql import SQLExecuteQueryOperator

merge_table = SQLExecuteQueryOperator(
    task_id="merge_orders",
    conn_id="snowflake_prod",
    sql="CALL sp_merge_orders('{{ ds }}');",
)

```

**`KubernetesPodOperator`** — Launches an isolated Docker container pod on Kubernetes for custom dependencies or heavy compute.

```python
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator

run_ml_job = KubernetesPodOperator(
    task_id="train_model",
    name="ml-trainer-pod",
    namespace="airflow-workers",
    image="my-registry/ml-trainer:v1.2",
    cmds=["python", "train.py"],
    get_logs=True,
)

```

**`HttpOperator`** — Calls REST endpoints and optionally pushes the response to XCom.

```python
from airflow.providers.http.operators.http import HttpOperator

call_webhook = HttpOperator(
    task_id="notify_api",
    http_conn_id="internal_api",
    endpoint="/v1/sync",
    method="POST",
    data='{"date": "{{ ds }}"}',
)

```

---

## Sensors

**`S3KeySensor` (or `GCSObjectExistenceSensor`)** — Waits for a file or prefix to arrive in cloud object storage.

```python
from airflow.providers.amazon.aws.sensors.s3 import S3KeySensor

wait_for_s3 = S3KeySensor(
    task_id="wait_for_landing_file",
    bucket_name="raw-data-bucket",
    bucket_key="orders/{{ ds }}/orders.parquet",
    mode="reschedule",      # Frees worker slot between checks
    poke_interval=300,      # Poll every 5 mins
    timeout=7200,           # Fail after 2 hours
    deferrable=True,        # Offloads wait to Triggerer
)

```

**`ExternalTaskSensor`** — Waits for a specific task in another DAG to complete for the same `logical_date`.

```python
from airflow.providers.standard.sensors.external_task import ExternalTaskSensor

wait_for_upstream = ExternalTaskSensor(
    task_id="wait_for_ingestion",
    external_dag_id="ingest_raw_events",
    external_task_id="publish_events",
    mode="reschedule",
)

```

**`FileSensor`** — Waits for a file to appear on a local or mounted filesystem.

```python
from airflow.providers.standard.sensors.filesystem import FileSensor

wait_for_local_csv = FileSensor(
    task_id="wait_for_csv",
    fs_conn_id="fs_default",
    filepath="/data/inbound/export_{{ ds_nodash }}.csv",
    mode="poke",
    poke_interval=60,
)

```

**`SqlSensor`** — Polls a database until a query returns a truthy/non-zero first row.

```python
from airflow.providers.common.sql.sensors.sql import SqlSensor

wait_for_partition = SqlSensor(
    task_id="wait_for_db_ready",
    conn_id="postgres_dw",
    sql="SELECT COUNT(*) FROM audit_log WHERE dt = '{{ ds }}' AND status = 'READY';",
    mode="reschedule",
    poke_interval=180,
)

```

---

## Complete DAG Wiring Example (Classic `with DAG` + `>>`)

```python
from datetime import datetime
from airflow import DAG
from airflow.providers.standard.operators.empty import EmptyOperator
from airflow.providers.standard.operators.python import PythonOperator

with DAG(
    dag_id="classic_etl_dag",
    schedule="@daily",
    start_date=datetime(2026, 1, 1),
    catchup=False,
) as dag:

    start = EmptyOperator(task_id="start")

    extract = PythonOperator(
        task_id="extract",
        python_callable=lambda: [1, 2, 3],
    )

    def pull_and_process(**kwargs):
        items = kwargs["ti"].xcom_pull(task_ids="extract")
        print(f"Processing {len(items)} items")

    transform = PythonOperator(
        task_id="transform",
        python_callable=pull_and_process,
    )

    # Bitshift operators define dependencies
    start >> extract >> transform

```