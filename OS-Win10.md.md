# DIY the Software System of your PC - Windows 10 
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 29th Oct 2022  

<a name="toc" />

[toc]

## Windows 10 - preface

as has been mentioned, although Windows is NOT a FOSS(Free and Open-Source Software) OS, it's an OS good to begin from. and some beginners might even later get used to a FOSS OS(like GNU/Linux).

as of 2022, a new Laptop is probably pre-Installed with Windows 10, so you may think you needn't Install it yourself. but what if your Windows 10 is in a mess? here are two means:

### means 1: reset the OS

some manufacturers may provide a quick way to reset the OS of your Laptop(***WARNING***: ALL ***DATA*** ON THE DISK WHERE YOUR OS RESIDES WILL BE GONE BY DOING SO; ***BACKUP*** WHAT YOU NEED BEFORE THE RESET), and of coz., you can contact the customer service of your manufacturer to get guide if you need/want to.

### means 2: reInstall the OS

however, it's possible that your Laptop manufacturer has added some Software(s) other than Windows 10. although many of them are harmless(yet perhaps slow down your PC), some are ***NOT*** friendly or even harmful and is hence called **Malware**. 

<u>**for example**</u>, you can Search Online "malware laptop build-in". and if you can see no related result pages at all, change a Search Engine because it's likely that that Search Engine is compromised - at least at this moment on this issue.

so I personally recommend Installing Windows 10 yourself.

[back to toc](#toc)

## Windows 10 - Chapter 0: prerequisite

1. you have a **PC** for Windows 10 to be Installed
2. you have a **network** connection because it's required in the course of the Installation
3. you have a **Disk**(better to be an SSD, as of 2022) of at least about **128GB** ready for use inside the PC
4. you have ***NO*** ***DATA** you need on this Disk, or you have ***BACKUPed*** them
5. you have a **Flash Drive** of at least **8GB** outside the PC
6. you have ***NO*** ***DATA** you need on this Flash Drive, or you have ***BACKUPed*** them
7. you have a **PC** Running an OS(like Windows)(it could be the PC mentioned in the above prerequisites, or another one), so that it can be used to Download, Verify & Burn the Installer of our OS (Windows 10)

[back to toc](#toc)

## Windows 10 - Chapter 1: Download an Installer 

Download means, (in a network) for one computer to Copy a computer File from another computer

+ [official link][1] 
+ or you can Search Online 
+ or you can simply contact Microsoft to retrieve a copy of Windows 10. 

any way, you need to purchase an Activation Code from Microsoft.

<a name="act-code" />

q: what is **Activation Code**?
a: Windows is proprietary, so one has to buy it to use it. unlike Hardware, Software is virtual, and could be copied at nearly zero cost, so it is sold in a different way. Microsoft allow people to Download Windows freely([official link][1]), but you must buy an Activation Code to legally use it. you'll see when to use the bought Activation Code in the course of [Installation](#the-i)

nevertheless, in the case you already have bought a Laptop with Windows 10 pre-Installed(which was already paid by, you know, you the consumer) but you want to Install Windows 10 yourself, can you get the Activation Code - whether from Microsoft or your Laptop manufacturer - for free?

[back to toc](#toc)

## Windows 10 - Chapter 2: (for SECURITY; optional) Verify the Installer

tbd

[back to toc](#toc)

## Windows 10 - Chapter 3: Burn the Installer into a USB Flash Drive

**Burn** here means to 'Copy' the Installer to the Flash Drive. Since OS is a special Software, it has to be 'Copied' by a special app, like [Rufus](App-Rufus.md)

once this process is done, the Flash Drive will later be recognized as a Bootable device by your PC during the Installation of the OS

[back to toc](#toc)

## Windows 10 - Chapter 4: Install the OS from the USB Flash Drive just made

I divide the Installation process into 3 parts: 

+ [pre-Installation](#pre-i)
+ [the-Installation](#the-i)
+ [post-Installation](#post-i)

let's dive in!

### Windows 10 - Chapter 4.1: pre-Installation <a name="pre-i" />

tbd SEE BIOS

[back to toc](#toc)

### Windows 10 - Chapter 4.2: the Installation <a name="the-i" />

welcome! Windows 10 Installer is working now, finally.

***CAUTION***: in the course of the Installation, if you see such an image below, just follow its instructions. after dealing with **[Activation Code(aka. product key)](#act-code)**, Click `Next`:

![IMG](https://www.jea123.tk/img/OS-Win10-Install-00.png?)

then, just follow me step by step:

---

(1.) **language** etc: select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-01.png?)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're doing. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc)

(2.) **confirmation** for formal Installation. Click `Install now`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02.png?)

if you see this, just wait. 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02POST.png?)

(3.) a list of possible **Editions** in the Installer. select one [you've bought](#act-code)(different Editions are of different price). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03.png?)

this screenshot below, from another Installer of Windows 10, also demostrated this same step

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03ALT.png?)

(4.) **license**: just Check `I accept the license terms` (by Clicking the small square just left to it) for otherwise you can't proceed. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-04.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-04MOD.png?)

(5.) we want a fresh Installation, ***NOT*** upgrading an exising Windows, so Click `Custom: Install Windows only (advanced)`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-05.png?)
![IMG](https://www.jea123.tk/img/OS-Win10-Install-05MOD.png?)

Note: the Disk we've prepared hasn't been used yet

(6.) the only item highlighted in blue is the **Disk** where our Windows 10 is to be Installed. (***LAST WARNING***: ALL ***DATA*** ON THIS DISK WILL BE GONE BY DOING SO; ***BACKUP*** WHAT YOU NEED BEFORE THE RESET). ready? then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-06.png?)

Note: the Disk we've prepared is being used from now on

(7.) just wait. since this is the main process of the Installation, it may take some time(from minutes to hours, depending on how fast your PC, esp. the Disk, is), you may take a cup of coffee :)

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

if you see this, click `Domain join instead` to create a **Local Account** because we don't need an Online Account,

![IMG](https://www.jea123.tk/img/OS-Win10-Install-12.png?)

(13.) think of a name as **Username** of your Local Account, then type it in the `Name` field. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-13.png?)

(14.) think of a **password** for this Username, then type it in the `Password` field. then Click `Next`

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
now type your answer to the question in the `Your answer` field (and remember the answer). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-16MOD2.png?)

(17.) repeat last step for the 2nd **security question**. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-17.png?)

(18.) repeat last step for the 3rd **security question**. then Click `Next` 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-18.png?)

(19.) if you see this, Click `No` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-19.png?)

(20.) if you see this, Click `Decline` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-20.png?)

(21.) if you see this, turn ***OFF*** ***ALL*** of them for your ***PRIVACY***. ***CAUTION***: you may need to Scroll to do that, so do ***NOT*** Click `Accept` in haste. then Click `Accept`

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
but for a Laptop today, its Wirelss Adapter may not work properly if the Laptop is newer than your OS Installer.  
the solution is to Update the the Driver of the Wirelss Adapter.  
but, have you found something? - yes, this is a dead loop.  
luckily, the Wired Adapter works well, usallly.  
so the true solution is to Update in a Wired way.  
once your Laptop is Updated to latest, your Wirelss Adapter should, normally, work well now.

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

## Windows 10 - Chapter 5: Configure the OS <a name="configure" />

here we are to Configure Windows 10, and after that(about 5 minutes) you'll quickly know, from practice, what 'Configure' means.

let's start!

### Windows 10 - Chapter 5.1: Configure the OS: Hardware <a name="cfg-hw" />

first, we'll inspect if the **Hardwares** are working porperly.  
usually, they're **audio**, **video**, and **network**(Wired/Wireless).  
if any of them does ***NOT*** work well, the first thing to do is to **[Update](#update)** (its **Driver**)

---

**audio**: Click on the Icon(an image representing a Program etc.) of the loudspeakers, then Click the small volume bar. normally, you will hear a sound, which indicates that audio is OK.

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-audio.png) 

---

**video**: if your screen isn't flickering, it's likely that video is OK. 

---

**network**: just try accessing a well-know Website in a browser

---

[back to toc](#toc)

### Windows 10 - Chapter 5.2: Configure the OS: Taskbar <a name="cfg-tb" />

next, we'll Configure the [**Taskbar**](#cfg-tb).

Taskbar is the bottom bar on the Desktop of Windows 10. it's called 'Taskbar' because in the computer world, a task roughly means an opened app and Taskbar is where the Icons of the opened apps stay.

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar.png) 

(1.) [optional] turn off `News`, which is very annoying:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsPRE.png) 

Right-Click anywhere blank on the Taskbar,  
then in the Context Menu, Move mouse to `News and interests`  
then in the Secondary Menu, Click `Turn off`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-news.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsMOD.png)

(2.) [optional] turn off `Cortana`, which is against your ***PRIVACY***(like ***Voice Recognization***):

Right-Click anywhere blank on the Taskbar,  
then in the Context Menu, Uncheck `Show Cortana button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Cortana.png)

now it's gone:
 
![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-CortanaMOD.png) 

(3.) [optional] show `Search Icon` instead of `Search Box`, which uses up too much space of the Taskbar:

Right-Click anywhere blank on the Taskbar,  
then in the Context Menu, Move mouse to `Search`  
then in the Secondary Menu, Click `Show search icon`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Search.png) 

now the Search Box is gone and only the Search Icon is here:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-SearchMOD.png) 

(4.) [optional] hide the Icon of `Task View` if you would rather use the Hotkey `WIN + TAB`:

Right-Click anywhere blank on the Taskbar,  
then in the Context Menu, Uncheck `Show Task View button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskView.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskViewMOD.png) 

(5.) [optional] Unpin `Email` if you don't use Email Clients much:

Right-Click on the Icon of Email,  
then in the Context Menu, Click `Unpin from Taskbar`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Email.png) 

[back to toc](#toc)

### Windows 10 - Chapter 5.3: Configure the OS: others <a name="cfg-other" />

in the end, we'll Configure other useful Options:

---

<a name="cfg-fs" />

for ***SECURITY*** reason, I strongly recommend you turn on `File name extensions` and `Hidden items`:

(1.) launch Windows Explorer (a Shortcut is to press the Hotkey `WIN + E`)

(2.1) Click `View`, then Check `File name extensions` by Clicking on the small square just left to it  
(2.2) Click `View`, then Check `Hidden items` by Clicking on the small square just left to it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-FS1.png) 

(3.) Click `View` to Verify the two are Checked

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-FS1MOD.png) 

---

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

+ `Rename` PC
+ ***NO*** `Remote Assistance`
+ (for a VM)
    + ***NO*** `System Protection`/`System Restore` 
    + (CLI in Admin Mode): `powercfg /h off`

***ADVANCED ENDs***

---

[back to toc](#toc)

## Windows 10 - Chapter 6: use the OS

tbd

[back to toc](#toc)



[1]: https://www.microsoft.com/en-us/software-download/windows10
