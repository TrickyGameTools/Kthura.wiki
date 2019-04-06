Some issues can always happen, and they do not always have to be caused by bugs, either.

# Error when running the Editor from the launcher
![image](https://user-images.githubusercontent.com/11202073/55674987-0efbf500-58bc-11e9-85ae-adcb8684cb3d.png)

The launcher only sets things right for you in order to launcher the editor properly. The editor, a file named KthuraEdit.exe needs to be present in the same folder as where the launcher (Kthura.exe) is located. If that is not the case that error will pop up. What could be causing that?

- Your installation process could have gone wrong. Maybe you need to delete you installation and re-install Kthura.
- Some virus scanners are more harmful than the malware they need to protect you against, and they can sometimes delete .exe files without a warning (something an HONEST program does not do IMHO). Especially when called by launchers, such as Kthura does. Deactivate those virus scanners or make sure the executable belonging to Kthura are whitelisted. 
- If you build Kthura from the source code, did all compilation processes go well. Were there no errors thrown? Did you use the KthBuild.ps1 script?
- You sure nobody did mess with your installation? If so, best reinstall!