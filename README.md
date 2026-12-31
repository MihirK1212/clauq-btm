# clauq-btm

Claude-Queue Background Task Manager. Run named async executors inline or on Celery workers, with Redis for task state, queues, and events.

[![PyPI version](https://img.shields.io/pypi/v/clauq-btm)](https://pypi.org/project/clauq-btm/)
[![Python](https://img.shields.io/pypi/pyversions/clauq-btm)](https://pypi.org/project/clauq-btm/)

Install from [PyPI](https://pypi.org/project/clauq-btm/0.1.0/):

```bash
pip install clauq-btm
```

From this repo:

```bash
pip install -e .
```

## Concepts

- **Executor**: `async def (task: ClauqBTMTask) -> Any`. Optional `post_execution(task, result)`.
- **Executor name**: Registry key used by background tasks. Must be registered before `setup()`.
- **Queue ID**: Named queue for a background task. Also the Celery queue name when `default_queues` is set.
- **Sync task**: Runs in-process. No `queue_id` / `executor_name`.
- **Background task**: Persisted in Redis and dispatched to Celery.
- **Status**: `pending` → `in_progress` → `completed` \| `failed` \| `interrupted`

`ClauqBTM` is the app object. `setup()` returns a `BTMTaskManager` used to create, run, look up, and interrupt tasks.

## How to use

### 1. Create, register, setup

Register at least one executor, then call `setup()`. Executors cannot be added after setup.

```python
from clauq_btm import ClauqBTM, ClauqBTMTask

clauq = ClauqBTM(
    redis_url="redis://localhost:6379/0",
    celery_app_name="myapp",
    default_queues=["chat", "jobs"],  # optional; if set, queue_id must be in this list
)

async def process_data(task: ClauqBTMTask):
    return {"ok": True, "input": task.payload}

async def on_done(task: ClauqBTMTask, result):
    print(task.id, result)

# Option A — dict
task_manager = clauq.setup(executors={
    "process_data": {"executor": process_data, "post_execution": on_done},
})

# Option B — register then setup
# clauq.register_executor("process_data", process_data, post_execution=on_done)
# task_manager = clauq.setup()

# Option C — decorator
# @clauq.executor_registry.register("process_data", post_execution=on_done)
# async def process_data(task: ClauqBTMTask):
#     return {"ok": True}
# task_manager = clauq.setup()
```

If Celery/Redis setup fails, `setup()` still returns a manager. Sync execution keeps working; background calls raise `BackgroundTasksUnavailableError`. Check `clauq.is_background_tasks_available`.

### 2. Run tasks

Start the manager before background operations (`async with` or `start()` / `stop()`).

```python
async with task_manager:
    # Sync: executor passed in, result returned
    task, result = await task_manager.create_and_execute_sync(
        executor=process_data,
        payload={"text": "hello"},
        metadata={"chat_id": "c1"},
    )

    # Background: executor looked up by name
    task = await task_manager.create_and_enqueue(
        queue_id="jobs",
        executor_name="process_data",
        payload={"text": "hello"},
        metadata={"chat_id": "c1"},
    )
```

### 3. Inspect, interrupt, subscribe

```python
async with task_manager:
    current = await task_manager.get_task(task.id)
    await task_manager.interrupt_task(task.id)

    async with task_manager.subscribe(queue_id="jobs") as sub:  # omit queue_id for all queues
        async for event in sub:
            print(event.event_type, event.task_id, event.status)
```

Event types: `queued`, `started`, `completed`, `failed`, `interrupted` (`progress` and `log` are reserved).

`ClauqBTM` itself is also an async context manager (`await clauq.start()` / `stop()`).

## Celery registration

Background workers must import the **same module** that registers executors and calls `setup()`. That import builds the Celery app and registers the single worker task `clauq.execute_task`.

```python
# myapp/btm.py  — imported by both the API process and Celery workers
from clauq_btm import ClauqBTM, ClauqBTMTask

clauq = ClauqBTM(
    redis_url="redis://localhost:6379/0",
    celery_app_name="myapp",
    default_queues=["chat", "jobs"],
)

@clauq.executor_registry.register("process_data")
async def process_data(task: ClauqBTMTask):
    return {"ok": True}

task_manager = clauq.setup()
celery_app = clauq.celery_app  # only after setup()
```

Start a worker against that app:

```bash
# default_queues not set — one Celery queue
celery -A myapp.btm:celery_app worker -l info

# default_queues set — listen on those names
celery -A myapp.btm:celery_app worker -Q chat,jobs -l info
```

