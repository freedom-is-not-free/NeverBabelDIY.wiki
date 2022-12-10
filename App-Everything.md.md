# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Everything
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Everything - preface

**Everything** is an app to Search [File](terms.md#file)(s).

**pros**: [free of charge](https://www.voidtools.com/License.txt), powerful, stable, easy of use, lightweigh(1.8MB as of 2022, [Version](terms.md#version) 1.4.1022)  
**cons**: ***NOT*** [FOSS](terms.md#foss), only under Windows  

**official Website**: https://www.voidtools.com

BTW: actually, [Windows Explorer](App-WindowsExplorer.md) can Search [File](terms.md#file)s too, but that's hard to use.

[back to toc](#toc)

## Everything - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download) & [Verify](#verify) & [Run](terms.md#run) Everything
+ you have a **network** connection

## Everything - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

1. launch a [Browser](terms.md#browser)
2. go to https://www.voidtools.com/
3. you might need to Scroll down to the section of `Download Everything`
4. (more likely)if your [PC](terms.md#pc) is 64-bit, Click `Download Installer 64-bit`

alternate of this step: (less likely)if your [PC](terms.md#pc) is 32-bit, Click `Download Installer`

but how do I know if my [PC](terms.md#pc) is 64-bit or 32-bit?  
Click [here](OS-Win10.md#6432) if you're using Windows (tbd Linux)

![IMG](https://www.jea123.tk/img/App-Everything-DL-1.png)

![IMG](https://www.jea123.tk/img/App-Everything-DL-2.png)

once done, the *`.exe`* [File](terms.md#file) (*`Everything-1.4.1.1022.x64-Setup.exe`* or *`Everything-1.4.1.1022.x86-Setup.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`Everything-1.4.1.1022.x64-Setup`* or *`Everything-1.4.1.1022.x86-Setup`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `GeorgiaSuitcase`, then the [Path](terms.md#path) is:  
*`C:\Users\GeorgiaSuitcase\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---
    
[back to toc](#toc)

## Everything - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

there're two means for Everything:

### mean 1: by Digital Signatures

refer to [Verify Rufus](App-Rufus.md#verify), only this time it's `voidtools` rather than `Akeo Consulting`

### mean 2: by [Hash/Checksum](terms.md#hash)

you can use Windows or GNU/Linux to Verify. here are the details:

#### Everything - Verify by [Hash/Checksum](terms.md#hash), preparation: retrieve the official [Hash/Checksum](terms.md#hash) of Everthing  <a name="prepa" />

1. launch a [Browser](terms.md#browser)
2. go to https://www.voidtools.com/
3. Scroll to bottom
4. Right-Click `SHA256`, then on the [Context Menu](terms.md#context-menu), Click `Save Link As...`
5. on the pop-up Dialog, Click `Save`
6. *`Everything-1.4.1.1022.sha256`*, the official [Hash/Checksum](terms.md#hash) of Everthing, is [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Everything-DL-3.png)

#### Everything - Verify by [Hash/Checksum](terms.md#hash), using Windows + 7-Zip <a name="verify-hash-win" />

preparation: Click [here](#prepa)

the first 4 steps: refer to the first 4 steps of [Verifying Win10](OS-Win10.md#verify-hash-win), only this time it's *`Everything-1.4.1.1022.x64-Setup.exe`* or *`Everything-1.4.1.1022.x86-Setup.exe`* rather than an *`.iso`* [File](terms.md#file)

(5.) compare the calculated [Hash/Checksum](terms.md#hash) with the official [Hash/Checksum](terms.md#hash):

1. Open *`Everything-1.4.1.1022.sha256`* (tbd)
2. compare: they shall be identical (***TIP***: you only need to, usually, compare some first digits and last digits, with your naked eyes)

***TIP***: I arrange the two Windows-s by Switching Window-s & Resizing Windows-s (tbd)

![IMG](https://www.jea123.tk/img/App-Everything-Verify-1.png)

#### Everything - Verify by [Hash/Checksum](terms.md#hash), using GNU/Linux <a name="verify-hash-lin" />

preparation: Click [here](#prepa)

(tbd)

[back to toc](#toc)

## Everything - Chapter 3: [Install](terms.md#install) 

(1.) launch the [Install](terms.md#install)er of Everything. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`Everything-1.4.1.1022.x64-Setup.exe`* or *`Everything-1.4.1.1022.x86-Setup.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`Everything-1.4.1.1022.x64-Setup.exe`* or *`Everything-1.4.1.1022.x86-Setup.exe`*)[Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Everything-Install-1.png)

(2.) **language**: Select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `OK`

![IMG](https://www.jea123.tk/img/App-Everything-Install-2.png)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc). 

(3.) **license**: just Click `I Agree` for otherwise you can't proceed.

![IMG](https://www.jea123.tk/img/App-Everything-Install-3.png)

(4.) **[Install Path](terms.md#install-path)**: needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-Everything-Install-4.png)

(5.) **[Install](terms.md#install) [Option](terms.md#option)s**

needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-Everything-Install-5.png)

(6.) **more [Install](terms.md#install) [Option](terms.md#option)s** including **Start Menu Shortcuts**, **Desktop Shortcut(terms.md#desktop-shortcut)***, **Quick Launch Shortcut**, etc

needn't change, usually. just Click `Install`

![IMG](https://www.jea123.tk/img/App-Everything-Install-6.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes`

![IMG](https://www.jea123.tk/img/App-Everything-Install-UAC.png)

---

(7.) wait for a little time until you see an image like below. Click `Finish`

![IMG](https://www.jea123.tk/img/App-Everything-Install-8.png)

(8.) it's done & Everything has been lauched

![IMG](https://www.jea123.tk/img/App-Everything-Install-9.png)

(9.) [Pin](terms.md#pin) Everything: <a name="pin" />

Right-Click on the [Icon](terms.md#icon) of Everything,  
then in the [Context Menu](terms.md#context-menu), Click `Pin to taskbar`

now close Everything (by Clicking the cross on the top-right corner)

![IMG](https://www.jea123.tk/img/App-Everything-Install-10.png)

see the [Icon](terms.md#icon) of Everything? it's still there

![IMG](https://www.jea123.tk/img/App-Everything-Install-11.png)

you may regret Pinning Everything, that's Ok, you could reverse this process: [Unpin](terms.md#unpin) it: <a name="unpin" />

Right-Click on the [Icon](terms.md#icon) of Everything,  
then in the [Context Menu](terms.md#context-menu), Click `Unpin from taskbar`

![IMG](https://www.jea123.tk/img/App-Everything-Install-12.png)

now can you see the [Icon](terms.md#icon) of Everything? no, it's gone

![IMG](https://www.jea123.tk/img/App-Everything-Install-13.png) 

[back to toc](#toc)

## Everything - Chapter 4: [Configure](terms.md#configure)

needn't

[back to toc](#toc)

## Everything - Chapter 5: use

### Everything - launch <a name="launch" />

any means of the following is OK:

+ Click the [Icon](terms.md#icon) of Everything on [Taskbar](terms.md#taskbar) if you have [Pin](terms.md#pin)ned it
+ Click the [Icon](terms.md#icon) of Everything on [Desktop](terms.md#desktop) if you have ***NOT*** [Pin](terms.md#pin)ned it

[back to toc](#toc)

### Everything - ***TIPS***

Everything is [Case-Sensative](terms.md#case-sensative) becasue Windows is.

### Everything - troubelshoots and howtos

#### Everything - troubleshoot: seems something is missing in Search results 

##### symptom

as described above
  
##### solution

there're multiple reasons and corresponding solutions:

---

(case I.) what you've Searched is on [Removable Storage](terms.md#r-s) that is ***NOT*** Searched by Everything.

so the solution is tell Everything to Search that too:

(1.) open `Everything Options` (`Tools` -> `Options...`)

![IMG](https://www.jea123.tk/img/App-Everything-Configure-1.png) 

![IMG](https://www.jea123.tk/img/App-Everything-Configure-2.png)

(2.) Click `NTFS` on the left panel. you can see what is Checked for `Local Disk (C:)`, which is Searched by Everything. so if you have [Removable Storage](terms.md#r-s), Check for it - you can refer to what is Checked for `Local Disk (C:)`. then Click `OK`

![IMG](https://www.jea123.tk/img/App-Everything-use-1.png) 

---

(case II.) something is wrong with Everything's Database that contains the necessary data for Searching

so the solution is tell Everything to fix that Database:

(1.) open `Everything Options` (`Tools` -> `Options...`)

![IMG](https://www.jea123.tk/img/App-Everything-Configure-1.png)

![IMG](https://www.jea123.tk/img/App-Everything-Configure-2.png) 

(2.) Click `Indexes` on the left panel. then Click `Force Rebuilt`. then wait for some time. then Click `OK`

![IMG](https://www.jea123.tk/img/App-Everything-use-2.png)

[back to toc](#toc)
