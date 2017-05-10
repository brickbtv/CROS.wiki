System provide BSOD message for system faults. 
___
For user applications, you can use: 

```c
void sdk_debug_log(const char * msg);
void sdk_debug_logf(const char * fmt, ...);
```

!!! Remember, debug messages in G4 sent by network device. If you debug network application, you will multiply network messages. !!!