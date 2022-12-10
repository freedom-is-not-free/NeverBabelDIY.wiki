DIY(Do It Yourself) the [Software](terms.md#software) System of your PC(Personal Computer, NOT Political Correctness) - Windows 10 
 
by ***NeverBabel(writer) & Elsa(tester) & Anna(tester)***  
License: CC BY-SA https://creativecommons.org/licenses/  
updated on 19th Nov 2022  

<a name="toc" />

[toc]

## Windows 10 - preface

as has been mentioned, although Windows is not a [FOSS](terms.md#foss) [OS](terms.md#os), it's an [OS](terms.md#os) easy to begin with. and some beginners might even later get used to a [FOSS](terms.md#foss) [OS](terms.md#os), like [GNU/Linux](OS-Deb10.md).

as of 2022, a new laptop is probably pre-[Install](terms.md#install)ed with Windows 10, so you may think you needn't [Install](terms.md#install) it yourself. but what if your Windows 10 is in a mess? here are two means for such a situation:

### means 1: reset the [OS](terms.md#os)

some manufacturers may provide a quick way to reset the [OS](terms.md#os) of your laptop(***WARNING***: ***ALL DATA*** ON THE [DISK](terms.md#disk) WHERE YOUR [OS](terms.md#os) RESIDES WILL BE ***ERASED*** BY DOING SO; ***[BACKUP](BACKUP.md)*** WHAT YOU NEED BEFORE THE RESET), and of coz., you can contact the customer service of your manufacturer to get guide if you need/want to.

### means 2: re[Install](terms.md#Install) the [OS](terms.md#os)

however, it's possible that your laptop manufacturer has added some [Software](terms.md#software) other than Windows 10. although many of them are harmless(yet perhaps slow down your [PC](terms.md#pc)), some are ***NOT harmless*** and is hence called **Malware**.

proof: you can Search [Online](terms.md#online) "malware laptop build-in". if you can't see related result pages at all, change a [Search Engine](terms.md#se) because it's likely that that Search Engine is compromised - at least at this moment on this issue.

so I personally recommend [Install](terms.md#install)ing Windows 10 yourself.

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

+ you have a **[PC](terms.md#pc)** for the [OS](terms.md#os) to be [Install](terms.md#install)ed
+ you have a **network** connection because you need to update your [OS](terms.md#os) if your [Install](terms.md#install)er is not the latest (this implies that being [Offline](terms.md#offline) in the course of [Install](terms.md#install)ation is practical)
+ you have a **[DISK](terms.md#disk)** (better be an **SSD** so that your [OS](terms.md#os) won't be too slow, as of 2022) ready for use inside the [PC](terms.md#pc) of at least about **128GB**  
+ you have ***NO DATA*** you need on this [DISK](terms.md#disk), or you have ***[BACKUP](BACKUP.md)***ed them
+ you have a **USB Flash Drive** ready for use outside the [PC](terms.md#pc) of at least **8GB**
+ you have ***NO DATA*** you need on this USB Flash Drive, or you have ***[BACKUP](BACKUP.md)***ed them
+ you have a **[PC](terms.md#pc)** [Run](terms.md#run)ning an [OS](terms.md#os)(like Windows) so that it can be used to [Download](#download), [Verify](#verify) & Burn(#burn) the [Install](terms.md#install)er of our [OS](terms.md#os). it could be the same [PC](terms.md#pc) mentioned in the prerequisites #1, or another one

[back to toc](#toc)

## Windows 10 - Chapter 1: [Download](terms.md#download) an [Install](terms.md#install)er <a name="download" />

Download means [this](terms.md#download)

here are some means to retrieve a Windows [Install](terms.md#install)er;

+ [official Link][1] 
+ Search [Online](terms.md#online)
+ contact Microsoft

any way, you need to purchase an Activation Code from Microsoft.

<a name="act-code" />

q: what is **Activation Code**?  
a: Windows is proprietary, so one has to buy it to use it. unlike [Hardware](terms.md#hardware), [Software](terms.md#software) is virtual, and could be Copied at nearly zero cost, so it is sold in a different way. Microsoft allow people to [Download](terms.md#download) Windows freely([official Link][1]), but you must buy an Activation Code to legally use it. as for when to use the bought Activation Code, it's in the course of [Installation](#act-code-install)

nevertheless, in the case you already have bought a laptop with Windows 10 pre-[Install](terms.md#install)ed(which was already paid by, you know, you the consumer) but you want to [Install](terms.md#install) Windows 10 yourself due to the reason mentioned earlier, can you get the Activation Code - whether from Microsoft or your laptop manufacturer - for free?

[back to toc](#toc)

## Windows 10 - Chapter 2: (for ***SECURITY***; optional) Verify the [Install](terms.md#install)er <a name="verify" />

you can use Windows or GNU/Linux to Verify. here are the details:

### Windows 10 - Verify by [Hash/Checksum](terms.md#hash), using Windows + 7-Zip <a name="verify-hash-win" />

(1.) if you don't have 7-Zip yet, refer to [here](App-7-Zip.md)

(2.) launch [Windows Explorer](App-WindowsExplorer.md#launch)(a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN+E`) <a name="hotkey-we" />

(3.) navigate to the [File](terms.md#file) of the OS [Install](terms.md#install)er, then:

1. Right-Click on it
2. then on the [Context Menu](terms.md#context-menu), Move mouse to `7-Zip`
3. then on the [Secondary Menu](terms.md#secondary-menu), Move mouse to `CRC SHA`
4. then Click `SHA-256`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-1.png)

(4.) up pops such a Dialog, just wait seconds to minutes

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-2.png)

(5.) on the pop-up Dialog titled `Checksum information`, Double-Click the line of `SHA256`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-3.png)

(6.) on the pop-up Dialog titled `SHA256`, select the sole line by Double-Clicking it

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-4.png)

then:

1. Right-Click it
2. then on the [Context Menu](terms.md#context-menu), Click `Copy`
3. Click `Close`

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-4b.png)

(7.) close the previous Dialog titled `Checksum information` by Clicking `OK` on it

(8.) Search [Online](terms.md#online):

1. launch a [Browser](terms.md#browser)
2. go to a [Search Engine](terms.md#se)
3. in the Search Box of the [Search Engine](terms.md#se), press `CTRL+V` to Paste to Search then Verify

![IMG](https://www.jea123.tk/img/App-7-Zip-use-Verify-5.png)

### Windows 10 - Verify by [Hash/Checksum](terms.md#hash), using GNU/Linux <a name="verify-hash-lin" />

(tbd)

(1.) launch [Terminal](App-Terminal.md) (tbd)

(2.) navigate to the [Parent Dir](terms.md#parent-dir) of the [File](terms.md#file) of the OS [Install](terms.md#install)er

(3.) type `sha256sum FILENAME`

(4.) Copy the Checksum <a name="term-copy" />

1. select it
2. Right-Click on it
3. on the [Context Menu](terms.md#context-menu), Click `Copy`

(5.) Search

[back to toc](#toc)

## Windows 10 - Chapter 3: Burn the [Install](terms.md#install)er into a USB Flash Drive <a name="burn" />

**Burn** here means to 'Copy' the [Install](terms.md#install)er to the USB Flash Drive. since [OS](terms.md#os) is a special [Software](terms.md#software), its [Install](terms.md#install)er has to be 'Copied' by a special app, like **[Rufus](App-Rufus.md)**.

once this process is done, the USB Flash Drive will later be recognized as a Bootable(tbd) device by your [PC](terms.md#pc) during the [Install](terms.md#install)ation of the [OS](terms.md#os)

[back to toc](#toc)

## Windows 10 - Chapter 4: [Install](terms.md#install) the [OS](terms.md#os) from the USB Flash Drive just made

I divide the [Install](terms.md#install)ation process into 3 parts: 

+ [pre-Installation](#pre-i)
+ [the-Installation](#the-i)
+ [post-Installation](#post-i)

let's dive in!

### Windows 10 - Chapter 4.1: pre-[Install](terms.md#install)ation <a name="pre-i" />

(tbd) SEE BIOS

[back to toc](#toc)

### Windows 10 - Chapter 4.2: the [Install](terms.md#install)ation <a name="the-i" />

welcome! Windows 10 [Install](terms.md#install)er is working now, finally.

***CAUTION***: in the course of the [Install](terms.md#install)ation, if you see such an image below, just follow the instructions on the image to deal with **[Activation Code(aka. product key)](#act-code)**. after that, Click `Next`: <a name="act-code-install" />

![IMG](https://www.jea123.tk/img/OS-Win10-Install-00.png?)

then, just follow me step by step:

---

(1.) **language** etc: Select what you need, or simply leave it alone(<u>**e.g.**</u> your language is not in the list). then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-01.png?)

PS: one might laught her head off that "your language is not in the list". God, please forgive people like her, for they don't what they're saying. there're so many different languages in the world: as long as two men couldn't literally understand what the other is speaking, they're speaking two different languages, even the two languages are called 'dialects' (due to propaganda by the state or the msm(main stream media) etc). 

(2.) **confirmation** for formal [Install](terms.md#install)ation. Click `Install now`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02.png?)

if you see this, just wait. 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-02POST.png?)

(3.) a list of possible **[Edition](terms.md#edition)s** in the [Install](terms.md#install)er. Select one [you've bought](#act-code)(you know, different [Edition](terms.md#edition) are of different price) by Clicking that [Edition](terms.md#edition). then Click `Next` <a name="edition"/>

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03.png?)

(this [Screenshot](terms.md#screenshot) below, from another [Install](terms.md#install)er of Windows 10, also demostrated this same step.)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-03ALT.png?)

(4.) **license**: just Check `I accept the license terms` (by Clicking the small square just left to it) for otherwise you can't proceed. then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-04.png?)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-04MOD.png?)

(5.) we want a fresh [Install](terms.md#install)ation, ***NOT*** upgrading an exising Windows, so Click `Custom: [Install](terms.md#install) Windows only (advanced)`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-05.png?)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-05MOD.png?)

***NOTE***: the [DISK](terms.md#disk) we've prepared hasn't been used yet. it will be used in the next step

(6.) the sole item highlighted in blue is the **[DISK](terms.md#disk)** where our Windows 10 is to be [Install](terms.md#install)ed. and if there are multiple items, you need to Select one of them to use. (***LAST WARNING***: ***ALL DATA*** ON THIS [DISK](terms.md#disk) WILL BE ***ERASED*** BY DOING SO; ***[BACKUP](BACKUP.md)*** WHAT YOU NEED NOW). ready? then Click `Next`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-06.png?)

***NOTE***: the [DISK](terms.md#disk) we've prepared is being used from the moment you Click `Next`

(7.) just wait. since this is the main process of the [Install](terms.md#install)ation, it may take some time(from minutes to hours, depending on how fast your [PC](terms.md#pc), esp. the [DISK](terms.md#disk), is. that's why **SSD** was recommended), you may take a cup of coffee :)

PS: I call it the main process because this is when Windows is Copied and [Install](terms.md#install)ed and is the most time costing. 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-07.png?)

(8.) if you see this, just wait.

![IMG](https://www.jea123.tk/img/OS-Win10-Install-08PRE.png?)

**region**: Select what you need, or simply leave it alone(<u>**e.g.**</u> your region is not in the list). then Click `Yes`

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

then you can try Clicking one of the two following Buttons (I personally prefer the 1st one)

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

(16.) Select a **security question** from the Dropdown List. details of how:

1. Click `\/` on the rightmost of the bar highlighted in blue with text `Security question (1 of 3)`. now you should see a Dropdown List of questions
2. Select a question: 
    1. Move your mouse so that the mouse Cursor points at the question you are to Select
    2. Click on it

![IMG](https://www.jea123.tk/img/OS-Win10-Install-16.png?)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-16MOD.png?)

if you've done nothing wrong, now the bar should display the question you've Selected.  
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

(21.) if you see this, ***turn OFF ALL*** of them for your ***PRIVACY***. ***CAUTION***: you may need to Scroll to do that, so do ***NOT*** Click `Accept` in haste. then, once you are certain *** ALL ARE OFF*** Click `Accept`

![IMG](https://www.jea123.tk/img/OS-Win10-Install-21.png?)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-21MOD.png?)

![IMG](https://www.jea123.tk/img/OS-Win10-Install-21MOD2.png?)

(22.) if you see this, Click `Not now` for your ***PRIVACY***

![IMG](https://www.jea123.tk/img/OS-Win10-Install-22.png?)

if you see this, just wait

![IMG](https://www.jea123.tk/img/OS-Win10-Install-22POST.png?)

---

welcome! now Windows 10 is **[Install](terms.md#install)ed** and ready for use, although we can [**update**](#update) & [**Configure**](#configure) it first 

![IMG](https://www.jea123.tk/img/OS-Win10-Install-23.png?)

[back to toc](#toc)

### Windows 10 - Chapter 4.3: post-[Install](terms.md#install)ation <a name="post-i" />

---

<a name="update" />

the 1st thing we need to do after the [Install](terms.md#install)ation is to **update** the [OS](terms.md#os) because our [OS](terms.md#os) [Install](terms.md#install)er may be outdated.

***CAUTION BEGINs***  

a network connection is required to update the [OS](terms.md#os).

and a Wireless Adapter is usually what such a network connection depends on if you're using a laptop  

but the Wirelss Adapter might not work properly if the laptop is newer than your [OS](terms.md#os) [Install](terms.md#install)er.  

so the solution is to update the [OS](terms.md#os) so that the Wireless Adapter would work properly 

wait, have you found something? - yes, this is a dead loop: the Wireless Adapter must work properly first of all for us to adopt this solution.  

so the true solution is still update the [OS](terms.md#os), yet in a Wired way, which, luckily, usallly works well even your [OS]terms.md#os) is not the latest

once your laptop is updated to latest, your Wirelss Adapter should, normally, work properly from now on.

***CAUTION ENDs***

(1.) type in `update` in the Search Box, then Click `Check for updates` <a name="update-1" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-1.png)

(2.) if you see `You're not up to date`, Click `Check for updates`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-2.png)

(3.) you will then see something like `Checking for updates...`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-3.png)

(4.) when you see all `Status` are `Pending restart`, Click `Restart now`. (here in this [Screenshot](terms.md#screenshot) below, one `Status` is `Downloading - 84%`, so be patient, wait)

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-4.png)

(5.) once restarted and then you're in Windows again, repeat from [step 1](#update-1). then if you see `You're up to date`, it's done; otherwise repeat the steps

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Update-5.png)

---

[back to toc](#toc)

## Windows 10 - Chapter 5: [Configure](terms.md#configure) the [OS](terms.md#os) <a name="cfg" />

here we are to [Configure](terms.md#configure) the [OS](terms.md#os), and after that(about 5 minutes) you'll quickly know, from practice, what 'Configure' means.

let's start!

### Windows 10 - Chapter 5.1: [Configure](terms.md#configure) the [OS](terms.md#os): [Hardware](terms.md#hardware) <a name="cfg-hw" />

first, we'll inspect if the **[Hardware](terms.md#hardware)** are working porperly.  
usually, they're **audio**, **video**, and **network(Wired/Wireless)**.  
if any of them does ***NOT*** work properly, the first thing to do is to **[update](#update)** (its **[Driver](terms.md#driver)**)

---

<a name="icon" />

**audio**: Click the [Icon](terms.md#icon) of the loudspeakers, then on the appearing volume scale, Click the small volume bar. normally, you will hear a sound, which indicates that audio is OK. then Click anywhere blank on [Desktop](terms.md#desktop) to disappear the volume scale

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-audio.png) 

---

**video**: if your screen isn't flickering, it's likely that video/display is OK. if you're still not sure, try and see if you can adjust the [Resolution](terms.md#resolution) <a name="cfg-hw-v-r" />

(1.) Right-Click anywhere blank on [Desktop](terms.md#desktop)

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-video-Reso-1.png)

(2.) here we're at the `Settings` of `Display`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-video-Reso-2.png)

(3.) (you might need to Scroll down first) adjust `Display resolution`. details of how:

1. Click `\/` on the rightmost of the bar with the current [Resolution](terms.md#resolution) just below `Display resolution`. now you should see a Dropdown List of [Resolution](terms.md#resolution)s
2. Select a [Resolution](terms.md#resolution): 
    1. Move your mouse so that the mouse Cursor points at the [Resolution](terms.md#resolution) you are to Select
    2. Click on it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-video-Reso-3.png) 

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Hardware-video-Reso-3b.png) 

---

**network**: just try accessing a well-know [Website](terms.md#website) in a [Browser](terms.md#browser)

---

[back to toc](#toc)

### Windows 10 - Chapter 5.2: [Configure](terms.md#configure) the [OS](terms.md#os): [Taskbar](terms.md#taskbar) <a name="cfg-tb" />

next, we'll [Configure](terms.md#configure) the [Taskbar](terms.md#taskbar). <a name="taskbar" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar.png) 

(1.) [optional] turn off `News`, which is very annoying:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsPRE.png) 

Right-Click anywhere blank on the [Taskbar](terms.md#taskbar),  
then in the [Context Menu](terms.md#context-menu), Move mouse to `News and interests`  
then in the [Secondary Menu](terms.md#secondary-menu), Click `Turn off` <a name="cm" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-news.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-newsMOD.png)

(2.) [optional] turn off `Cortana`, which is against your ***PRIVACY***(like ***Voice Recognization***):

Right-Click anywhere blank on the [Taskbar](terms.md#taskbar),  
then in the [Context Menu](terms.md#context-menu), Uncheck `Show Cortana button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Cortana.png)

now it's gone:
 
![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-CortanaMOD.png) 

(3.) [optional] show `Search Icon` instead of `Search Box`, which uses up too much space of the [Taskbar](terms.md#taskbar):

Right-Click anywhere blank on the [Taskbar](terms.md#taskbar),  
then in the [Context Menu](terms.md#context-menu), Move mouse to `Search`  
then in the [Secondary Menu](terms.md#secondary-menu), Click `Show search icon`

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Search.png) 

now the Search Box is gone and only the Search [Icon](terms.md#icon) is here:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-SearchMOD.png) 

(4.) [optional] hide the [Icon](terms.md#icon) of `Task View` if you would rather use the [Hotkey](terms.md#hotkey) `WIN+TAB`: <a name="hotkey-at" />

Right-Click anywhere blank on the [Taskbar](terms.md#taskbar),  
then in the [Context Menu](terms.md#context-menu), Uncheck `Show Task View button` by Clicking it

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskView.png) 

now it's gone:

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-TaskViewMOD.png) 

(5.) [optional] [Unpin](terms.md#unpin) `Email` if you don't use Email Client app(s) much:

Right-Click on the [Icon](terms.md#icon) of Email,  
then in the [Context Menu](terms.md#context-menu), Click `Unpin from Taskbar` <a name="email" />

![IMG](https://www.jea123.tk/img/OS-Win10-Configure-Taskbar-Email.png) 

[back to toc](#toc)

### Windows 10 - Chapter 5.3: [Configure](terms.md#configure) the [OS](terms.md#os): others <a name="cfg-other" />

in the end, we'll [Configure](terms.md#configure) others:

---

<a name="cfg-fs" />

for ***SECURITY*** reason, I strongly recommend you turn on `File name extensions` and `Hidden items` to show them in [Windows Explorer](App-WindowsExplorer.md): <a name="extension" />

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
    + ***NO*
    ** `System Protection`/`System Restore` 
    + (CLI in Admin Mode): `powercfg /h off`

***ADVANCED ENDs***

---

[back to toc](#toc)

## Windows 10 - Chapter 6: use the [OS](terms.md#os)

now that the [OS](terms.md#os) is [Install](terms.md#install)ed and [Configure](terms.md#configure)d, and [common Harewares are working properly](#cfg-hw), we can proceed:

+ if you have some uncommon [Hardware](terms.md#hardware), [Install](terms.md#install) [Driver](terms.md#driver)s
+ otherwise go [Install](terms.md#install) [apps](Apps.md)
+ or you can try [GNU/Linux](OS-Deb10.md)
+ or you can even try [VM](terms.md#VM)
+ or read troubelshoots and howtos from below

tbd: Shortkey

### Windows 10 - troubelshoots and howto-s

#### Windows 10 - howto shut-down/restart the OS? <a name="sd-r" />

(1.) Click the Windows logo on the bottom-left corner (a Shortcut is to press the [Hotkey](terms.md#hotkey) `WIN`) <a name="hotkey-win" />

![IMG](https://www.jea123.tk/img/OS-Win10-use-Power-1.png)

(2.) on the Windows menu that appears, Click as either of the images below demostrates:

![IMG](https://www.jea123.tk/img/OS-Win10-use-Power-2.png)

![IMG](https://www.jea123.tk/img/OS-Win10-use-Power-2ALT.png)

(3.) (***WARNING***: [Save](terms.md#save) [Unsaved File](terms.md#unsaved)s first!) Click what you need: `Restart` / `Shut down` / etc.

![IMG](https://www.jea123.tk/img/OS-Win10-use-Power-3.png)

[back to toc](#toc)

#### Windows 10 - howto know if my [PC](terms.md#pc) is 64-bit (x64) or 32-bit(x86)? <a name="6432" />  

1. press the [Hotkey](terms.md#hotkey) `WIN+BREAK` <a name="hotkey-win-break" />
2. on the pop-up Window, locate `System Type` and you'll know. <u>**e.g.**</u> the image below tells you that it's 64-bit (x64):

![IMG](https://www.jea123.tk/img/OS-Win10-use-hw-cpu-6432.png)

[back to toc](#toc)

#### Windows 10 - howto adjust the Resolution of a Display?

Click [here](#cfg-hw-v-r)

[back to toc](#toc)

#### Windows 10 - howto safely remove a USB Flash? <a name="safely-remove" />

there are multiple means to achieve this:

+ you can wait for minutes to tens of minutes
+ you can [shut-down/restart your Windows](#sd-r)
+

(tbd)

[back to toc](#toc)

#### howto make USB Flash Write fast again

https://blog.oxplot.com/make-usb-flash-write-fast-again

[back to toc](#toc)

#### Windows 10 - howto remove a Drive Letter?

***ADVANCED BEGINs*** (**ignore** this section if you're a beginner)

(1.) the GUI way

`compmgmt.msc` -> `Disk Management`

(2.) the CLI way

```
diskpart
list disk
select disk
list part
select partition
attributes volume
attributes volume clear NoDefaultDriveLetter
attributes volume clear hidden
```

***ADVANCED ENDs***

[back to toc](#toc)

#### Windows 10 - troubleshoot: `The specified path does not exist`

##### symptom

you see `The specified path does not exist` on a pop-up Dialog when Double-Clicking an *`.exe`* [File](terms.md#file)
  
##### solution

probably, the *`.exe`* [File](terms.md#file) was [Execute](terms.md#execute)d Remotely, i.e., ***NOT*** on your Local Drive.  
so [Copy](terms.md#cp) the *`.exe`* [File](terms.md#file) to a [Dir/Folder](terms.md#dir) in Local Drive and Double-Click the [Copied ](terms.md#cp) [File](terms.md#file)

[back to toc](#toc)



[1]: https://www.microsoft.com/en-us/software-download/windows10
