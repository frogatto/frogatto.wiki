## How to create a windows mini-dump file.

* Wait till the application shows the stopped working dialog. 
* Open task manager. If on 64-bit windows you need to start the task manager from `C:\Windows\SysWOW64\taskmgr.exe` which is the 32-bit version. We need to use this one since we have a 32-bit process and the 64-bit task manager creates 64-bit dump files which won't work.  If you're on 32-bit windows, just right-click the taskbar and select "Start task manager".
* In the "Processes" tab, select anura.exe (anura.exe *32 on 64-bit system) and right click it. Choose "Create Dump File" from context menu.
* Once the dump file is created a message box will appear with a link to the dump file. You can select and copy the file name from this message box.
* Upload the dump file to some convenient online service and link it to me. WARNING: Dump files tend to be quite large (~255MB) which is something to keep in mind.