# DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - 7-Zip
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## 7-Zip - preface

**7-Zip** is an app to [Pack/Unpack](terms.md#pack) [File](terms.md#file)s.    
it could also be used to protect your [File](terms.md#file)(s) with a password.  
also it could be used to split a big [File](terms.md#file) to smaller ones: <u>**e.g.**</u> for easier [Upload](terms.md#upload)ing

**pros**: [FOSS](terms.md#foss)(use the [Hotkey](terms.md#hotkey) `CTRL+F` to find out its license on https://7-zip.org/ (refer to [Find license of Rufus](App-Rufus.md#license))), powerful, stable, easy of use, lightweigh(1.5MB as of 2022, [Version](terms.md#version) 22.01)  
**cons**: (for novices) only under Windows  

**official Website**: https://7-zip.org

BTW: actually, [Windows Explorer](App-WindowsExplorer.md) can [Pack/Unpack](terms.md#pack) *`.zip`* [File](terms.md#file)s too, so you needn't 7-Zip if you only deal with simple *`.zip`* [File](terms.md#file)s 

[back to toc](#toc)

## 7-Zip - Chapter 0: prerequisite

+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning Windows so that it can be used to [Download](#download) & [Run](terms.md#run) 7-Zip
+ you have a **network** connection

[back to toc](#toc)

## 7-Zip - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />  

Download means [this](terms.md#download)

1. launch a [Browser](terms.md#browser)
2. go to https://7-zip.org/
3. (more likely)if your [PC](terms.md#pc) is 64-bit, Click `Download` which is on the same row as `64-bit x64`

alternate of this step: (less likely)if your [PC](terms.md#pc) is 32-bit, Click `Download` which is on the same row as `32-bit x86` 

but how do I know if my [PC](terms.md#pc) is 64-bit or 32-bit?  
Click [here](OS-Win10.md#6432) if you're using Windows (tbd: linux)

![IMG](https://www.jea123.tk/img/App-7-Zip-DL-1.png)

once done, the *`.exe`* [File](terms.md#file) (*`7z2201-x64.exe`* or *`7z2201.exe`*) should be under such a [Path](terms.md#path):  
*`C:\Users\YOUR-USERNAME\Downloads\`*

***NOTE***: if you only see *`7z2201-x64`* or *`7z2201`*, that's probably because its [Extension](terms.md#extension) is hidden, and it could be shown by [Configuring Windows](OS-Win10.md#cfg-fs)

<u>**e.g.**</u> your username is `AntrimCounty`, then the [Path](terms.md#path) is:  
*`C:\Users\AntrimCounty\Downloads\`*

PS: *`\`* is the [Path Separator](terms.md#path-separator) in Windows
   
---

by the way, if you're using GNU/Linux to [Download](terms.md#download), then the *`.exe`* [File](terms.md#file) should be under such a [Path](terms.md#path):  
*`/home/YOUR-USERNAME/Downloads/`*

PS: *`/`* is the [Path Separator](terms.md#path-separator) in GNU/Linux

PS2: you may ask why *`\`* and *`/`* if you're inquisitive? Click [here](terms.md#path-separator)

---
    
[back to toc](#toc)

## 7-Zip - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

https://www.virustotal.com/

[back to toc](#toc)

## 7-Zip - Chapter 3: [Install](terms.md#install) 

(1.) launch the [Install](terms.md#install)er of 7-Zip. details of how:

1. launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`)
2. navigate to the *`.exe`* [File](terms.md#file)(*`7z2201-x64.exe`* or *`7z2201.exe`*) [Download](terms.md#download)ed by Clicking `Downloads` on the left panel of [Windows Explorer](App-WindowsExplorer.md)
3. Double-Click the *`.exe`* [File](terms.md#file) (*`7z2201-x64.exe`* or *`7z2201.exe`*) [Download](terms.md#download)ed

![IMG](https://www.jea123.tk/img/App-7-Zip-Install-1.png)

---

if out pops a Dialog titled `User Account Control`, just Click `Yes` 

![IMG](https://www.jea123.tk/img/App-7-Zip-UAC.png)

---

(2.) **[Install Path](terms.md#install-path)**: needn't change, usually. just Click `Install`

![IMG](https://www.jea123.tk/img/App-7-Zip-Install-2.png)

(3.) Click `Close`

![IMG](https://www.jea123.tk/img/App-7-Zip-Install-3.png)

[back to toc](#toc)

## 7-Zip - Chapter 4: [Configure](terms.md#configure)  

(1.) Click the Windows logo on the bottom-left corner (a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN`) <a name="hotkey-win" />

then on the Windows menu that appears, Click `7-Zip`

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-1.png)

(2.) Click `7-Zip File Manager` 

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-2.png)

(3.) now you should see the [Main Window](terms.md#mw) of 7-Zip <a name="mw" />

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-3.png)

(4.) on the [Main Menu](terms.md#mm) of 7-Zip, Click `Tools`, then on the [Secondary Menu](terms.md#secondary-menu), Click `Options...` <a name="mm" />

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-4.png)

(5.) on the pop-up Dialog, Click the `System` [Tab](terms.md#tab), then Click the left `+` <a name="tab" />

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-5.png)

(6.) see the effect? this means [File Type](terms.md#file-type)s like *`.zip`*, *`.rar`*, *`.7z`*, *`.tar`*, *`.iso`* ... etc. are [Associate](terms.md#associate)d with 7-Zip now.

close the Dialog by Clicking `OK` on it

![IMG](https://www.jea123.tk/img/App-7-Zip-Configure-6.png)

[back to toc](#toc)

## 7-Zip - Chapter 5: use

[back to toc](#toc)

7-Zip is usually used via [Context Menu](terms.md#context-menu)

below: tbd 
 also: notepad: tbd
 also: review WindowsExplorer

also: terms.md

search 'tbd'

those in notes

ilovexjp.pages.dev 

Double click the Extracted Folder to go inside it
Double click the *.exe* File e.g. *SumatraPDF-3.2-64.exe* to launch the App
Pin the App if you like so that next time simply click the Pinned Icon to launch the App. 

Double click the Extracted Folder to go inside it
Double click the *.exe* File e.g. *mpc-hc64.exe* to launch the App
Pin the App if you like so that next time simply click the Pinned Icon to launch the App. 

Note: if a Dialog pops up and asks you `Do you want to periodically check for MPC-HC updates?`, click `No` if you are most concerned about [Privacy & Security][5] and do **not** want AutoUpdate


### prepare <a name="prepare" />

if you're ***NOT*** familar with basic File Operations, please refer to [here](App-WindowsExplorer.md#fm)

1. on Desktop, New two Dirs called *'my-app'*, *'my-app2'*
2. under *`my-app`*, New two Files called *'1'*, *'2'*

### Pack (without a password), then Delete the original Files

1. on Desktop, select both *`my-app`* and *`my-app2`*
2. Right-Click on them
3. on the pop-up [Context Menu](terms.md#context-menu), click `7-Zip` -> `Add to "Desktop.zip"` // or if you prefer the *.7z* Format, choose `Add to "Desktop.7z"`, which is smaller in File Size but **not** as popular as the *.zip* Format
4. select and Delete *`my-app`* and *`my-app2`*. Click `Yes` to confirm if asked by a pop-up Dialog.

now you can see *`Desktop.zip`* on Desktop

### view the inside of *`Desktop.zip`*, which was generated at the previous step

1. Double-Click *`Desktop.zip`*
2. see *`my-app`* and *`my-app2`*?
3. close this *7-Zip* Window

### Unpack *`Desktop.zip`*, which was generated at the previous-previous step; then Delete the Unpacked Dir

1. Right-Click on *`Desktop.zip`*
2. on the pop-up [Context Menu](terms.md#context-menu), click `7-Zip` -> `Extract to "Desktop\"`
3. see *`Desktop`*?
    * Open *Desktop* to have a look. See *my-app* and *my-app2*? close *`Desktop`*
4. select and Delete *`Desktop`*. Click `Yes` to confirm if asked by a pop-up Dialog.

### V. Unpack *`Desktop.zip`*, which was generated at previous-previous-previous step, the 2nd means, and Delete the Unpacked Files

1. Right-Click on *`Desktop.zip`*
2. on the pop-up [Context Menu](terms.md#context-menu), click `7-Zip` -> `Extract Here`
3. See *`my-app`* and *`my-app2`*?
4. select and Delete *`my-app`* and *`my-app2`*. Click `Yes` to confirm if asked by a pop-up Dialog.

get the subtle difference between the two Unpack methods?



### VI. Pack (with a password), and Remove the original Files

Prerequisite: See [I. Prepare](#prepare)

1. On Desktop, select both *my-app* and *my-app2*
2. Right click on them
3. On the pop-out Context Menu, click `7-Zip` -> `Add to archive...`
4. In the pop-up Dialog, below `Encryption`, you'll see `Enter password:` with a long bar below. Type in your password, e.g. `111111`. Then retype the password in the long bar below `Reenter password:`
5. Check `Encrypt file names` if you like. But what does it mean? It means if unchecked, you can still see the File name although the File itself is Encrypted. We'll see it later.
6. If you prefer the *.zip* Format, which is bigger in File Size than the defautl *.7z* Format but is the most popular Pack/Unpack Format, click the triangle right to `Archive format:`, then select `zip` in the dropdown list.
7. Click `OK`
8. Select and Delete *my-app* and *my-app2*. Click `Yes` to confirm if asked by a pop-up Dialog.

Now you shall see *Desktop.7z* on Desktop

### VII. View inside of *Desktop.7z*, which was generated at step VI

Prerequisite: See [VI. Pack](#pack)

1. Double click *Desktop.7z*
2. In the long bar of the out-pop Dialog, type in your password, e.g. that `111111`
    * Note: If `Encrypt file names` is **not** checked when Packing, this step is bypassed.
3. See *my-app* and *my-app2*?
4. Close this *7-Zip* Window

### Unpack *Desktop.7z*, which was generated at step VI, and Remove the Unpacked Dir

Prerequisite: See [VI. Pack](#pack)

1. Right click on *Desktop.7z*
2. On the pop-out Context Menu, click `7-Zip` -> `Extract to "Desktop\"`
3. In the long bar of the out-pop Dialog, type in your password, e.g. that `111111`
4. See *Desktop*?
    * Open *Desktop* to have a look. See *my-app* and *my-app2*? Close *Desktop*
5. Select and Delete *Desktop*. Click `Yes` to confirm if asked by a pop-up Dialog.

### Unpack *Desktop.7z*, which was generated at step VI, the  other way, and Remove the Unpacked Files


Prerequisite: See [VI. Pack](#pack)

1. Right click on *Desktop.7z*
2. On the pop-out Context Menu, click `7-Zip` -> `Extract Here`
3. In the long bar of the out-pop Dialog, type in your password, e.g. that `111111`
4. See *my-app* and *my-app2*?
5. Select and Delete *my-app* and *my-app2*. Click `Yes` to confirm if asked by a pop-up Dialog.

Get the subtle difference between the two Unpack methods?

### [Advanced]Split a big File with *7-Zip*

Just like when you are Packing File(s)(Refer to [VI. Pack](#pack) if you are a total beginner), only that you select a splitting File Size in the dropdown list via clicking the triangle below `Split to volumes, bytes:` or fill that splitting File Size number manually, and you'll see a list of Files ending with suffix like *001*, *002*, etc. 

### 7-Zip - Hash/Checksum   Hash a File with *7-Zip*



We'll use an sample to demostrate:
* how to Pack, view inside, Unpack(two methods), sometimes with a password
* how to speed up the Packing process when there are too many small Files to Pack (at the cost of bigger Packed File
* how to split a big File with *7-Zip*

1. Right click on the File you want to Hash
2. On the pop-out Context Menu, click `7-Zip` -> `CRC SHA` -> `SHA-256`  



