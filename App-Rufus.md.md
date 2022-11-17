# DIY the Software System of your PC - Rufus
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 29th Oct 2022  

<a name="toc" />

[toc]

## Rufus- preface

**Rufus** is an app to make your USB Flash Drive an OS Installer.

**pros**: FOSS, powerful, stable, easy of use, lightweigh(1.3MB as of 2022, [Version](terms.md#version) 3.20)  
**cons**: only under Windows

**official Website**: https://rufus.ie

[back to toc](#toc)

## Rufus - Chapter 0: prerequisite

+ you have a **USB Flash Drive** of at least **8G** outside the [PC](terms.md#pc)
+ you have ***NO*** ***DATA*** you need on this USB Flash Drive, or you have ***[BACKUP](BACKUP.md)***ed them
+ you have the **[File](terms.md#file) of the OS Installer**
+ you have a **[PC](terms.md#pc)** [Running](terms.md#run) **Windows**
+ you have a **network** connection

[back to toc](#toc)

## Rufus - Chapter 1: Download an Installer 

Download simply means to Copy [File](terms.md#file)(s) from another computer to the one you're using via network:

1. launch a Browser
2. access https://rufus.ie/
3. Scroll down to the section of `Download`
4. Click `Rufus 3.20`(as of 2022) to Download <a name="version" />(here '3.20' is the [Version](terms.md#version) number)

![IMG](https://www.jea123.tk/img/App-Rufus-DL-1.png)

once done, the *`.exe`* [File](terms.md#file) (*`rufus-3.20.exe`*) should be under such a Path:  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`rufus-3.20`*, that's probably because its Extension is hidden, and it could be shown by [Configuring Windows] (OS-Win10.md#cfg-fs)
    
<u>**e.g.**</u> your username is 'BidenCurve', then the Path is:  
*`C:\Users\BidenCurve\Downloads\`*

PS: '\' is the "Path Separator" in Windows

![IMG](https://www.jea123.tk/img/App-Rufus-DL-2.png)
 
---

by the way, if you're using GNU/Linux to Download, then the *`.exe`* [File](terms.md#file) should be under such a Path:  
*`/home/YOUR-USERNAME/Downloads/`*

PS: '/' is called "Path Separator" in GNU/Linux

PS2: you may ask why '\' and '/' if you're inquisitive? why not just '/', as '/' was used as "Path Separator" much earlier than '/'? I guess that's because Microsoft wanted to be different :)

---
    
[back to toc](#toc)

## Rufus - Chapter 2: (for ***SECURITY***; optional) Verify the Installer <a name="verify" />

(1.) launch a Browser

(2.) access https://rufus.ie/

(3.) Scroll down to the section of `Usage`

(4.) see `Akeo Consulting`? don't know what it means? that's all right, just follow me

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-0.png)

(5.) launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) <a name="hotkey-we" />

(6.) Click `Downloads`

(7.) Right-Click the *`.exe`* [File](terms.md#file) (*`rufus-3.20.exe`*), then on the [Context Menu](terms.md#context-menu), Click `Properties`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-1.png)

(8.) in the pop-up Dialog (I call it `Dialog 1`), Click `Digital Signatures`, then Click the 1st item in the `Signature list`, then Click `Details`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-2.png)

(9.) in the 2nd pop-up Dialog (I call it `Dialog 2`), do you see `This digital signature is OK.` and `Akeo Consulting`? watch carefully: the latter must be identical to what you've seen at https://rufus.ie/

then Click `View Certificate`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-3.png)

(10.) in the 3rd pop-up Dialog (I call it `Dialog 3`), do you see `Akeo Consulting` again? 

also, do you see `Valid from` ... ? ensure it's not expired

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-4.png)

(11.) Click `OK` in Dialog 3

(12.) Click `OK` in Dialog 2

(13.) Click `OK` in Dialog 1

[back to toc](#toc)

## Rufus - Chapter 3: Install 

needn't

[back to toc](#toc)

## Rufus - Chapter 4: Configure 

needn't

[back to toc](#toc)

## Rufus- Chapter 5: use

---

first of all, **plug** the prepared USB Flash Drive into a USB Port of the [PC](terms.md#pc) (better **USB 2.0**, which is ***NOT*** painted in **blue**, the color for USB 3; better **without an extended USB cable**; better a **rear instead of a front** Port if your [PC](terms.md#pc) is not a laptop).

at this moment, you can launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) to verify it's [Mount](terms.md#mount)ed

<u>**e.g.**</u> I use a USB Flash Drive of 8G Labeled `FLA_D_WIN`, and you can see it's [Mount](terms.md#mount)ed as *`D:`*(read as "Drive D")

PS: sometimes you see nothing, but it's still possible that everything is OK. maybe Windows couldn't recognize the USB Flash Drive but Rufus could.

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0PRE.png)

---

next, launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) & navigate to and Double-Click the Downloaded Rufus *`.exe`* [File](terms.md#file) to launch Rufus (

if out pops a Dialog titled `User Account Control`, just Click `Yes`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0.png)

if out pops a Dialog asking you `Do you want to allow Rufus to check for application updates online?`, just Click `No`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0b.png)

well, now let' start formally!

---

(1.) we find `FLA_D_WIN` is already selected in the `Device` section

![IMG](https://www.jea123.tk/img/App-Rufus-Run-1.png)

**if not**, select it from from the Dropdown List in the `Device` section. details of how:

1. Click `\/` on the rightmost of the bar below `Device`. now you should see a Dropdown List of devices
2. select our device: 
    1. Move your mouse so that the mouse Cursor points at the device you select
    2. Click on it

(2.) select, in the `Boot selection` section, the [File](terms.md#file) of the OS Installer (an *.iso* [File](terms.md#file)). details of how:

(2.1.) Click `SELECT`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2.png)

(2.2.) navigate to the [File](terms.md#file) of the OS Installer & Click it, then Click `Open`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2b.png)
![IMG](https://www.jea123.tk/img/App-Rufus-Run-2c.png)

now you can see the [File](terms.md#file) of the OS Installer is selected

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2MOD.png)

(3.) (optional) we can also Verify the [File](terms.md#file) of the OS Installer here by Clicking the symbol of check:

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3.png)

after some seconds(or minutes), there pops a Dialog displaying the [Hashes/Checksums](terms.md#hash) of the [File](terms.md#file) of the OS Installer.  
usually there should be nothing wrong.  

Click `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3b.png)
 
(4) if your [PC](terms.md#pc) is too old, `GPT` should be adjust to `MBR` while `UEFI` should be adjust to `BIOS`. details of how:

1. Click `\/` on the rightmost of the bar below `Partition scheme`. now you should see a Dropdown List of 2 items: `GPT` and `MBR`
2. select `MBR`: 
    1. Move your mouse so that the mouse Cursor points at `MBR`
    2. Click on it

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4.png)

now you can see `MBR` is selected, and also `BIOS` is selected automatically accordingly

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4MOD.png)

PS: how to know that your [PC](terms.md#pc) is too old? one method is:

if you see some Screenshot like below when Installing OS:

(tbd) 
 
(5.) Click `START`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5.png)

if out pops a Dialog like this, Click `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5b.png)

if out pops a Dialog ***WARNING*** you, just confirm. ready? then Click `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5c.png)

wait for some minutes to some tens of minutes

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5d.png)

(6.) when you see `READY` highlighted in green, it's done. (if any Dialog appears, Click `Close`). Click `CLOSE`, which is right next to `START`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-6.png)

and now you can see the USB Flash Drive is reLabeled and is used much of its Space

![IMG](https://www.jea123.tk/img/App-Rufus-Run-6POST.png)

---

last but not least, don't forget to **[safely remove](OS-Win10.md#safely-remove)** your USB Flash Drive

---

[back to toc](#toc)
