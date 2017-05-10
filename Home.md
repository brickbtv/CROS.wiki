# Project Structure

Main CROS project contains following sub-projects: 
* kernel - Core code running in superuser mode.
* stdlib - Headers and libs for easy integration with external code.
* sdk - Wrappers for syscalls. Used by applications.
* applications - Usermode apps and examples.
* utils - Support tools like FS, timers, GUI etc

# SDK ref

## Screen SDK
Screen SDK operates mostly with `Canvas `structure: 
```cpp
typedef struct Canvas{
	unsigned short* addr;
	unsigned int res_hor;
	unsigned int res_ver;
	unsigned int bytes_per_char;
		
	unsigned int text_color;
	unsigned int back_color;
	
	unsigned short cur_x, cur_y;
} Canvas;
```

List of screen colors are defined like: 

```cpp
typedef enum CanvasColor{
	SCR_COLOR_BLACK = 0x0, 
	SCR_COLOR_BLUE 	= 0x1, 
	SCR_COLOR_GREEN = 0x2, 
	SCR_COLOR_CYAN 	= 0x3, 
	SCR_COLOR_RED 	= 0x4, 
	SCR_COLOR_MAGNETA = 0x5, 
	SCR_COLOR_BROWN = 0x6, 
	SCR_COLOR_WHITE = 0x7 
} CanvasColor;
```
All following functions use Canvas or change his fields, and used to:
___ 
```c
void sdk_scr_setTextColor(Canvas * info, CanvasColor color);
void sdk_scr_setBackColor(Canvas * info, CanvasColor color);
```
change text and backgroud colors for specified canvas.   
___
```c
void sdk_scr_printfXY(Canvas * info, unsigned int x, unsigned int y, const unsigned char* fmt, ...);
```
print formatted string to specified canvas at specified position. 
___
```c
void sdk_scr_putchar(Canvas * info, unsigned int x, unsigned int y, const unsigned char ch);
void sdk_scr_printf(Canvas * info, const unsigned char* fmt, ...);
```
print a char or formatted string to specified canvas. Position of last putted char will be stored into canvas and used to next print call.
___

```c
void sdk_scr_clearScreen(Canvas * info, CanvasColor color);
void sdk_scr_clearArea(Canvas * info, CanvasColor color, int x, int y, int width, int height);
```
clear whole canvas or specified area.
___
