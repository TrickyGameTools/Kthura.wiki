Some issues can always happen, and they do not always have to be caused by bugs, either.

# Error when running the Editor from the launcher
![image](https://user-images.githubusercontent.com/11202073/55674987-0efbf500-58bc-11e9-85ae-adcb8684cb3d.png)

The launcher only sets things right for you in order to launcher the editor properly. The editor, a file named KthuraEdit.exe needs to be present in the same folder as where the launcher (Kthura.exe) is located. If that is not the case that error will pop up. What could be causing that?

- Your installation process could have gone wrong. Maybe you need to delete you installation and re-install Kthura.
- Some virus scanners are more harmful than the malware they need to protect you against, and they can sometimes delete .exe files without a warning (something an HONEST program does not do IMHO). Especially when called by launchers, such as Kthura does. Deactivate those virus scanners or make sure the executable belonging to Kthura are whitelisted. 
- If you build Kthura from the source code, did all compilation processes go well. Were there no errors thrown? Did you use the KthBuild.ps1 script?
- You sure nobody did mess with your installation? If so, best reinstall!


# Case sensitivity in files

What is VERY important to note when using Kthura is that it's entirely based on JCR6, and the only thing JCR6 handles case sensitively when it comes to file names is the name of its "main files" if stored on a case sensitive file system.

The contents of a JCR6 file are always sought CASE INSENSITIVELY.

Now specifically Linux users who are using ports of Kthura (not officially supported on the moment this document was written, to which this line was added on Apr 6, 2021) should be noted that Kthura can only seek its textures through JCR6 too. The editor is coded to fool JCR6 to think that some real directories are JCR6 files, however by doing so it will also avoid the original file system's case sensitivity, so that means that even in Linux the textures will be sought case insensitively meaning it will deem "mytexture.png" and "MyTexture.png" as the same file and when both exist in the same directory you can be in for a bit of trouble as there is no telling which one Kthura will pick up as a result (mostly the last one the code fooling JCR6 finds). It goes without saying this can lead to nasty results.

Why is this, you ask? This is because Kthura was primarily developed to make it possible to merge all maps and their required assets into one big JCR6 file for the games using this system, and since it will all then be in one big JCR6 file the case sensitivity will also be voided in the process. That's why.

Of course when you use Kthura with an alternate Kthura engine reading the exported .xml files you can create this may be less efficient if you really take value in case sensitivity. What should be noted is that the texture file names are added into the map with the same upper and lower case settings as JCR6 encounters them, so as long as you have no dupe files because of using the same name with different case, you should normally be fine. 