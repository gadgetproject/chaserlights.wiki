The goal of this project was to develop a very small footprint reusable real-time scheduler that would be demonstrated by a synthetic PWM.

# Scheduler - `soft/src/task.c`

A fairly standard round-robin 'main loop' function scheduler with two notable exceptions:

1. Task functions are registered with a macro in `soft/inc/task.h` which adds a function pointer to a special region of flash memory. This allows the list of tasks to easily be configured automatically by the build system.
2. Each task function accepts and returns its scheduling expectation. To clarify, each task is called with the *actual* number of milliseconds elapsed since it was last called and returns the *maximum* number of milliseconds that may elapse before it is next called.
3. Initialisation and Shutdown are handled by special values `TASK_STARTUP` and `TASK_SHUTDOWN` passed to and returned from the task functions. Any task may schedule a shutdown by returning `TASK_SHUTDOWN`. A task that doesn't care when it might be called again may return `TASK_STARTUP`.

# Pulse Width Modulator - `soft/src/pwm.c`

A software GPIO driver task function that simulates a fairly advanced hardware PWM block.

1. Configured statically by `#include` of a configuration file - see `soft/etc/pwm.config` for example
2. Theoretically manages any number of GPIO pins
3. Fixed pulse frequency 62.5Hz
4. 16 physical pulse widths available (including 0% and 100% duty) mapped to 256 logical pulse widths 

# Light Sequencer - `soft/src/twinkle.c`

A PWM driver task function that sets the brightness of multiple LEDs.

1. Configured statically by `#include` of a configuration file - see `soft/etc/twinkle.config` for example
2. Theoretically manages any number of PWMs attached to LEDs
3. Abstracts light control with a *position* (0..255) and *brightness* (0..255) paradigm that selects which LEDs are illuminated and how strongly.
