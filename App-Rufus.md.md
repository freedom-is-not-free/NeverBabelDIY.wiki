# DIY the Software System of your PC - Rufus
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 29th Oct 2022  

<a name="toc" />

[toc]

## Rufus- preface

**Rufus** is an app to make your Flash Drive an OS Installer.

**pros**: FOSS, powerful, stable, easy of use, lightweigh(1.3MB as of 2022)  
**cons**: only under Windows

**official website**: https://rufus.ie

[back to toc](#toc)

## Rufus - Chapter 0: prerequisite

+ you have a **Flash Drive** of at least **8GB** outside the PC
+ you have ***NO*** ***DATA** you need on this Flash Drive, or you have ***BACKUPed*** them
+ you have the **File of the OS Installer**
+ you have a **PC** Running **Windows**
+ you have a **network** connection

[back to toc](#toc)

## Rufus - Chapter 1: Download an Installer 

1. launch a browser
2. access https://rufus.ie/
3. Scroll down to the section of `Download`
4. Click `Rufus 3.20`(as of 2022) to Download (here '3.20' is the Version, and it will grow bigger if the author of Rufus Upgrades Rufus).

![IMG](https://www.jea123.tk/img/App-Rufus-DL-1.png)

once done, the `.exe` File(`rufus-3.20.exe`) should be under such a **Path**:  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see `rufus-3.20`, that's probably because its Extension is hidden, and it could be shown by doing [this](OS-Win10.md#cfg-fs)
    
<u>**e.g.**</u> your username is 'BidenCurve', then the Path is:  
*`C:\Users\BidenCurve\Downloads\`*

PS: '\' is the "Path Separator" in Windows

![IMG](https://www.jea123.tk/img/App-Rufus-DL-2.png)
 
---

by the way, if you're using GNU/Linux to Download, then the `.exe` File should be under such a Path:  
*`/home/YOUR-USERNAME/Downloads/`*

PS: '/' is called "Path Separator" in GNU/Linux

PS: you may ask why '\' and '/' if you're inquisitive? why not just '/', as '/' was used as "Path Separator" much earlier than '/'? I guess that's because Microsoft wanted to be different :)

---
    
[back to toc](#toc)

## Rufus - Chapter 2: (for SECURITY; optional) Verify the Installer

tbd

[back to toc](#toc)

## Rufus - Chapter 3: Install 

needn't

[back to toc](#toc)

## Rufus - Chapter 4: Configure 

needn't

[back to toc](#toc)

## Rufus- Chapter 5: use

---

first of all, **plug** the prepared USB Flash Drive into a USB Port of the PC (better **USB 2.0**, which is ***NOT*** painted in **blue**, the color for USB 3; better **without an extended USB cable**; better a **rear instead of a front** Port if your PC is a Desktop one).

<u>**e.g.**</u> I use a USB Flash Drive Labeled `FLA_D_WIN`, and you can see it's Mounted as D:(Drive D)

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0PRE.png)

---

next, Double Click the Downloaded Rufus *`.exe`* File to launch Rufus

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

(2.) select the File of the OS Installer (an *.iso* File) in the `Boot selection` section. details of how:

(2.1.) Click `SELECT`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2.png)

(2.2.) navigate to the File of the OS Installer & Click it, then Click `Open`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2b.png)
![IMG](https://www.jea123.tk/img/App-Rufus-Run-2c.png)

now you can see the File of the OS Installer is selected

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2MOD.png)

(3.) we can also Verify the File of the OS Installer here by Clicking the 'check' symbol

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3.png)

after some seconds(or minutes), there pops a Dialog displaying the Checksums/Hashes of the File of the OS Installer.  
usually there should be nothing wrong.  
Click `OK`

(4) if your PC is too old, `GPT` should be adjust to `MBR` while `UEFI` should be adjust to `BIOS`:

but how to know that your PC is too old? one method is:

when you're Installing OS, you see some Screenshot like this:

 tbd 

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3b.png)
  
(5.) Click `START`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4.png)

if out pops a Dialog like this, Click `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4b.png)

if out pops a Dialog ***WARNING*** you, just confirm nothing is wrong. ready? then Click `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4c.png)

just wait for some minutes to some tens of minutes

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4d.png)

(6.) when you see `READY` highlighted in green, it's done. (if any Dialog appears, Click `Close`). Click `CLOSE`, which is right next to `START`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5.png)

and now you can see the USB Flash Drive is reLabeled and is used much of its Space

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5POST.png)

---

last but not least, don't forget to **safely remove** your Flash Drive(there are multiple means to achieve this)

---

[back to toc](#toc)
