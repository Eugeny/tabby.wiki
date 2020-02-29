This guide will help you capture the content from your terminal to help us debug any display issues.

See also: [Posting session output](https://github.com/Eugeny/terminus/wiki/Posting-session-output)

> This only works starting with Feb 6 2019 nightly build or Alpha 102

> Please be advised that the **entire scrollback** from the current terminal will be copied. We recommend clearing the terminal first (`Ctrl-L`) and reproducing the issues in a "clean state".

1. Press `Ctrl`-`Alt`-`Shift`-`3` (all platforms) to copy

2. Paste the data into your GitHub ticket reply. It will be automatically formatted, for example:

```"\u001b[40m eugene@Eugenes-MBP \u001b[30;44m ~/Work/terminus \u001b[34;43m\u001b[30m  appx ● \u001b[33;49m\r\n\u001b[0m "```

***

If the data is too long to post directly in the message body, you can save it to file instead by pressing `Ctrl`-`Alt`-`Shift`-`1` (all platforms)