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

The timers can be of three types: 
* TIMERTYPE_ONESHOT 
* TIMERTYPE_AUTO or
* TIMERTYPE_NOPERIOD.

 An `one-shot` timer will run once after its period has timed-out after a reset or
 start.

 An `auto timer` will run multiple times after after a reset or start. The auto
 timer resets itself when it runs.

 A `no-period` timer will run once when the timer task is scheduled. It is
 equivalent to a timer with period equal to zero, but avoids being inserted into
 the ordered timers list. It does not use the period information, but user
 should initialize with value 0 as its period.

So three things of importance to notice for timers are:

 `type` - Define the type of the timer. The types can be TIMERTYPE_ONESHOT,
 TIMERTYPE_AUTO or TIMERTYPE_NOPERIOD.

 `period` - Period of the timer. After a reset or start the timer will run
 only after its period has timed-out. The period is determined by the systick
 timer that is created during sytem setup

`function` - Function pointer to the timer function. It will be called by
 timer task when the timer runs. The prototype must be

This is how the typical declaration of a timer function will look like.

```c

struct Timer_t cycleTimer;
/***************************************************
			cycle
Parameters:
void* param

Description: This is a one second timer (1000ms)

Return: None
****************************************************/
void cycle(struct Timer_t* timer, void* param)
{
    (void) param;
    /* Do some things here */
}

void setup()
{
    Timer_init(&cycleTimer, TIMERTYPE_AUTO, 1000, cycle, 0);
    Timer_start(&cycleTimer);
    OS_Start();
}
```

Timers can be controlled by starting, stopping and resetting them.

`Timer_start` - Reset the timer only if it is not running.
```c
Timer_start(&cycleTimer);
```
`Timer_stop` - The timer will not run again until it is started or reset.
```c
Timer_stop(&cycleTimer);
```
`Timer_reset` - For default and auto timers:
 The timer run only after 'period' ticks have passed after now.

 For one-shot timer:
 The timer run as soon as the timer task is scheduled.

```c
Timer_reset(&cycleTimer);
```
