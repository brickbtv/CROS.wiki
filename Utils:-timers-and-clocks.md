In reason to limited hardware timers, and to avoid timers collision, this util proveds an unlimited timer handlers. 
___
```c
int timers_add_timer(unsigned int ms, F_TIMER_CBACK timer_cback);
void timers_del_timer(unsigned int timer_number);
```
Used to create/remove timer handler. Timer handler will be returned by an add function. When timer triggered, util calls 
`F_TIMER_CBACK` function defined like: 
```c
typedef void (*F_TIMER_CBACK)(unsigned int timer_number, void * userdata);
```
___
Utility absorbs apllication `SDK_PRC_MESSAGE_CLK` event in application events callback like: 
```c
void msgHandler(int type, int reason, int value, void * userdata){
	switch (type){
		case SDK_PRC_MESSAGE_CLK:
			timers_handleMessage(type, reason, value, userdata);
                        ...
```
by a function 
```c
void timers_handleMessage(int type, int reason, int value, void * userdata);
```