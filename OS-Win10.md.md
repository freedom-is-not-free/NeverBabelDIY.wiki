# DIY the Software System of your PC - Windows 10 
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 29th Oct 2022  

<a name="toc" />

[toc]

## Windows 10 - preface

as has been mentioned, although Windows is NOT a FOSS(Free and Open-Source Software) OS, it's an OS good to begin from. and some beginners might even later get used to a FOSS OS(like GNU/Linux).

as of 2022, a new laptop is probably pre-Installed with Windows 10, so you may think you needn't Install it yourself. but what if your Windows 10 is in a mess? here are two means for such a situation:

### means 1: reset the OS

some manufacturers may provide a quick way to reset the OS of your laptop(***WARNING***: ALL ***DATA*** ON THE [DISK](terms.md#disk) WHERE YOUR OS RESIDES WILL BE GONE BY DOING SO; ***[BACKUP](BACKUP.md)*** WHAT YOU NEED BEFORE THE RESET), and of coz., you can contact the customer service of your manufacturer to get guide if you need/want to.

### means 2: reInstall the OS

however, it's possible that your laptop manufacturer has added some Softwares other than Windows 10. although many of them are harmless(yet perhaps slow down your [PC](terms.md#pc)), some are ***NOT*** friendly or even harmful and is hence called **Malware**. 

<u>**for example**</u>, you can Search Online (means Search on Internet) "malware laptop build-in". and if you can see no related result pages at all, change a Search Engine because it's likely that that Search Engine is compromised - at least at this moment on this issue.

so I personally recommend Installing Windows 10 yourself.

---

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

Windows XP - Configuration:

+ create a password

Windows XP - Driver:

+ AHCI
+ Chipset + video + audio + LAN: bundled

***ADVANCED ENDs***

---

[back to toc](#toc)

## Windows 10 - Chapter 0: prerequisite

1. you have a **[PC](terms.md#pc)** for the OS to be Installed
2. you have a **network** connection because you need to Update your OS if your Installer is not the latest (this implies that being Offline until Update is practical)
3. you have a **[DISK](terms.md#disk)**(better be an SSD so that your OS won't be too slow, as of 2022) of at least about **128G** ready for use inside the [PC](terms.md#pc)
4. you have ***NO*** ***DATA*** you need on this [DISK](terms.md#disk), or you have ***[BACKUP](BACKUP.md)***ed them
5. you have a **USB Flash Drive** of at least **8G** outside the [PC](terms.md#pc)
6. you have ***NO*** ***DATA*** you need on this USB Flash Drive, or you have ***[BACKUP](BACKUP.md)***ed them
7. you have a **[PC](terms.md#pc)** [Running](terms.md#run) an OS(like Windows)(it could be the same [PC](terms.md#pc) mentioned in the above prerequisites, or another one), so that it can be used to [Download](terms.md#download), Verify & Burn the Installer of our OS

[back to toc](#toc)

## Windows 10 - Chapter 1: Download an Installer 

Download simply means to Copy [File](terms.md#file)(s) from another computer to the one you're using via network. and here are some means to retrieve a Windows Installer;

+ [official Link][1] 
+ Search Online (means Search on Internet) 
+ contact Microsoft

any way, you need to purchase an Activation Code from Microsoft.

<a name="act-code" />

q: what is **Activation Code**?  
a: Windows is proprietary, so one has to buy it to use it. unlike Hardware, Software is virtual, and could be copied at nearly zero cost, so it is sold in a different way. Microsoft allow people to Download Windows freely([official Link][1]), but you must buy an Activation Code to legally use it. as for when to use the bought Activation Code, it's in the course of [Installation](#the-i)

nevertheless, in the case you already have bought a laptop with Windows 10 pre-Installed(which was already paid by, you know, you the consumer) but you want to Install Windows 10 yourself due to the reason mentioned earlier, can you get the Activation Code - whether from Microsoft or your laptop manufacturer - for free?

[back to toc](#toc)

## Windows 10 - Chapter 2: (for ***SECURITY***; optional) Verify the Installer

you can use Windows or GNU/Linux to Verify. here are the details:

### Windows 10 - Verify using Windows + 7-Zip

(1.) if you don't have 7-Zip yet, refer to [here](App-7-Zip.md)

(2.) launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) <a name="hotkey-we" />

(3.) navigate to the [File](terms.md#file) of the OS Installer, then:

1. Right-Click on it
2. then on the [Context Menu](terms.md#context-menu), Move mouse to `7-Zip`
3. then on the secondary [Context Menu](terms.md#context-menu), Move mouse to `CRC SHA`
4. then Click `SHA-256`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-1.png)

(4.) up pops such a Dialog, just wait seconds to minutes

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-2.png)

(5.) in the pop-up Dialog titled `Checksum information`, Double-Click the line of `SHA256`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-3.png)

(6.) in the pop-up Dialog titled `SHA256`, select the only line by Double-Clicking it

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-4.png)

then:

1. Right-Click it
2. then on the [Context Menu](terms.md#context-menu), Click `Copy`
3. Click `Close`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-4b.png)

(7.) Click `OK` of the previous Dialog titled `Checksum information`

(8.) Search Online (means Search on Internet):

1. launch a Browser
2. go to a Search Engine
3. in the Search Box of the Search Engine, press `CTRL + V`([Paste](terms.md#cp)) to Search & Verify

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-5.png)

### Windows 10 - Verify using GNU/Linux

(tbd)

(1.) launch [Terminal](App-Terminal.md) (tbd)

(2.) navigate to the [File](terms.md#file) of the OS Installer

(3.) type `sha256sum FILENAME`

(4.) Copy the Checksum <a name="term-copy" />

1. select it
2. Right-Click on it
3. on the [Context Menu](terms.md#context-menu), Click `Copy`

(5.) Search

[back to toc](#toc)

## Windows 10 - Chapter 3: Burn the Installer into a USB Flash Drive

**Burn** here means to 'Copy' the Installer to the USB Flash Drive. since OS is a special Software, its Installer has to be 'Copied' by a special app, like **Rufus**. details of how: click [here](App-Rufus.md)

once this process is done, the USB Flash Drive will later be recognized as a Bootable(tbd) device by your [PC](terms.md#pc) during the Installation of the OS

[back to toc](#toc)

## Windows 10 - Chapter 4: Install the OS from the USB Flash Drive just made

I divide the Installation process into 3 parts: 

+ [pre-Installation](#pre-i)
+ [the-Installation](#the-i)
+ [post-Installation](#post-i)

let's dive in!

### Windows 10 - Chapter 4.1: pre-Installation <a name="pre-i" />

(tbd) SEE BIOS

[back to toc](#toc)

### Windows 10 - Chapter 4.2: the Installation <a name="the-i" />

welcome! Windows 10 Installer is working now, finally.

***CAUTION***: in the course of the Installation, if you see such an image below, just follow the instructions on the image. after dealing with **[Activation Code(aka. product key)](#act-code)**, Click `Next`:

![IMG](https://www.jea123.tk/img/OS-Win10-Install-00.png?)

then, just follow me step by step:

---

(1.) **language** etc: select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-01.png?)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc)

(2.) **confirmation** for formal Installation. Click `Install now`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02.png?)

if you see this, just wait. 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02POST.png?)

(3.) a list of possible **[Editions](#terms.md#edition)** in the Installer. select one [you've bought](#act-code)(you know, different Editions are of different price). then Click `Next` <a name="edition"/>

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03.png?)

(this screenshot below, from another Installer of Windows 10, also demostrated this same step.)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03ALT.png?)

(4.) **license**: just Check `I accept the license terms` (by Clicking the small square just left to it) for otherwise you can't proceed. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-04.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-04MOD.png?)

(5.) we want a fresh Installation, ***NOT*** upgrading an exising Windows, so Click `Custom: Install Windows only (advanced)`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-05.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-05MOD.png?)

***Note***: the [DISK](terms.md#disk) we've prepared hasn't been used yet. it will be used in the next step

(6.) the only item highlighted in blue is the **[DISK](terms.md#disk)** where our Windows 10 is to be Installed. (***LAST WARNING***: ALL ***DATA*** ON THIS [DISK](terms.md#disk) WILL BE GONE BY DOING SO; ***[BACKUP](Backup.md)*** WHAT YOU NEED BEFORE THE RESET). ready? then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-06.png?)

***Note***: the [DISK](terms.md#disk) we've prepared is being used from the moment you Click `Next`

(7.) just wait. since this is the main process of the Installation, it may take some time(from minutes to hours, depending on how fast your [PC](terms.md#pc), esp. the [DISK](terms.md#disk), is), you may take a cup of coffee :)

PS: I call it the main process because this is when Windows is Installed and is the most time costing. 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-07.png?)

(8.) if you see this, just wait.

![IMG](https://www.jea123.tk/img/OS-Win10-Install-08PRE.png?)

**region**: select what you need, or simply leave it alone(<u>**e.g.**</u> your region is not in the list). then Click `Yes`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-08.png?)

(9.) unless you need a special `keyboard layout`, otherwise just Click `Yes`

PS: you needn't know what 'keyboard layout" means

![IMG](https://www.jea123.tk/img/OS-Win10-Install-09.png?)

(10.) you don't need a `second keyboard layout`, so just Click `Skip`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-10.png?)

(11.) if you see this, it means your **network** is connected. so just Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-11.png?)

but if you see this, it means your **network** is ***NOT*** connected. and you can only Click `I don't have internet`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-11ALT.png?)

then you can try Clicking one of the two Buttons (I personally prefer the 1st one)

1. Click `Continue with limited setup`
2. Click `Connect now` to retry

![IMG](https://www.jea123.tk/img/OS-Win10-Install-11ALT2.png?)

(12.) if you see this, just wait

![IMG](https://www.jea123.tk/img/OS-Win10-Install-12PRE1.png?)

if you see this, just wait

![IMG](https://www.jea123.tk/img/OS-Win10-Install-12PRE2.png?)

if you see this, click `Domain join instead` to create a **[Local/Offline Account](terms.md#offline-account)** because we do ***NOT*** need an [Online Account](terms.md#online-account)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-12.png?)

(13.) think of a name as **Username** of your [Local/Offline Account](terms.md#offline-account), then type it in the `Name` field. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-13.png?)

(14.) think of a **password** for this Username (***CAUTION***: passwords are [Case-Sensative](terms.md#case-sensative)), then type it in the `Password` field. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-14.png?)

(15.) retype this password in the `Confirm password` field. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-15.png?)

(16.) select a **security question** from the Dropdown List. details of how:

1. Click `\/` on the rightmost of the bar highlighted in blue with text `Security question (1 of 3)`. now you should see a Dropdown List of questions
2. select a question: 
    1. Move your mouse so that the mouse Cursor points at the question you select
    2. Click on it

![IMG](https://www.jea123.tk/img/OS-Win10-Install-16.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-16MOD.png?)

if you've done nothing wrong, now the bar should display the question you've selected.  
now type your answer to the question in the `Your answer` field (and remember the answer in case you forget your password). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-16MOD2.png?)

(17.) repeat last step for the 2nd **security question**. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-17.png?)

(18.) repeat last step for the 3rd **security question**. then Click `Next` 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-18.png?)

(19.) if you see this, Click `No` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-19.png?)

(20.) if you see this, Click `Decline` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-20.png?)

(21.) if you see this, turn ***OFF*** ***ALL*** of them for your ***PRIVACY***. ***CAUTION***: you may need to Scroll to do that, so do ***NOT*** Click `Accept` in haste. then, once you are sure, Click `Accept`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-21.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-21MOD.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-21MOD2.png?)

(22.) if you see this, Click `Not now` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-22.png?)

if you see this, just wait

![IMG](https://www.jea123.tk/img/OS-Win10-Install-22POST.png?)

---

welcome! now Windows 10 is **Installed** and ready for use, although we can [**update**](#update) & [**Configure**](#configure) it first 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-23.png?)

[back to toc](#toc)

### Windows 10 - Chapter 4.3: post-Installation <a name="post-i" />

---

<a name="update" />

**update**

the 1st thing we need to do after the Installation is to Update the OS because our OS Installer may not be the latest:

***CAUTION BEGIN***  

a network connection is required to Update Windows.  
and for a laptop, the network is usually connected through the Wireless Adapter of the laptop.  

but the Wirelss Adapter may not work properly if the laptop is newer than your OS Installer.  

the solution is to Update the the Driver of the Wirelss Adapter.  

but, have you found something? - yes, this is a dead loop: the Wireless Adapter must work properly first for us to adopt this solution.  

luckily, the Wired Adapter of the laptop works well, usallly.  
so the true solution is to Update the the Driver of the Wirelss Adapter in a Wired way.  

once your laptop is Updated to latest, your Wirelss Adapter should, normally, work properly now.

***CAUTION END***

(1.) type in `update` in the Search Box, then Click `Check for updates` <a name="update-1" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-1.png)

(2.) if you see `You're not up to date`, Click `Check for updates`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-2.png)

(3.) you will then see something like `Checking for updates...`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-3.png)

(4.) when you see all `Status` are `Pending restart`, Click `Restart now`. (here in this Screenshot below, one `Status` is `Downloading - 84%`, so be patient, wait)

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-4.png)

(5.) once restarted and then you're in Windows again, repeat [step 1](#update-1). then if you see `You're up to date`, it's done; otherwise repeat the steps

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-5.png)

---

[back to toc](#toc)

## Windows 10 - Chapter 5: Configure the OS <a name="cfg" />

here we are to Configure Windows 10, and after that(about 5 minutes) you'll quickly know, from practice, what 'Configure' means.

let's start!

### Windows 10 - Chapter 5.1: Configure the OS: Hardware <a name="cfg-hw" />

first, we'll inspect if the **Hardwares** are working porperly.  
usually, they're **audio**, **video**, and **network(Wired/Wireless)**.  
if any of them does ***NOT*** work properly, the first thing to do is to **[Update](#update)** (its **Driver**)

---

<a name="icon" />

**audio**: Click on the [Icon](#terms.md#icon) of the loudspeakers, then Click the small volume bar. normally, you will hear a sound, which indicates that audio is OK. then Click anywhere blank on Desktop to disappear the [Icon](#terms.md#icon)

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-audio.png) 

---

**video**: if your screen isn't flickering, it's likely that video is OK. 

---

**network**: just try accessing a well-know Website in a Browser

---

[back to toc](#toc)

### Windows 10 - Chapter 5.2: Configure the OS: Taskbar <a name="cfg-tb" />

next, we'll Configure the Taskbar.

<a name="taskbar" />

Taskbar is the bottom bar on the Desktop of Windows 10. it's called 'Taskbar' because in the computer world, a task roughly means an opened app(or exactly, a [Running](terms.md#run) Program(terms.md#program)) and Taskbar is where the [Icon](#terms.md#icon)s of the opened apps stay.

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar.png) 

(1.) [optional] turn off `News`, which is very annoying:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsPRE.png) 

Right-Click anywhere blank on the Taskbar,  
then in the [Context Menu](terms.md#context-menu), Move mouse to `News and interests`  
then in the Secondary Menu, Click `Turn off` <a name="cm" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-news.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsMOD.png)

(2.) [optional] turn off `Cortana`, which is against your ***PRIVACY***(like ***Voice Recognization***):

Right-Click anywhere blank on the Taskbar,  
then in the [Context Menu](terms.md#context-menu), Uncheck `Show Cortana button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Cortana.png)

now it's gone:
 
![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-CortanaMOD.png) 

(3.) [optional] show `Search Icon` instead of `Search Box`, which uses up too much space of the Taskbar:

Right-Click anywhere blank on the Taskbar,  
then in the [Context Menu](terms.md#context-menu), Move mouse to `Search`  
then in the Secondary Menu, Click `Show search icon`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Search.png) 

now the Search Box is gone and only the Search [Icon](#terms.md#icon) is here:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-SearchMOD.png) 

(4.) [optional] hide the [Icon](#terms.md#icon) of `Task View` if you would rather use the [Hotkey](terms.md#hotkey) `WIN+TAB`: <a name="hotkey-at" />

Right-Click anywhere blank on the Taskbar,  
then in the [Context Menu](terms.md#context-menu), Uncheck `Show Task View button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskView.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskViewMOD.png) 

(5.) [optional] [Unpin](terms.md#unpin) `Email` if you don't use Email Clients much:

Right-Click on the [Icon](#terms.md#icon) of Email,  
then in the [Context Menu](terms.md#context-menu), Click `Unpin from Taskbar` <a name="email" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Email.png) 

[back to toc](#toc)

### Windows 10 - Chapter 5.3: Configure the OS: others <a name="cfg-other" />

in the end, we'll Configure other useful Options:

---

<a name="cfg-fs" />

for ***SECURITY*** reason, I strongly recommend you turn on `File name extensions` and `Hidden items`: <a name="extension" />

(1.) launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) <a name="hotkey-we" />

(2.1) Click `View`, then Check `File name extensions` by Clicking on the small square just left to it  
(2.2) Click `View`, then Check `Hidden items` by Clicking on the small square just left to it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-FS1.png) 

(3.) Click `View` to Verify the two are Checked

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-FS1MOD.png) 

---

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

+ DNS for ***PRIVACY***
+ `Rename` PC
+ ***NO*** `Remote Assistance`
+ (for a VM)
    + ***NO*** `System Protection`/`System Restore` 
    + (CLI in Admin Mode): `powercfg /h off`

***ADVANCED ENDs***

---

[back to toc](#toc)

## Windows 10 - Chapter 6: use the OS

now that the OS is Installed and Configured, and [common Harewares are working properly](#cfg-hw), we can proceed:

+ if you have some uncommon Hardwares, Install [Drivers](Driver.md) for them
+ otherwise go Install [apps](Apps.md)
+ or you can try [GNU/Linux](OS-Deb10.md) or [VM](VM.md)
+ or read troubelshooting and how-to below

### Windows 10: troubleshooting & how-to

#### how to **safely remove** a USB Flash? <a name="safely-remove" />

there are multiple means to achieve this

(tbd)

#### how to make USB Flash Write fast again

https://blog.oxplot.com/make-usb-flash-write-fast-again

[back to toc](#toc)



[1]: https://www.microsoft.com/en-us/software-download/windows10
