# DIY the [Software](terms.md#software) System of your PC - Bitvise SSH Client
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 29th Oct 2022  

<a name="toc" />

[toc]

## Bitvise SSH Client - preface

**Bitvise SSH Client** is an app to communicate with a remote Server.    

**pros**: [free of charge](https://www.bitvise.com/ssh-client-license), powerful, stable, easy of use  
**cons**: ***NOT*** FOSS, only under Windows, ***NOT*** lightweigh(25.5MB as of 2022, [Version](terms.md#version) 9.25)    

**official Website**: https://www.bitvise.com/

[back to toc](#toc)

## Bitvise SSH Client - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Running](terms.md#run) **Windows**
+ you have a **network** connection

[back to toc](#toc)

## Bitvise SSH Client - Chapter 1: Download an Installer 

Download simply means to Copy File(s) from another computer to the one you're using via network:

1. launch a Browser
2. go to https://www.bitvise.com/ssh-client-download
3. Click `Bitvise SSH Client installer`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-DL-1.png)

PS: it's suggested by [Putty](https://www.putty.org/). you can verify that yourself.

once done, the Downloaded [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*
   
<u>**e.g.**</u> your username is 'FirefoxSendWasRuinedByPeopleWithoutHonor', then the [Path](terms.md#path) is:  
*`C:\Users\FirefoxSendWasRuinedByPeopleWithoutHonor\Downloads\`*

---

by the way, if you're using GNU/Linux to Download, then the Downloaded [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

---
    
[back to toc](#toc)

## Bitvise SSH Client - Chapter 2: (for ***SECURITY***; optional) Verify the Installer

[Official Guide](https://www.bitvise.com/verify-installer-signature)

ALSO refer to [Verify Rufus](App-Rufus.md#verify) to see more similar details

[back to toc](#toc)

## Bitvise SSH Client - Chapter 3: Install 

(1.) launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) & navigate to and Double-click the Downloaded [File](terms.md#file) 

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-1.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes`

---

(2.) Check `I agree`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-2.png)

then Click `Install`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-2MOD.png)

(3.) let go of the black box(that's a Window of [Terminal/CLI](terms.md#cli)), just wait:

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-3PRE.png)

until you see the image below, then Click `OK`

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-3.png)

Bitvise SSH Client launches automatically

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Install-4.png)

[back to toc](#toc)

## Bitvise SSH Client - Chapter 4: Configure 

as Bitvise SSH Client has launched automatically, let's just start

(1.) change `Initial Method` from `none` to `password`. details of how:

1. Click `\/` on the rightmost of the bar with text `none` next to `Initial Method`. now you should see a Dropdown List
2. select the item of `password`:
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

(5.) it's done, you can use SSH or SFTP now

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-Configure-5.png)
(the HOST and USERNAME was erased from the Screenshot for ***PRIVACY***)

[back to toc](#toc)

## Bitvise SSH Client - Chapter 5: use

### Bitvise SSH Client - use SFTP

SFTP = Secure File Transfer Protocol

it means to [Download](terms.md#download)/[Upload](terms.md#upload) [File](terms.md#file) from/to a Server safely in a Protocol called SFTP

Click `new SFTP window` on the left panel

a new Window pops up, it's a SFTP Window  

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-1.png)

### Bitvise SSH Client - use SFTP: navigate

you can navigate with the 2 Up Buttons to go to [Parent Dir](terms.md#parent-dir) in Local [File](terms.md#file)s / Remote [File](terms.md#file)s:  
(Local Files means [File](terms.md#file)s on your [PC](terms.md#pc))
(Remote Files means [File](terms.md#file)s ***NOT*** on your [PC](terms.md#pc))

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-2.png)

or you can navigate Local [File](terms.md#file)s by Clicking `Local` then `Browse`:

![IMG](https://www.jea123.tk/img/App-Bitvise-SSH-Client-use-SFTP-3.png)

### Bitvise SSH Client - use SFTP: Download

just Drag&Drop

[back to toc](#toc)
