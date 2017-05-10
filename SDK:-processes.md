## Common

Processes are running in user-mode and working with SDK functions. 
System provide preemptive multitasking and events system. 

## Event system

Events loop can be organized like:

```c
while(1){
    while (sdk_prc_haveNewMessage()){
        sdk_prc_handleMessage(msgHandler, NULL);
    }
    sdk_prc_sleep_until_new_messages();
}
```
Events callback should be defined by user: 
```c
void msgHandler(int type, int reason, int value, void * userdata){
    switch (type){
        case SDK_PRC_MESSAGE_CLK:
            ...
        case SDK_PRC_MESSAGE_NIC:
            ...
        case SDK_PRC_MESSAGE_KYB:
            ...
    }
}
```
___
```c
void sdk_prc_create_process(unsigned int entry_point, char * name, char * arg_line, unsigned int * parent_canvas);
```
New process takes ~10kB of stack memory and ~20kB of heap. 
Process can use canvas of parrent process (for console apps)
___
```c
unsigned int sdk_prc_sleep(unsigned int ms);
void sdk_prc_sleep_until_new_messages();
```
Process will stop execution to specified time or until new messages. Sheduller will not call process.
___
```c
unsigned int * sdk_prc_getCanvas();
```
Return process canvas, or canvas of parent process, if it was specified at process creation.
___
```c
bool sdk_prc_haveNewMessage(void);
void sdk_prc_handleMessage(F_PRC_MSGCBACK cback, void * userdata);
```
Process loop support. `F_PRC_MSGCBACK` defined like:
```c
typedef void (*F_PRC_MSGCBACK)(int type, int reason, int value, void * userdata);
```
___
```c
bool sdk_prc_is_focused(void);
```
return focus status. At the time, only one app can be focused. Focus can be changed at process kill or by a `INS+[` and `INS+]` hotkeys.
___
```c
void sdk_prc_die(void);
```
Kills current process.