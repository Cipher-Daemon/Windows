

The command below shows interesting characteristics to check and verify if the current user running CMD has permissions to write to it. What is also interesting is that the files dont show its there once the command has ran.

```batch
"cmd.exe /C cmd /c cmd /c echo TestString > C:\Windows\AA.txt > C:\Windows\Temp\BB.txt > C:\Windows\Temp\random.tmp 2>&1"
```

# To DO 🛠️
- [ ] Run the same command with sysinternals Process Monitor running to see what its doing
