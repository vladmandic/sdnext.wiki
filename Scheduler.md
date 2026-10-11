# Scheduler

The Scheduler in SD.Next is a background job queue for generation requests.  
It lets you submit a generation request, continue working, and let SD.Next process the task when the system is ready or at a later preferred time.

## What it does

The Scheduler is useful when you want to:

- keep working while a large generation is running in the background
- queue multiple requests and process them one after another
- run a job later or keep it ready for a preferred order
- revisit or adjust a queued task before it starts

It supports the same core generation workflows you already use in SD.Next: **Image** (includes *txt2img, img2img and control*) and **Video**

> [!IMPORTANT]
> Scheduler is not available in legacy UI or legacy txt2img/img2img tabs

## How to use it

1. Open an image or video generation tab and configure your prompt, model, and settings.
2. Click **Schedule** instead of **Generate**.
3. SD.Next stores the request in the Scheduler queue.
4. You can keep working or open the queue to check status, delay, pause, or reorder tasks.

Each task keeps the prompt, model, and media inputs with it so it can be processed later without losing context.

## Scheduler state

Scheduler itself can be in one of the following states:
- **Active**: the scheduler will process any tasks in the queue
- **Paused**: the scheduler is temporarily halted
- **Auto**: the scheduler will run during preferred start/end active time

## Scheduler execution

Each task can be **Queued** or **Scheduled**

- **Queue**  
  This is the default state when task is added to scheduler  
  Queued tasks will be processed in the order they were added to the queue: FIFO (First In, First Out). You can re-order tasks in the queue view to change their execution order.
- **Scheduled**  
  Each scheduled task has a specific time set for execution.

## Task editing

You can edit a task before it starts processing. This includes changing the prompt, model, and other generation settings. Editing is only available for tasks that are still in the **Queued** or **Scheduled** state.

## Task actions

The Scheduler lets you manage queued work without restarting or re-entering all settings:

- **Run now**: start a queued job immediately
- **Pause**: stop a queued job temporarily
- **Resume**: continue a paused task later
- **Reorder**: move tasks up or down in the queue
- **Delete**: remove a task that is no longer needed

## Task status

A task can be in one of these states:

- **Scheduled**: waiting in the queue
- **Running**: currently being processed
- **Paused**: temporarily held
- **Completed**: generation finished
- **Failed**: the task did not complete successfully

From the queue view, you can review the job history and see whether a task is waiting, active, or already finished.

## Database

Scheduler uses SQLite as its underlying database to store queued tasks and their states. This allows the scheduler to persist tasks even if the application is restarted  
You can configure the database location in *Settings -> System Paths*,  
default is `models/scheduler/scheduler.db`  

Database includes:
- Task parameters: all parameters related to the task, including prompt, model, and generation settings
- Input media: all media files associated with the task (e.g. image used for img2img workflow)
- Task result: generation infotext and processing timers

> [!NOTE]
> Output media is NOT stored in the database and is saved as-usual in the designated output directory

## API

Scheduler is implemented and available through a RESTful API in `/sdapi/v1/scheduler` namespace  
See runtime generated API documentation at `/docs` for details  
