Disk drive SDK provide low level access to hard drive.

!!! To work with FatFS applications should use `filesystem` utility !!!

___
```c
void sdk_dkc_read(u32 diskNum, u32 sectorNum, void * data, int size);
void sdk_dkc_write(u32 diskNum, u32 sectorNum, const void * data, int size);
```
Used to low level read/write data from/to hard drive sectors. While read/write is performed, disk takes busy status. 
___
```c
int sdk_dkc_get_disk_info(u32 diskNum, DiskQuery * di);
```
Returns info in structure like: 
```c
typedef struct DiskQuery{
	unsigned int errorCode;
	unsigned int status;
	unsigned int numSectors;
	unsigned int sectorSize;
}DiskQuery;
```
where errorCode can be identified by following enum:
```c
typedef enum HW_DKC_ERROR{
	HW_DKC_ERROR_NOMEDIA = 1,
	HW_DKC_ERROR_BUSY = 2,
	HW_DKC_ERROR_WRITEPROTECTED = 3,
	HW_DKC_ERROR_INVALIDSECTOR = 4,
	HW_DKC_ERROR_UNKNOWN = 5
} HW_DKC_ERROR;
```
___
```c
int sdk_dkc_isReady(u32 diskNum);
```
Returns true if drive is busy