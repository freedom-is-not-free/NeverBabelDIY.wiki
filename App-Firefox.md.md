# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Firefox
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Firefox - preface

**Firefox** is a [Browser](terms.md#browser).  
Firefox-ESR('ESR' is the long-term [Edition](terms.md#edition) of Firefox) is the default [Browser](terms.md#browser) under [Debian](OS-Deb10.md)(tbd)

**pros**: [FOSS](terms.md#foss), powerful, stable, easy of use, lightweigh as a [Browser](terms.md#browser)(about 50M as of 2022); rich Add-ons(tbd)  
**cons**: no noticable downsides

**official Website**: https://ftp.mozilla.org/pub/firefox/releases

BTW: actually, Windows has a pre-Installed [Browser](terms.md#browser): Edge. You can use Firefox and Edge for different purposes, <u>**e.g.**</u> for ***Privacy*** or ***non-Privacy*** use.

[back to toc](#toc)

## Firefox - Chapter 0: prerequisite

### if you are using Windows

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download) & [Verify](#verify) & [Run](terms.md#run) Firefox
+ you have a **network** connection

### if you are using Debian

Firefox is already pre-Installed

[back to toc](#toc)

## Firefox - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

### if you are using Windows

(1.) launch Edge the default [Browser](terms.md#browser) (by Clicking its [Pin](terms.md#pin)ned [Icon](terms.md#icon) on [Taskbar](terms.md#taskbar))

![IMG](https://www.jea123.tk/img/App-Firefox-DL-0.png)

(2.) go to https://ftp.mozilla.org/pub/firefox/releases/

![IMG](https://www.jea123.tk/img/App-Firefox-DL-1.png)

(3.) Scroll down to the latest stable [Version](terms.md#version) like `107.0.1`(***rather than*** a beta one like `108.0b9`), then Click it

![IMG](https://www.jea123.tk/img/App-Firefox-DL-1b.png)

(4.) (more likely)if your [PC](terms.md#pc) is 64-bit, Click `win64`

alternate of this step: (less likely)if your [PC](terms.md#pc) is 32-bit, Click `win32`

but how do I know if my [PC](terms.md#pc) is 64-bit or 32-bit?  
Click [here](OS-Win10.md#6432) if you're using Windows (tbd: linux)

![IMG](https://www.jea123.tk/img/App-Firefox-DL-2.png)

(5.) **language**: Click what you need, or simply Click `en-US`(<u>**e.g.**</u> your language is not in the list).

![IMG](https://www.jea123.tk/img/App-Firefox-DL-3.png)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc). 

(6.) Click the *`.exe`* [File](terms.md#file) (*`Firefox_Setup_107.0.1.exe`*) to [Download](terms.md#download) it

![IMG](https://www.jea123.tk/img/App-Firefox-DL-4.png)

once done, the *`.exe`* [File](terms.md#file) (*`Firefox_Setup_107.0.1.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`Firefox_Setup_107.0.1`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `Dominion`, then the [Path](terms.md#path) is:  
*`C:\Users\Dominion\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---

### if you are using Debian

needn't
 
[back to toc](#toc)

## Firefox - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

there're two means for Firefox:

### mean 1: by Digital Signatures

refer to [Verify Rufus](App-Rufus.md#verify), only this time it's `Mozilla Corporation` rather than `Akeo Consulting`

### mean 2: by [Hash/Checksum](terms.md#hash)

you can use Windows or GNU/Linux to Verify. here are the details: (tbd)

## Firefox - Chapter 3: [Install](terms.md#install) 

### if you are using Windows

(1.) launch the [Install](terms.md#install)er of Firefox. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`Firefox_Setup_107.0.1.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`Firefox_Setup_107.0.1.exe`*) [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Firefox-Install-1.png)

(2.) wait for a little time

![IMG](https://www.jea123.tk/img/App-Firefox-Install-2.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes`

![IMG](https://www.jea123.tk/img/App-Firefox-UAC.png)

---

(3.) Click `Next`

![IMG](https://www.jea123.tk/img/App-Firefox-Install-3.png)

(4.) Click `Next`

![IMG](https://www.jea123.tk/img/App-Firefox-Install-4.png)

---

***ALTERNATE of step (4.) BEGINs***

you can Click `Custom` then `Next` so that you can change **[Install Path](terms.md#install-path)** and/or generate **Start Menu Shortcuts** / **[Desktop Shortcut](terms.md#desktop-shortcut)** / **Quick launch Shortcut**

![IMG](https://www.jea123.tk/img/App-Firefox-Install-4ALT.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Install-4ALT-1.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Install-4ALT-2.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Install-4ALT-3.png)

***ALTERNATE of step (4.) ENDs***

---

(5.) Click `Install`

![IMG](https://www.jea123.tk/img/App-Firefox-Install-5.png)

(6.) wait for a little time until you see an image like below. Click `Finish`

![IMG](https://www.jea123.tk/img/App-Firefox-Install-6.png)

(7.) it's done & Firefox has been lauched

### if you are using Debian

needn't, as Firefox is already pre-Installed  
if not, issue this [Command](terms.md#command):  
`sudo apt-get install firefox-esr`
   
[back to toc](#toc)

## Firefox - Chapter 4: [Configure](terms.md#configure)  

(1.) Click the [Tab](terms.md#tab) titled `Firefox Privacy Notice` to read about it if you want. then close it (by Clicking its cross) <a name="tab" />

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-1.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-1b.png)

(2.) now go to `Settings` to [Configure](terms.md#configure) : 

1. Click the [Main Menu](terms.md#main-menu) [Icon](terms.md#icon) (like a hamburger) on top-right 
2. Click `Settings` (you might need to Scroll down first)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-2.png)

### `General`

(1.) if you see `Firefox is not your default browser`, you can make it default by Clicking `Make Default...` if you want 

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-11.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-11MOD.png)

(2.) Check `Open previous windows and tabs` (by Clicking the small square right left next to it).  

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-12.png)

it's useful in a scenario like this:

1. you launch Firefox
2. you open some [Tab](terms.md#tab)s in Firefox
3. you close Firefox due to a restart of your computer
4. later you launch Firefox again and hope the [Tab](terms.md#tab)s are still there

(3.) Scroll down to bottom where the section of `Network Settings` is, then Click `Settings...`

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13.png)

(4.) now we're in `Connection Settings`

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13a.png)

(5.) Scroll down to bottom, then Check `Proxy DNS when using SOCKS v5` (by Clicking the small square right left next to it) and `Enable DNS over HTTPs` (by Clicking the small square right left next to it)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13b.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13c.png)

PS: "Enable DNS over HTTPs" means to Encrypt the query of DNS Resolving so only your DNS Resolver knows the Domain(Website) name 

(7.) Scroll up back to top & Select `No Proxy` (by Clicking the small square right left next to it), then Click `OK`

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13d.png)

![IMG](https://www.jea123.tk/img/App-Firefox-Configure-13e.png)

[back to toc](#toc)

tbd:

Launch

Click `Applications`(at the topleft corner of Desktop) -> `Internet` -> `Firefox ESR`  

Or use this shortcut:  
Click the 4th Icon from left of the row of Icons that are located on the bottom of Desktop

## Firefox- Chapter 5: use


Configuration for *Windows*: 
* the part of Proxy : FoxyProxy
* `about:config`: DoH / ESNI
* *HTTPS Everywhere*
* *uBlock Origin*

[back to toc](#toc)
