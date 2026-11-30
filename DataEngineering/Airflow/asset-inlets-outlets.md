# Asset과 inlets·outlets

> Asset은 데이터를 나타내는 객체이고, inlets·outlets는 그 데이터와 태스크의 관계를 선언하는 설정이다.

## 1. Asset

테이블이나 파일처럼 파이프라인에서 사용하는 데이터를 URI로 표현한 객체이다.

```python
from airflow.sdk import Asset

raw_orders = Asset("mysql://Doris/default/raw.orders")
daily_orders = Asset("mysql://Doris/default/gold.daily_orders")
```

Asset을 선언한다고 실제 데이터를 가져오거나 파일을 생성하는 것은 아니다. Airflow가 데이터를 식별하고 갱신 이력과 작업 관계를 관리하는 데 사용한다.

Airflow 2.x 의 Dataset이 3.x으로 업데이트되면서 Asset으로 이름이 변경되었다. event 기반하여 스케줄러를 동작된다는 점에서 하는 역할은 비슷하다. 

우리가 해결한 트러블슈팅에서는 Airflow 3.2부터 지원하는 asset partitioning을 활용했다.
producer에 `CronPartitionTimetable`을 설정하면 스케줄 기준의 날짜가 `partition_key`로 기록되고, consumer는 `PartitionedAssetTimetable`로 같은 날짜 키를 전달받을 수 있다.
실제 적재·가공 로직도 이 날짜 키를 기준으로 처리하도록 구현해야 한다.

```python
from airflow.sdk import DAG, CronPartitionTimetable, PartitionedAssetTimetable, task

# producer: 파티션 스케줄을 명시해야 날짜 키가 생성된다.
with DAG(
    dag_id="produce_orders",
    schedule=CronPartitionTimetable("0 0 * * *", timezone="UTC", key_format="%Y-%m-%d"),
    catchup=False,
):
    @task(outlets=[raw_orders])
    def produce(dag_run=None):
        # 실제 적재 로직도 이 날짜를 처리하도록 구현한다.
        print(f"적재 대상 날짜: {dag_run.partition_key}")

    produce()

# consumer: 같은 파티션 키를 전달받는다.
with DAG(
    dag_id="consume_orders",
    schedule=PartitionedAssetTimetable(assets=raw_orders),
    catchup=False,
):
    @task(inlets=[raw_orders])
    def consume(dag_run=None):
        print(f"가공 대상 날짜: {dag_run.partition_key}")

    consume()
```

또한 Airflow 3.3부터는 `PartitionedAtRuntime`을 사용해 태스크 실행 중에 파티션 키를 결정할 수도 있다.
`add_partitions()`로 여러 날짜의 갱신 이벤트를 발행하면, consumer가 날짜별로 나누어 처리하도록 연결할 수 있다.

```python
from airflow.sdk import DAG, PartitionedAtRuntime, task

# 자동 스케줄 없이 수동 실행하며, 날짜 키는 태스크 실행 중에 지정한다.
with DAG(dag_id="reload_orders", schedule=PartitionedAtRuntime(), catchup=False):
    @task(outlets=[raw_orders])
    def reload(outlet_events=None):
        dates = ["2026-11-28", "2026-11-29"]
        # 위 날짜들의 실제 적재가 성공한 뒤, 날짜별 갱신 이벤트를 발행한다.
        outlet_events[raw_orders].add_partitions(dates)

    reload()
```

consumer가 `PartitionedAssetTimetable(assets=raw_orders)`를 사용하면, 각 날짜 키에 대응하는 별도 run이 생성된다.


### 우리 Doris의 Asset URI 규칙

OM에 등록된 Doris 테이블과 계보를 연결하기 위해 다음 형식을 사용한다.

```text
mysql://Doris/default/{Doris DB명}.{테이블명}
예: mysql://Doris/default/raw.orders
```

`Doris`는 OM 서비스명, `default`는 OM의 database 구분값이다. Doris의 DB명은 OM의 schema에 대응하므로, 위 예시의 `raw`는 schema, `orders`는 테이블에 해당한다.

## 2. inlets·outlets

`inlets`·`outlets`는 태스크와 데이터의 관계를 명시하는 설정이다.

| 설정 | 의미 | 테이블 기준 표현 |
| --- | --- | --- |
| `inlets` | 태스크가 사용하는 데이터 | 원천 테이블 |
| `outlets` | 태스크가 생성·갱신하는 데이터 | 적재 대상 테이블 |

```python
from airflow.sdk import task

@task(inlets=[raw_orders], outlets=[daily_orders])
def aggregate_orders():
    # 실제 집계·저장 로직은 별도로 구현한다.
    ...
```

`inlets`은 원천 Asset을 명시하며, 해당 Asset의 이전 갱신 이벤트를 조회할 수 있다. `outlets`은 적재 대상 Asset을 명시하며, 태스크가 성공하면 해당 Asset의 갱신 이벤트가 발행된다.

## 3. Asset 갱신으로 DAG 실행하기

Asset을 task의 `outlets`에 선언하면, 해당 task가 성공했을 때 Asset 갱신 이벤트가 발행된다.
`schedule`가 해당 Asset으로 설정된 Dag들은 이 이벤트를 감지하여 실행된다. 

즉, task의 `outlets`는 **이 Asset이 갱신됐다고 알리는 설정**, DAG의 `schedule`은 **이 Asset의 갱신을 실행 조건으로 사용하는 설정**이다.

`inlets`은 해당 task가 사용하는 Asset을 명시하는 것이며, 갱신을 기다리거나 DAG를 자동 실행하는 조건은 아니다. 이 이벤트 기반 실행은 OpenLineage 연동 없이도 Airflow 내부에서 동작한다.

## 참고 링크

- [Airflow Asset Definitions](https://airflow.apache.org/docs/apache-airflow/3.0.0/authoring-and-scheduling/assets.html)
- [Airflow Asset-Aware Scheduling](https://airflow.apache.org/docs/apache-airflow/3.0.0/authoring-and-scheduling/asset-scheduling.html)
- [Airflow 3.2 Asset Partitions](https://airflow.apache.org/docs/apache-airflow/3.2.0/authoring-and-scheduling/assets.html#asset-partitions)
- [Airflow 3.3 실행 중 파티션 키 지정](https://airflow.apache.org/docs/apache-airflow/3.3.2/authoring-and-scheduling/assets.html#setting-partition-keys-at-runtime)
