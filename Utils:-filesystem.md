Bindings for FatFS. Provides a way to make FS, and simple access to FS. 

___
Main functions are
```c
int fs_mount_drive(int drive_id);
int fs_make_filesystem(int drive_id);
FILE * fs_open_file(const char* path, const char mode);
void fs_close_file(FILE* file);
int fs_write_file(FILE* file, const char * buf);
int fs_read_file(FILE* file, char* buf, unsigned int size, unsigned int* readed_bytes);

int fs_mkdir(const char* path);
int fs_remove(const char* path);

FOLDER * fs_opendir(const char* path);
void fs_closedir(FOLDER* folder);
int fs_readdir(FOLDER* folder, FILEINFO* fileinfo);

int fs_unlink(const char* path);
int fs_chdir(const char* dir);
int fs_chdrive(const char* path);
int fs_getcwd(char * cwd_str, int str_len);
unsigned int fs_getsize(FILE* file);
```

`FILE` and `FOLDER` are simple void pointers to FatFS structures. 
`FILEINFO` is a structure with following content:
```c
typedef struct FILEINFO{
	unsigned int	fsize;			/* File size */
	int	fdate;						/* Last modified date */
	int	ftime;						/* Last modified time */
	short fattrib;					/* Attribute */
	unsigned char fname[13];		/* Short file name (8.3 format) */
	char ftype;						/* d - directory, f - file */
} FILEINFO;
```