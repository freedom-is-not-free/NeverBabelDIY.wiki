# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Bitvise SSH Client
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Bitvise SSH Client - preface

**Bitvise SSH Client** is an app to communicate with a Remote Server.    

**pros**: [free of charge](https://www.bitvise.com/ssh-client-license), powerful, stable, easy of use  
**cons**: ***NOT*** [FOSS](terms.md#foss), only under Windows, ***NOT*** lightweigh(25.5MB as of 2022, [Version](terms.md#version) 9.25)    

**official Website**: https://www.bitvise.com

[back to toc](#toc)

## Bitvise SSH Client - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download), [Verify](#verify) & [Run](terms.md#run) Bitvise SSH Client
+ you have a **network** connection

[back to toc](#toc)

## Bitvise SSH Client - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

1. launch a [Browser](terms.md#browser)
2. go to https://www.bitvise.com/ssh-client-download
3. Click `Bitvise SSH Client installer`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-DL-1.png)

PS: it's suggested by [Putty](https://www.putty.org/). you can verify that yourself.

once done, the *`.exe`* [File](terms.md#file) (*`BvSshClient-Inst.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`BvSshClient-Inst`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `FirefoxSendWasRuinedByPeopleWithoutHonor`, then the [Path](terms.md#path) is:  
*`C:\Users\FirefoxSendWasRuinedByPeopleWithoutHonor\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---   
      
[back to toc](#toc)

## Bitvise SSH Client - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

[Official Guide](https://www.bitvise.com/verify-installer-signature)

ALSO refer to [Verify Rufus](App-Rufus.md#verify) to see more similar details

[back to toc](#toc)

## Bitvise SSH Client - Chapter 3: [Install](terms.md#install)  

(1.) launch the [Install](terms.md#install)er of Bitvise SSH Client. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`BvSshClient-Inst.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`BvSshClient-Inst.exe`*) [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-1.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes` (refer to [here](App-Rufus.md#uac))

---

(2.) **license**: just Check `I agree`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-2.png)

then Click `Install`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-2MOD.png)

(3.) let go of the black box(that's a Window of [Terminal/CLI](terms.md#cli)), just wait:

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-3PRE.png)

when you see the image below, Click `OK`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-3.png)

Bitvise SSH Client launches automatically

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-4.png)

[back to toc](#toc)

## Bitvise SSH Client - Chapter 4: [Configure](terms.md#configure)   

as Bitvise SSH Client has launched automatically, let's just start

(1.) change `Initial Method` from `none` to `password`. details of how:

1. Click `\/` on the rightmost of the bar with text `none` next to `Initial Method`. now you should see a Dropdown List
2. Select the item of `password`:
    1. Move your mouse so that the mouse Cursor points at `password`
    2. Click on it

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-1.png)

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-1MOD.png)

(2.) then, for convenience, Check `Store encrypted password in profile`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-2.png)

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-2MOD.png)

(3.)now type in HOST(something like `12.34.56.78`), PORT(`22`, usually), USERNAME, PASSWORD  
then Click `Log in`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-3.png)

(4.) if everything is OK, there will up pop a Dialog. just Click `Accept and Save`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-4.png)

(5.) it's done, you're in the [Main Window](terms.md#mw) of Bitvise SSH Client and you can use SSH or [SFTP](#sftp) now 

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-5.png)
(the HOST and USERNAME were erased from the [Screenshot](terms.md#screenshot) for ***PRIVACY***)

[back to toc](#toc)

## Bitvise SSH Client - Chapter 5: use

### Bitvise SSH Client - use [SFTP](terms.md#sftp) <a name="sftp" />

SFTP means [this](terms.md#sftp)

Click `new SFTP window` on the left panel of the [Main Window](terms.md#mw) of Bitvise SSH Client

up pops a new Window called SFTP Window  

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-1.png)

[back to toc](#toc)

#### Bitvise SSH Client - use SFTP: navigate

you can navigate with the 2 `Up` Buttons to go to [Parent Dir](terms.md#parent-dir) in [Local File](terms.md#local-file)s / [Remote File](terms.md#remote-file)s:  

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-2.png)

or you can navigate [Local File](terms.md#local-file)s by Clicking `Local` then `Browse`:

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-3.png)

[back to toc](#toc)

#### Bitvise SSH Client - use SFTP: Download

just Drag&Drop

[back to toc](#toc)
