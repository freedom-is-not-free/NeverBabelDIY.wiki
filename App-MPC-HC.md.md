# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - MPC-HC
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## MPC-HC - preface

**MPC-HC** is a [Video Player](terms.md#video-player) that could also be used as an [Audio Player](terms.md#audio-player)  
(however, if you listen to audio [File](terms.md#file)(s) more that just occasionaly, use a specific [Audio Player](terms.md#audio-player) like [Foobar 2000](tbd) is more recommended.)

**pros**: [FOSS](terms.md#foss)(use the [Hotkey](terms.md#hotkey) `CTRL+F` to find out its license on https://github.com/mpc-hc/mpc-hc (refer to [Find license of Rufus](App-Rufus.md#license))), powerful, stable, easy of use, lightweigh as a [Video Player](terms.md#video-player)(17.8MB as of 2022, [Version](terms.md#version) 1.9.24)  
**cons**: only under Windows  

**official Website**: https://mpc-hc.org

BTW: actually, Windows has two pre-Installed [Video Player](terms.md#video-player)s: (1.) Windows Media Player (2.) Movies & TV, both of which unqualified esp. the former

[back to toc](#toc)

## MPC-HC - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download) & [Verify](#verify) & [Run](terms.md#run) MPC-HC
+ you have a **network** connection

[back to toc](#toc)

## MPC-HC - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

(1.) launch a [Browser](terms.md#browser)

(2.) go to https://github.com/clsid2/mpc-hc/releases/

(3.) you can see the latest stable [Version](terms.md#version) like `1.9.24`

![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-1.png)

(4.) Scroll down slowly to the 1st `Assets`: it's for [Version](terms.md#version) of `1.9.24`

(5.) if it's `>`, the symbol of the right arrow, rather that `\/`, the symbol of the down arrow, that is left to `Assets`, then expand `Assets` (by Clicking `>`)

![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-1b.png)

(6.) (more likely)if your [PC](terms.md#pc) is 64-bit, Click ` MPC-HC.1.9.24.x64.exe ` 

alternate of this step: (less likely)if your [PC](terms.md#pc) is 32-bit, Click ` MPC-HC.1.9.24.x86.exe `

but how do I know if my [PC](terms.md#pc) is 64-bit or 32-bit?  
Click [here](OS-Win10.md#6432) if you're using Windows (tbd: linux)

![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-1bMOD.png)

once done, the *`.exe`* [File](terms.md#file) (*`MPC-HC.1.9.24.x64.exe`* or *`MPC-HC.1.9.24.x86.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`MPC-HC.1.9.24.x64`* or *`MPC-HC.1.9.24.x86`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `CountAndPause`, then the [Path](terms.md#path) is:  
*`C:\Users\CountAndPause\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---

***NOTE***: <a name="edition" />

(1.) the above is ***NOT*** the official [Edition](terms.md#edition) but is once recommended by the official after the official stopped developing new [Version](terms.md#version)s: 
![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-3.png)

(2.) the last official [Version](terms.md#version) is 1.7.13: https://github.com/mpc-hc/mpc-hc/releases/tag/1.7.13 ![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-2.png)

![IMG](https://www.jea123.tk/img/App-MPC-HC-DL-2MOD.png)

---
    
[back to toc](#toc)

## MPC-HC - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

(for official [Edition](terms.md#edition)) refer to [Verify Rufus](App-Rufus.md#verify), only this time it's `Fotis Zafiropoulos`(refer to https://mpc-hc.org/2013/02/25/binaries-are-signed/) rather than `Akeo Consulting`

(for non-official [Edition](terms.md#edition)) https://www.virustotal.com/

[back to toc](#toc)

## MPC-HC - Chapter 3: [Install](terms.md#install) 

(1.) launch the [Install](terms.md#install)er of MPC-HC. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`MPC-HC.1.9.24.x64.exe`* or *`MPC-HC.1.9.24.x86.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`MPC-HC.1.9.24.x64.exe`* or *`MPC-HC.1.9.24.x86.exe`*) [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-1.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes` 

![IMG](https://www.jea123.tk/img/App-MPC-HC-UAC.png)

---

(2.) **language**: Select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `OK`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-2.png)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc). 

(3.) **license**: Click `Next`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-3.png)

(4.) **[Install Path](terms.md#install-path)**: needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-4.png)

(5.) **[Install](terms.md#install) Components**

if you needn't `Translations`, Uncheck it (by Clicking the small square right left next to it). Click `Next`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-5.png)

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-5MOD.png)

(6.) **Start Menu Shortcuts**

needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-6.png)

(7.) **[Desktop Shortcut](terms.md#desktop-shortcut)**

needn't change, usually. just Click `Next`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-7.png)

(8.) Click `Install`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-8.png)

(9.) wait for a little time until you see an image like below. Check `Launch MPC-HC` (by Clicking the small square right left next to it). then Click `Finish`

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-9.png)

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-9MOD.png)

(10.) it's done & MPC-HC has been lauched with a Dialog about update. Click `No` if you prefer update manually. 

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-10.png)

![IMG](https://www.jea123.tk/img/App-MPC-HC-Install-11.png)

(11.) [Pin](terms.md#pin) MPC-HC. refer to [Pin Everything](App-Everything.md#pin) to learn how

[back to toc](#toc)

## MPC-HC - Chapter 4: [Configure](terms.md#configure)  

needn't

[back to toc](#toc)

## MPC-HC - Chapter 5: use

### MPC-HC - launch <a name="launch" />

+ Click the [Icon](terms.md#icon) of MPC-HC on [Taskbar](terms.md#taskbar) if you have [Pin](terms.md#pin)ned it
+ Click the [Icon](terms.md#icon) of MPC-HC on [Desktop](terms.md#desktop) if you have ***NOT*** [Pin](terms.md#pin)ned it

[back to toc](#toc)

### tbd: open close etc

[back to toc](#toc)

