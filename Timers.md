# Timers

Software timers are activated in the `projectdefs.h` file as follows:
```c
    /* LibreRTOS definitions. */
    #define LIBRERTOS_MAX_PRIORITY       3  /* integer > 0 */
    #define LIBRERTOS_PREEMPTION         0  /* boolean */
    #define LIBRERTOS_PREEMPT_LIMIT      0  /* integer >= 0, < LIBRERTOS_MAX_PRIORITY */
    #define LIBRERTOS_SOFTWARETIMERS     1  /* boolean */
    #define LIBRERTOS_STATE_GUARDS       0  /* boolean */
    #define LIBRERTOS_STATISTICS         0  /* boolean */
```