# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Notepad++
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Notepad++ - preface

**Notepad** is a [Text Editor](terms.md#text-editor).

**pros**: [FOSS](terms.md#foss)(use the [Hotkey](terms.md#hotkey) `CTRL+F` to find out its license on https://notepad-plus-plus.org/ (refer to [Find license of Rufus](App-Rufus.md#license))), powerful, stable, easy of use, lightweigh(4.4MB as of 2022, [Version](terms.md#version) 8.4.7)  
**cons**: only under Windows

**official Website**: https://notepad-plus-plus.org

BTW: actually, Windows has an Integrated [Text Editor](terms.md#text-editor): [Notepad](App-Notepad.md), which is good enough as a simple [Text Editor](terms.md#text-editor).

[back to toc](#toc)

## Notepad++ - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download) & [Verify](#verify) & [Run](terms.md#run) Notepad++
+ you have a **network** connection

## Notepad++ - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

1. launch a [Browser](terms.md#browser)
2. go to https://notepad-plus-plus.org/downloads/
3. Click the 1st item(i.e. the current [Version](terms.md#version)) of the list of [Version](terms.md#version)s. here for our example, it's `v8.4.7`('v' stands for 'version')

![IMG](https://www.jea123.tk/img/App-Notepad++-DL-1.png)

now we're at https://notepad-plus-plus.org/downloads/v8.4.7/

then:

(more likely)if your [PC](terms.md#pc) is 64-bit, Click the huge `Download`

![IMG](https://www.jea123.tk/img/App-Notepad++-DL-2.png)

alternate of this step: (less likely)if your [PC](terms.md#pc) is 32-bit, Scroll down to the section of `Download 32-bit x86`, then Click `Installer`

![IMG](https://www.jea123.tk/img/App-Notepad++-DL-2ALT.png)

but how do I know if my [PC](terms.md#pc) is 64-bit or 32-bit?  
Click [here](OS-Win10.md#6432) if you're using Windows (tbd Linux)

once done, the *`.exe`* [File](terms.md#file) (*`npp.8.4.7.Installer.x64.exe`* or *`npp.8.4.7.Installer.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`npp.8.4.7.Installer.x64`* or *`npp.8.4.7.Installer`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `MailInBallots`, then the [Path](terms.md#path) is:  
*`C:\Users\MailInBallots\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---
    
[back to toc](#toc)

## Notepad++ - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

there're two means for Notepad++:

### mean 1: by Digital Signatures

#### mean 1.1: by Digital Signatures, using Windows

refer to [Verify Rufus](App-Rufus.md#verify), only this time it's `Notepad++` rather than `Akeo Consulting`

#### mean 1.2: by Digital Signatures, using GNU/Linux (tbd)

1. launch a [Browser](terms.md#browser)
2. go to https://notepad-plus-plus.org/downloads/v8.4.7/
3. Scroll down to the section of `Integrity & Authenticity validation:`
4. Right-Click `GPG Notepad++ Public key`, then on the [Context Menu](terms.md#context-menu), Click `Save Link As...`
5. on the pop-up Dialog, Click `Save`
6. *`nppGpgPub.asc`* is [Download](terms.md#download)ed
7. launch a [CLI](terms.md#cli), then issue the following three [Command](terms.md#command)s
8. `gpg --import --import-options show-only nppGpgPub.asc' (you'll see `14BCE4362749B2B51F8C71226C429F1D8D84F46E')
9. `gpg --import nppGpgPub.asc` (you'll see `public key "Notepad++ <don.h@free.fr>" imported`)
10. `gpg --verify npp.8.4.7.Installer.x64.exe.sig npp.8.4.7.Installer.x64.exe` (you'll see `Good signature from "Notepad++ <don.h@free.fr>"`)
 
![IMG](https://www.jea123.tk/img/App-Notepad++-DL-3.png) 
 
![IMG](https://www.jea123.tk/img/App-Notepad++-Verify-1.png)
 
### mean 2: by [Hash/Checksum](terms.md#hash)

you can use Windows or GNU/Linux to Verify. here are the details:

1. launch a [Browser](terms.md#browser)
2. go to https://notepad-plus-plus.org/downloads/v8.4.7/
3. Scroll down to the section of `Integrity & Authenticity validation:`
4. Right-Click `SHA-256 digests of binary packages`, then on the [Context Menu](terms.md#context-menu), Click `Save Link As...`
5. on the pop-up Dialog, Click `Save`
6. *`npp.8.4.7.checksums.sha256`*, the official [Hash/Checksum](terms.md#hash) of Notepad++, is [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Notepad++-DL-4.png) 
 
you can Verify whether *`npp.8.4.7.checksums.sha256`* is authentic by [Download](terms.md#download)ing its Digital Signature [File](terms.md#file) *`npp.8.4.7.checksums.sha256.sig`*:

1. Right-Click `GPG Signature`, then on the [Context Menu](terms.md#context-menu), Click `Save Link As...`
2. on the pop-up Dialog, Click `Save`
3. launch a [CLI](terms.md#cli), then issue the following [Command](terms.md#command)s:
4. (this [Command](terms.md#command) can be skipped if it's already issued) `gpg --import --import-options show-only nppGpgPub.asc' (you'll see `14BCE4362749B2B51F8C71226C429F1D8D84F46E')
5. (this [Command](terms.md#command) can be skipped if it's already issued) `gpg --import nppGpgPub.asc` (you'll see `public key "Notepad++ <don.h@free.fr>" imported`)
6. `gpg --verify npp.8.4.7.checksums.sha256.sig npp.8.4.7.checksums.sha256` (you'll see `Good signature from "Notepad++ <don.h@free.fr>"`)

![IMG](https://www.jea123.tk/img/App-Notepad++-DL-5.png) 
 
![IMG](https://www.jea123.tk/img/App-Notepad++-Verify-2.png)

now that *`npp.8.4.7.checksums.sha256`*, the official [Hash/Checksum](terms.md#hash) of Notepad++, is [Download](terms.md#download)ed, we can Verify it easily. refer to [Verify Everything by Hash using Windows](App-Everything.md#verify-hash-win) or [Verify Everything by Hash using GNU/Linux](App-Everything.md#verify-hash-lin), only this time it's *`npp.8.4.7.checksums.sha256`* rather than *`Everything-1.4.1.1022.sha256`* 

![IMG](https://www.jea123.tk/img/App-Notepad++-Verify-3.png)

[back to toc](#toc)

## Notepad++ - Chapter 3: [Install](terms.md#install) 

(1.) launch the [Install](terms.md#install)er of Notepad++. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`npp.8.4.7.Installer.x64.exe`* or *`npp.8.4.7.Installer.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`npp.8.4.7.Installer.x64.exe`* or *`npp.8.4.7.Installer.exe`*)[Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-1.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes`

![IMG](https://www.jea123.tk/img/App-Notepad++-UAC.png)

---

(2.) **language**: Select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `OK`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-2.png)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc). 

(3.) Click `Next`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-3.png)

(4.) **license**: just Click `I Agree` for otherwise you can't proceed.

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-4.png)

(5.) **[Install Path](terms.md#install-path)**: needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-5.png)

(6.) **[Install](terms.md#install) components**

needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-6.png)

(7.) more **[Install](terms.md#install) components**

needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-7.png)

(8.) wait for a little time until you see an image like below. Click `Finish`

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-8.png)

(9.) it's done & Notepad++ has been lauched

![IMG](https://www.jea123.tk/img/App-Notepad++-Install-9.png)

(10.)[Pin](terms.md#pin) Notepad++: refer to [Pin Everything](App-Everything.md#pin) to learn how 

[back to toc](#toc)

## Notepad++ - Chapter 4: [Configure](terms.md#configure)

### ban update

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

1. Click `Settings` -> `Preferences...`
2. Click `MISC.`
3. Unchek `Enable Notepad++ auto-updater`
4. Click `Close`

![IMG](https://www.jea123.tk/img/App-Notepad++-Configure-1.png)

![IMG](https://www.jea123.tk/img/App-Notepad++-Configure-2.png)

![IMG](https://www.jea123.tk/img/App-Notepad++-Configure-3.png)

![IMG](https://www.jea123.tk/img/App-Notepad++-Configure-4.png)

***ADVANCED ENDs***

[back to toc](#toc)

### ***BACKUP***

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

1. Click `Settings` -> `Preferences...`
2. Click `Backup`
3. Select `Simple backup`
4. Check `Custom Backup Directory` & provide it (by Clicking `...`)

***ADVANCED ENDs***

[back to toc](#toc)

###

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)
***ADVANCED ENDs***
[back to toc](#toc)

## Notepad++ - Chapter 5: use

### Notepad++ - launch <a name="launch" />

any means of the following is OK:

+ Click the [Icon](terms.md#icon) of Notepad++ on [Taskbar](terms.md#taskbar) if you have [Pin](terms.md#pin)ned it

[back to toc](#toc)

