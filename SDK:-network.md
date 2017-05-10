Network SDK provide syscalls to network device, and works in async mode.

!!! G4 DevKit binds 0 network address for local debug output !!!
!!! Current state of G4 didn't save network address and changes it after reboot !!!
___
```c
void sdk_nic_send(unsigned int addr, const char * msg, unsigned int size);
void sdk_nic_sendf(unsigned int addr, const char * msg, ...);
```
used to send formatted or constant string to specified network address.
___
```c
int sdk_nic_recv(char * msg, int max_size, int * addr);
```
used to receive new messages from network. If there is no new messages, returns 0.
___
At the moment, all user applications receive `SDK_PRC_MESSAGE_NIC` event in events system, every time when message are sent or received.