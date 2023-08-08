The goal of this project was to develop a very small footprint reusable real-time scheduler that would be demonstrated by a synthetic PWM.

# Scheduler - `soft/src/task.c`

A fairly standard round-robin 'main loop' function scheduler with two notable exceptions:

1. Task functions are registered with a macro in `soft/inc/task.h` which adds a function pointer to a special region of flash memory. This allows the list of tasks to easily be configured automatically at compile time.
2. Each task function accepts and returns its scheduling expectation. To clarify, each task is called with the number of milliseconds elapsed since it was last called and return the maximum number of milliseconds that may elapse before it is next called.
3. Initialisation and Shutdown are handled by special values `TASK_STARTUP` and `TASK_SHUTDOWN` passed to and returned from the task functions. Any task may schedule a shutdown by returning `TASK_SHUTDOWN`. A task that doesn't care when it might be called again may return `TASK_STARTUP`.
