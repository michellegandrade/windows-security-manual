# Basic Windows Security Manual

**A step-by-step guide to check whether your computer is protected against intrusions**

Author: Michelle G. Andrade | GRC & Cybersecurity

## What this manual is for

This guide shows, in simple terms, how to run a basic security check on a Windows computer. You don't need to be technical: just follow the steps in order.

It is meant for anyone who:

- gets strange pop-ups on the screen, as if someone were trying to connect;
- feels the computer is slow or acting differently;
- simply wants to keep the machine safe day to day.

**Tip:** you don't need to finish one step before starting the next. The virus scan, for example, runs on its own in the background.

**Warning:** if a suspicious message appears, don't click it and don't accept any connection request. Take a screenshot with **Windows + Shift + S** and look into it calmly.

## Step 1 – Run a full virus scan

Windows comes with a free antivirus, Microsoft Defender. A full scan checks every file and program on the machine.

1. Click the **Start** button and type **Windows Security**. Open the app.
2. Click **Virus & threat protection**.
3. Click **Scan options**.
4. Select **Full scan**.
5. Click **Scan now**.

The scan can take from 20 minutes to a few hours. You can keep using the computer as usual.

**Expected result:** the message "No current threats". If a threat shows up, follow Defender's own recommendation (usually quarantine or remove).

## Step 2 – Make sure the firewall is on

The firewall works like a doorman: it decides who can and who can't connect to your computer.

1. Still in **Windows Security**, click **Firewall & network protection**.
2. You'll see three network types: **Domain network**, **Private network** and **Public network**.
3. Check that all three show the firewall as **On** (with a green check).
4. If any is off, click it and turn the firewall on.

## Step 3 – Turn off remote access

Remote Desktop lets another person control your computer over the internet. If you don't use it, keep it off.

1. Click **Start** and type **Settings**. Open the app.
2. Click **System**.
3. Scroll down and click **Remote Desktop**.
4. Check that it is **Off**. If it's on and you don't use it, turn it off.

## Step 4 – Keep Windows up to date

Updates fix security flaws that hackers could exploit. An outdated system is an open door.

1. In **Settings**, click **Windows Update** in the left menu.
2. Click **Check for updates**.
3. If updates appear, let them install.
4. If the computer asks to restart, save your files and restart.

## Step 5 – Look for remote access programs

Some programs let someone control the computer from a distance. They're useful for tech support, but they're also widely used in scams.

1. In **Settings**, click **Apps** and then **Installed apps**.
2. Look through the list for names such as:
   - AnyDesk
   - TeamViewer
   - Chrome Remote Desktop
   - UltraViewer
   - RustDesk
3. If you find one you didn't install or don't use, click the three dots next to it and choose **Uninstall**.

## Step 6 – Review the programs that start with the computer

Malicious programs often hide among the ones that open automatically when the computer starts. Reviewing this list also makes the machine faster.

1. Press **Ctrl + Shift + Esc** to open **Task Manager**.
2. In the left menu, click **Startup apps**.
3. Look at the list and the status column (**Enabled** or **Disabled**).

**Disabling here does not delete the program.** It just stops it from opening on its own; you can still open it whenever you want.

**Examples that can usually be disabled:**

- program updaters (Adobe, Logitech and similar);
- manufacturer notifications and utilities (HP, Dell, Lenovo);
- games and platforms such as Xbox or Steam;
- browsers and meeting apps you don't use every day.

**Examples that are better left enabled:**

- Windows security items;
- sound and graphics drivers (Realtek, Intel);
- VPN;
- cloud backup services (OneDrive, iCloud, Google Drive).

**Warning signs:** names you don't recognize, generic names (like "Update.exe") or programs with no identified publisher. These should be investigated in Step 7.

## Step 7 – Investigate a suspicious program

Before deleting anything, find out what the program is. That way you won't remove something important by mistake.

**7.1 – See where the program is stored**

1. In **Task Manager**, under **Startup apps**, right-click the program.
2. Choose **Open file location**.
3. Look at the path in the address bar. The folder name often reveals which program it belongs to.

Folders like **AppData\Local** are used by many normal programs, but they're also a common hiding place for malicious ones.

**7.2 – Check the digital signature**

The digital signature works like the program's ID card: it shows which company made it.

1. Right-click the file and choose **Properties**.
2. Open the **Digital Signatures** tab.
3. Look at the name under **Name of signer**.

If the tab is empty or doesn't exist, the program isn't signed. That doesn't prove it's a virus, but it's a reason to pay attention.

**7.3 – Disable it while you investigate**

1. Go back to **Task Manager**, under **Startup apps**.
2. Right-click the program and choose **Disable**.

**7.4 – Scan the file with Defender**

1. In the program's folder, right-click the file.
2. Click **Show more options**.
3. Choose **Scan with Microsoft Defender**.

**7.5 – Get a second opinion on VirusTotal**

VirusTotal is a free website that checks a file with dozens of antivirus engines at once.

1. Go to **virustotal.com**.
2. Click **Choose file**.
3. To reach hidden folders, click the window's address bar, type **%LOCALAPPDATA%** and press **Enter**.
4. Select the file and click **Open**.
5. Check the result, for example "0/70" or "3/70".

**How to read it:**

- **0 or 1 engine flagging it:** almost always safe or a false alarm.
- **Several engines flagging it:** treat it as a threat and remove the program.

**Careful:** files uploaded to VirusTotal may become visible to other people. Upload only program files, never personal or client documents.

**7.6 – Decide**

- If it's safe and you use it: you can enable it again.
- If it's safe but you don't use it: uninstall it under **Installed apps**.
- If it's dangerous: uninstall it and run another full scan (Step 1).

## Step 8 – Clean up browser notifications

Many "intrusion alerts" that pop up on screen are actually notifications from websites that were given permission to send them. They often imitate security messages to trick you.

**In Google Chrome:**

1. In the address bar, type **chrome://settings/content/notifications** and press **Enter**.
2. Look at the list of sites **allowed to send notifications**.
3. Keep only the ones you know and use, such as email, calendar or meeting tools.
4. For unknown ones, click the three dots next to them and choose **Remove** or **Block**.

## Step 9 – Review browser extensions

Extensions are small programs that run inside the browser. Some can see everything you do online.

1. In Chrome's address bar, type **chrome://extensions** and press **Enter**.
2. Look at each installed extension.
3. To remove one, click **Remove**.

**Examples of extensions that deserve attention:**

- extensions that handle cookies or passwords;
- third-party apps for social networks (that ask for access to your account);
- online PDF translators or converters, which may send your files to external servers;
- online exam extensions you no longer use;
- any extension you don't remember installing.

**Examples that are usually safe:** official extensions from well-known companies, such as Google, Adobe, Microsoft or your VPN provider.

**Warning:** if you removed a suspicious extension that handled cookies or passwords, change the passwords of your most important accounts and turn on two-step verification.

## Summary – Quick checklist

- [ ] Full virus scan done, no threats
- [ ] Firewall on for all three networks
- [ ] Remote Desktop off
- [ ] Windows up to date
- [ ] No unknown remote access programs
- [ ] Startup programs reviewed
- [ ] Suspicious programs investigated
- [ ] Browser notifications cleaned up
- [ ] Browser extensions reviewed

## Everyday good practices

- Repeat this check every three months or whenever you notice something odd.
- Install programs only from official websites.
- Be wary of on-screen messages urging you to click, call or install something right away.
- Use a different password for each account and turn on two-step verification.
- Keep backups of your important files.
