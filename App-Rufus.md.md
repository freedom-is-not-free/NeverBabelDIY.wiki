# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Rufus
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Rufus- preface

**Rufus** is an app to make your USB Flash Drive an [OS](terms.md#os) [Install](terms.md#install)er.

**pros**: [FOSS](terms.md#foss)([here](#license) is how to find out its license on https://rufus.ie/), powerful, stable, easy of use, lightweigh(1.3MB as of 2022, [Version](terms.md#version) 3.20)  
**cons**: only under Windows

**official Website**: https://rufus.ie

[back to toc](#toc)

### Rufus- license <a name="license" />

the license of Rufus could be found on https://rufus.ie/. 

(1.) go to https://rufus.ie/, then press the [Hotkey](terms.md#hotkey) `CTRL+F`('F' means 'Find') <a name="hotkey-ctrl-f" /> 

![IMG](https://www.jea123.tk/img/App-Rufus-License-1.png)

(2.) type `license` in the bar illustrated below and you'll see:

1. a `License` is selected & highlighted
2. `1 of 3 matches`, which means there are three matches for your looking-for, and the `License` selected & highlighted is the 1st of them

now Click the symbol of next-match (like an down arrow `\/`)

![IMG](https://www.jea123.tk/img/App-Rufus-License-2.png)

(3.) see what's happened?

1. another `License` is selected & highlighted
2. `2 of 3 matches`, which means now the `License` selected & highlighted is the 2nd of them

now Click the symbol of next-match (like an down arrow `\/`)

![IMG](https://www.jea123.tk/img/App-Rufus-License-2b.png)

(4.) now see what?

1. the 3rd `license` is selected & highlighted
2. `3 of 3 matches`, which means now the `License` selected & highlighted is the 3rd of them

now Click the symbol of next-match (like an down arrow `\/`)

![IMG](https://www.jea123.tk/img/App-Rufus-License-2c.png)

(5.) now what? it's cycled back to the 1st `License`

![IMG](https://www.jea123.tk/img/App-Rufus-License-2d.png)

(6.) in the end let's learn two useful [Option](terms.md#option)s:

Check `Highlight All` (by Clicking the small square right left next to it)  
see what's happened?

![IMG](https://www.jea123.tk/img/App-Rufus-License-3.png)

Check `Match Case` (by Clicking the small square right left next to it)  
see what's happened? if you can't understand, here is the explanation:

when `Match Case` is Checked, 'Find' becomes [Case-Sensative](terms.md#case-sensative); since the first two 'License'es are capitalized, they do ***NOT*** match

![IMG](https://www.jea123.tk/img/App-Rufus-License-4.png)

## Rufus - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download), [Verify](#verify) & [Run](terms.md#run) Rufus
+ you have a **network** connection 
+ you have the [File](terms.md#file) of the OS [Install](terms.md#install)er
+ you have a **USB Flash Drive** ready for use outside the [PC](terms.md#pc) of at least **8GB**
+ you have ***NO DATA*** you need on this USB Flash Drive, or you have ***[BACKUP](BACKUP.md)***ed them

[back to toc](#toc)

## Rufus - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" /> 

Download means [this](terms.md#download)

1. launch a [Browser](terms.md#browser)
2. access https://rufus.ie/
3. Scroll down to the section of `Download`
4. Click `Rufus 3.20`(as of 2022) to [Download](terms.md#download) <a name="version" />(here '3.20' is the [Version](terms.md#version) number)

![IMG](https://www.jea123.tk/img/App-Rufus-DL-1.png)

once done, the *`.exe`* [File](terms.md#file) (*`rufus-3.20.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`rufus-3.20`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)
    
<u>**e.g.**</u> your username is `BidenCurve`, then the [Path](terms.md#path) is:  
*`C:\Users\BidenCurve\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows

![IMG](https://www.jea123.tk/img/App-Rufus-DL-2.png)
 
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---
    
[back to toc](#toc)

## Rufus - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

(1.) launch a [Browser](terms.md#browser)

(2.) access https://rufus.ie/

(3.) Scroll down to the section of `Usage`

(4.) see `Akeo Consulting`? if yes, go on with our tutorial; if not, look again carefully; if still not, skip Chapter 2: Verify

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-0.png)

(5.) navigate to the *`.exe`* [File](terms.md#file)(*`rufus-3.20.exe`*) [Download](terms.md#download)ed. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. Click `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)

(6.) Right-Click the *`.exe`* [File](terms.md#file) (*`rufus-3.20.exe`*) [Download](terms.md#download)ed, then on the [Context Menu](terms.md#context-menu), Click `Properties`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-1.png)

(7.) on the pop-up Dialog (I call it `Dialog 1`), Click `Digital Signatures`, then Click the item with `sha256`(or `sha1`) in the `Signature list`, then Click `Details`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-2.png)

(8.) on the 2nd pop-up Dialog (I call it `Dialog 2`), do you see `This digital signature is OK.` and `Akeo Consulting`? the latter must be identical to what you've seen at step (4.)

then Click `View Certificate`

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-3.png)

(9.) on the 3rd pop-up Dialog (I call it `Dialog 3`), do you see `Akeo Consulting` again? 

also, do you see `Valid from` ... ? ensure it's ***NOT*** expired

![IMG](https://www.jea123.tk/img/App-Rufus-Verify-4.png)

(10.) close Dialog 3 by Clicking `OK` on it

(10.) close Dialog 2 by Clicking `OK` on it

(10.) close Dialog 1 by Clicking `OK` on it

[back to toc](#toc)

## Rufus - Chapter 3: [Install](terms.md#install) 

needn't

[back to toc](#toc)

## Rufus - Chapter 4: [Configure](terms.md#configure) 

needn't

[back to toc](#toc)

## Rufus- Chapter 5: use

---

first of all, **plug** the prepared USB Flash Drive into a USB Port of the [PC](terms.md#pc) (better **USB 2.0**, which is ***NOT*** painted in **blue**, the color for USB 3; better **without an extended USB cable**; better a **rear instead of a front** Port if your [PC](terms.md#pc) is not a laptop).

at this moment, you can launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) to verify it's [Mount](terms.md#mount)ed

<u>**e.g.**</u> I use a USB Flash Drive of 8G Labeled `FLA_D_WIN`, and you can see it's [Mount](terms.md#mount)ed as *`D:`*(read as "Drive D")

***IMPORTANT***: sometimes you see nothing, but it's still possible that everything is OK. maybe Windows couldn't recognize the USB Flash Drive but Rufus could.

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0PRE.png)

---

next, launch Rufus. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`rufus-3.20.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`rufus-3.20.exe`*) [Download](terms.md#download)ed

if out pops a Dialog titled `User Account Control`, just Click `Yes` <a name="uac" />

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0.png)

if out pops a Dialog asking you `Do you want to allow Rufus to check for application updates online?`, just Click `No`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-0b.png)

well, now let' start formally!

---

(1.) `FLA_D_WIN` is already Selected in the `Device` section

![IMG](https://www.jea123.tk/img/App-Rufus-Run-1.png)

**if not**, Select it from the Dropdown List in the `Device` section. details of how:

1. Click `\/` on the rightmost of the bar below `Device`. now you should see a Dropdown List of devices
2. Select our device: 
    1. Move your mouse so that the mouse Cursor points at the device you are to Select
    2. Click on it

(2.) select, in the `Boot selection` section, the [File](terms.md#file) of the [OS](terms.md#os) [Install](terms.md#install)er (it's an *`.iso`* [File](terms.md#file)). details of how:

(2.1.) Click `SELECT`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2.png)

(2.2.) navigate to the [File](terms.md#file) of the [OS](terms.md#os) [Install](terms.md#install)er & Click it, then Click `Open`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2b.png)

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2c.png)

now you can see the [File](terms.md#file) of the [OS](terms.md#os) [Install](terms.md#install)er is selected

![IMG](https://www.jea123.tk/img/App-Rufus-Run-2MOD.png)

(3.) (optional) we can also Verify the [File](terms.md#file) of the [OS](terms.md#os) [Install](terms.md#install)er here by Clicking the symbol of check:

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3.png)

after some seconds(or minutes), there pops a Dialog displaying the [Hashes/Checksums](terms.md#hash) of the [File](terms.md#file) of the [OS](terms.md#os) [Install](terms.md#install)er.  
usually there should be nothing wrong.  

close the Dialog by Clicking `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-3b.png)
 
(4) if your [PC](terms.md#pc) is too old, `GPT` should be adjust to `MBR` while `UEFI` should be adjust to `BIOS`. details of how:

1. Click `\/` on the rightmost of the bar below `Partition scheme`. now you should see a Dropdown List of 2 items: `GPT` and `MBR`
2. Select `MBR`: 
    1. Move your mouse so that the mouse Cursor points at `MBR`
    2. Click on it

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4.png)

now you can see `MBR` is Selected, and `BIOS` is Selected automatically accordingly

![IMG](https://www.jea123.tk/img/App-Rufus-Run-4MOD.png)

PS: how to know that your [PC](terms.md#pc) is too old? one method is:

if you see a [Screenshot](terms.md#screenshot) like this when [Install](terms.md#install)ing an [OS](terms.md#os):

(tbd) 
 
(5.) Click `START`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5.png)

if out pops a Dialog like this, close it by Clicking `OK`

![IMG](https://www.jea123.tk/img/App-Rufus-Run-5b.png)

if out pops a Dialog ***WARNING*** you, just make sure that you've Selected the correct USB Flash Drive at step (1.) ready? then Click `OK`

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
