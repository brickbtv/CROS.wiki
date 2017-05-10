Clock SDK provide syscalls to system timer. System timer operates with up to 8 timer handlers. 

!!! To avoid collisions, user apps should use `timers_and_clocks` utility !!!
___
```c
unsigned int sdk_clk_timeSinceBoot(void);
```
Returns time since boot in milleseconds. 
___
```c
void sdk_clk_setCountdownTimer(uint32_t timerNum, uint32_t ms, bool autoReset);
```
Sets up timer with specified handler and delta. If autoReset is true, timer will set up automaticly when the timer is triggered.
___
```c
unsigned int sdk_clk_readCountdownTimer(uint32_t timerNum);
```
Returns the remaining time before the timer has tripped.