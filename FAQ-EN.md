- [Notes](#notes)
- [Requirements](#voraussetzung)
- [How do I use the newest version of the RSLHelper?](#neue_version)
- [How to start the RSLHelper as admin](#rights)
- [The update is going wrong. What can I do?](#update)
- [I startet the helper, but the game will not start. What is wrong?](#start)
- [I get a socket message as I am updating. What should I do?](#socket_fehler)
- [I get a code 5 error, when I start the helper. What now?](#code5_fehler)
- [My antivirus gives a warning, there is a virus or trojan in the updater. Is it secure?](#sicherheit)
- [I get errors if I start the helper and it try to update. Why?](#antivirus)
- [My browser locks the download. What now?](#herunterladen)
- [I get a "not logged in" or "Nicht eingeloggt" message, if I use the updater.](#nicht_eingeloggt)
- [I don't have a rslhelper.exe in my folder, but a rslhelpernew.exe. Is this correct?](#rslhelpernew)
- [I started the helper, but it says "No champion data". What did I do wrong?](#keine_helden)
- [If I open the helper, it crashes the game and itself. What can I do?](#crashes)
- [The helper is starting, but I get no champs data. What to do?](#starttime)

***

<a name="notes"></a>
## Notes

At first: There is no installation routine anymore. Just the RSLHelper itself.

To avoid confusions, please deinstall all older versions of the RSLHelper. This includes shortcuts, links or icons on your desktop or the windows start menu. If there is a shortcut, it could lead to an older version or even a non existent directory.

Now you have to create a new directory for the RSLHelper. You can create it, therever you like but it should be writeable. We recommend a directory under your documents (f.e. documents\RSL_Helper)

It's not a good idea, to put the RSLHelper on a cloud (OneDrive, GoogleDrive, etc.) Cause of the synchronisation there are possibilitys that you get a access failure. And to avoid other conflicts, you should not set the dir in »program files« or on your desktop.

And remember: There is no install routine anymore. If you start the rslhelper.exe in a directory, it will download all files and folders into it.

! Keep the path in mind or note it !

<a name="voraussetzung"></a>
## Requirements

For the RSLHelper to function you need the Visual C++ redist package. You can download it free from Microsoft.

The latest package you can get here: https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170

<a name="neue_version"></a>
## How do I use the newest version of the RSLHelper?

As the routine has changed, there is no initial setup for the helper anymore and also no updater. The latest version of the RSLHelper you can get at Farbstoff discord server in the channel #news-bugs-links-helper.

Download the RSLHelper.exe. Mostly it is located under your download directory after the download.

Now you have to move the RSLHelper.exe in your new directory and start from there with administrator rights. It will download all necessary files for using the RSLHelper.

If the helper starting and working without problems, you are free to create a shortcut again. But remind the new path (as said before!)

<a name="rights"></a>
## How to start the RSLHelper as admin

Open the rslhelper.exe properties. Choose the tab »Compatibility« and the check the box »Run this program as an administrator«. Click »Ok«.

![](https://github.com/FarbstoffRSL/RSL-Helper/blob/master/adminrights.jpg)

<a name="update"></a>
## The update is going wrong. What can I do?

Close the helper and start the »finishupdate.bat«". The batch file will delete the old rslhelper.exe, rename the rslhelpernew.exe and start the RSLHelper afterwards.

<a name="start></a>
## I startet the helper, but the game will not start. What is wrong?

From time to time, PlariumPlay needs a long time to start. Give it 5 minutes. If it has not startet, close the RSLHelper and try again.

<a name="socket_fehler"></a>
## I get a socket message as I am updating. What should I do?

This error means, your internet connection is not able to connect to the update server. First off all look into your firewall settings if port 8989 is free. That could also be in your firewall settings of your router. Otherwise you can use a other internet connection (mobile tunnel or vpn).

As in the new version, you should not get this error again.

<a name="code5_fehler"></a>
## I get a code 5 error, when I start the helper. What now?

Mostly this message means, you did not installed the latest Microsoft C++ redist package. Install this and after a restart of your computer, the error should be gone. Even if you have installed the package, a reinstall mostly helps.

The latest package you can get here: https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170

<a name="sicherheit"></a>
## My antivirus gives a warning, there is a virus or trojan in the updater. Is it secure?

Yes, it is secure. The helper is not certified by Microsoft as it is expensive. So an antivirus programm often sends a warning for an .exe file. You have to set your anti virus programm to let the RSLHelper work.

Farbstoff has never and will never implement any security risks. Last viruscheck: https://www.virustotal.com/gui/file/085432e99869f060185cba8e91c742eb74b3cb897cccdb314346899cdb812017?nocache=1

<a name="antivirus"></a>
## I get errors if I start the helper and it try to update. Why?

It is most likely that your antivirus software is blocking rslhelper.exe. Create an exception for it and start the helper again.

<a name="herunterladen"></a>
## My browser locks the download. What now?

As said in the anti virus message, a browser also mostly don't like a .exe file. You have to look in your browser setting, how you set the browser to download the file anyways. Do a google search for that.

<a name="nicht_eingeloggt"></a>
## I get a "not logged in" or "Nicht eingeloggt" message, if I use the updater.

You're using a older version of the updater and did not follow our instructions in this howto. Scroll up and do it again. This time reading it and follow the steps ;)

<a name="rslhelpernew"><a>
## I don't have a rslhelper.exe in my folder, but a rslhelpernew.exe. Is this correct?

No, it's not correct. It means, the update of the rslhelper.exe got wrong. Delete rslhelper.exe and rslhelpernew.exe and try again.

<a name="keine_helden"></a>
## I started the helper, but it says "No champion data". What did I do wrong?

Just do one run (Campaign or dungeon, as you like) in Raid manualy. After that the helper should get your data.

If that message pops up then you want to do a multi level XP run, please make sure, you have champions of level 1.

<a name="crashes"></a>
## If I open the helper, it crashes the game and itself. What can I do?] (#crashes)

Some of you have the problem that the game crashes when starting the tool. Currently only the closing of raid and plarium helps. After that you can restart the helper.

1. Close Raid, PlariumPlay and RSL Helper
2. Open RSL Helper

The RSLHelper will open PlariumPlay and Raid afterwards.

! It's very recommended, that the RSLHelper opens PlariumPlay and Raid to avoid another issues !

<a name="starttime></a>
## The helper is starting, but I get no champs data. What to do?

Close rslhelper, raid and plariumplay. Go to the folder documents\RSLHelper\Config and open the rslhelper.ini with a texteditor.

There should be a entry under the point [Raid]:

StartWaitTime=1000

If it is not, you can write it in.

Raise the time in steps of 500 (1500,2000, etc), till the champion pictures will be shown. 