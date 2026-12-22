---
title: ClusterCloud User Manual
sidebar_position: 6
---

# ClusterCloud User Manual

## Overview

SpacemiT ClusterCloud is a browser-based RISC-V device cloud. You can reserve a development device by specification, connect to it through a browser terminal or remote desktop, transfer files, and monitor utilization and throughput.

Open the ClusterCloud URL in a browser. No local SSH client, serial tool, or device cable is required for the browser workflows described here.

> **Note:** The screenshots in this manual were captured in a demonstration environment. The account name, dates, availability, addresses, and selected specifications are examples only. Do not reuse them as production values.

## Before You Sign In

Open the ClusterCloud URL provided by your administrator. The sign-in page is the starting point. Use **EN / 中文** to change the interface language, or **API Guide** to open the built-in API and MCP documentation.

If you already have an account, go to [Sign In](#sign-in). Otherwise, see [Create an Account](#create-an-account).

> **Warning** — Back up required files before a reservation expires or before resetting or releasing an instance. Reinstalling or reclaiming a device may erase data.

## Sign In

Use your ClusterCloud username and password to sign in.

![ClusterCloud sign-in page](static/clustercloud-login-en.png)

1. Enter your username in **Username**.
2. Enter your password in **Password**.
3. Select **Remember username** to save your username, but not your password.
4. Click **Sign in**.

After signing in, [apply for a device](#apply-for-a-device) or open an existing reservation in [My Devices](#my-devices).

## Create an Account

If you do not have an account, click **Register now** on the sign-in page.

![ClusterCloud registration page](static/clustercloud-register-en.png)

1. Enter a **Username** containing 3–32 characters.
2. Enter a **Password** containing 8–64 characters and no more than 72 bytes. Include at least three of uppercase letters, lowercase letters, digits, and symbols.
3. Re-enter the password in **Confirm password**.
4. Optionally enter a **Nickname**. This display name appears in the signed-in interface.
5. Optionally enter an **Email** address for account recovery and notifications.
6. Click **Register**.

After registration, use **Back to sign in** to return to the login page.

## Apply for a Device

Click **Apply for Device** in the top navigation bar. If you have no active reservations, you can also click **Apply for a device** on the **My Devices** page.

![Apply for Device](static/clustercloud-apply-en.png)

ClusterCloud automatically assigns an available device that matches the selected specification. You do not choose a physical device during this process.

### Choose the Specification

The **① Choose specs** panel includes:

- **CPU model:** Select the processor platform.
- **Memory:** Select the available memory size.
- **Disk:** Select the available storage capacity.
- **Operating system:** Select the preinstalled OS version.
- **Chip platform:** Select the architecture or platform.

The panel on the right shows your selections and the estimated expiry time.

### Choose the Duration

Under **② Duration**, select a period such as 1 hour, 1 day, 3 days, or 30 days. ClusterCloud updates the estimated expiry time.

### Name and Confirm the Instance

In the **③ Confirm** panel, you can enter an **Instance name** to distinguish your devices. Only you can see the name. You can change it later in **My Devices**.

The confirmation panel summarizes the CPU model, memory, disk, operating system, chip platform, duration, and estimated expiry time. It also warns that the instance is exclusive to you while reserved and may be reclaimed and reflashed after it expires.

Review the specifications and estimated expiry, then click **④ Submit**. After a successful application, the instance appears in [My Devices](#my-devices).

### Application Limits

ClusterCloud limits how many requests you can make per day and how many devices you can reserve at the same time. If you reach the daily limit, try again after midnight (server time). Releasing a device does not reset your daily request count.

To request a higher daily limit or a higher limit on simultaneous reservations, contact SpacemiT Technical Support.

## My Devices

**My Devices** lists the current account's reservations. The summary counts devices **In use**, **Online**, and **Expiring in 24h**.

When there are no active reservations, select **Apply for a device** to [request one](#apply-for-a-device). **Refresh** reloads the page data.

![My Devices with no active reservations](static/clustercloud-instances-en.png)

### Review and Rename an Instance

**① Instance details** include the name, number, online status, IP address, hardware specifications, and OS. Check **② Remaining** for the time left and the expiry date. Under **③ Actions**, click **Open** to [use the device in a browser](#use-the-device-in-a-browser), or choose **Renew**, **Reset**, or **Release**.

![Active instance card](static/clustercloud-instances-active-en.png)

Click the pencil icon beside the instance name to open **Rename**. Enter a name and click **Save**, or **Cancel** to leave it unchanged. The name is private to your account. Saving an empty name restores the default **Instance #id** label.

![Rename instance dialog](static/clustercloud-rename-dialog-en.png)

### Monitor an Instance

Use the **① time range** selector to view the last **30 min**, **1 hour**, **6 hours**, **12 hours**, **24 hours**, or **7 days**. **② Utilization** plots CPU, memory, and disk usage. **③ Network & disk throughput** plots upload, download, disk-read, and disk-write rates. Changing the range does not extend the reservation.

![Monitoring range selector and utilization and throughput charts](static/clustercloud-monitoring-en.png)

### Renew an Instance

Click **Renew** before the reservation expires. Check how many renewals you have left, the extension period, and the **New expiry**. The extension starts at the current expiry time. You cannot undo a renewal. Click **Confirm renewal** to proceed or **Cancel** to keep the current expiry time.

![Renewal allowance, extension, and new expiry](static/clustercloud-renew-dialog-en.png)

After a successful renewal, check **Remaining** and the expiry on the instance card. The daily device-request limit and renewal allowance are separate counters.

### Reset an Instance

**Reset** reinstalls the operating system and interrupts access. Back up needed files first. Click **Reset**, select the intended image, and review the target instance. Click **Confirm reset** only when ready, or **Cancel** to keep the current system. The dialog states that the lease is extended to compensate for flashing time.

![Reset confirmation and image selection](static/clustercloud-reset-dialog-en.png)

The custom-package option supports `.tar.gz` and `.zip` uploads. Its on-screen warning says uploaded packages are deleted after 24 hours, whether or not they are in use.

### Release an Instance

Click **Release** when finished. Check the instance number and select **Confirm release**, or **Cancel** to retain the reservation. Release is irreversible and removes the instance from **My Devices**. It does not restore the daily application allowance.

![Release confirmation dialog](static/clustercloud-release-dialog-en.png)

For an instance that disappears or becomes inaccessible after expiry, see [The instance disappeared after expiry](#the-instance-disappeared-after-expiry).

## Use the Device in a Browser

Click **Open** on an active instance card. Before using the terminal, accessing files, or opening the remote desktop, verify the instance name and number in the console header.

![Terminal Console with terminal and file browser](static/clustercloud-open-en.png)

Use the **① file browser** to manage files and the **② terminal pane** to enter commands. The **③ toolbar** lets you open sessions and arrange panes. The **④ status bar** shows resource usage and display settings.

### Terminal Sessions

The first session uses SSH. Use the **① connection buttons** to open another session: **+ SSH** for an SSH tab, **+ ADB** for an ADB shell, or **+ Serial** for a serial session. Click a tab such as **Terminal #1** to switch sessions. ADB and Serial are exclusive channels and may be unavailable if already in use. Serial can display boot output or an OS login prompt.

![Terminal session tabs and connection and layout controls](static/clustercloud-terminal-modes-en.png)

Before typing a command, check which terminal pane is active. If the connection fails, open **My Devices** and verify that the instance is still reserved by your account and online before starting a new session.

### Terminal Display and Tools

- Use the **② split buttons** to arrange panes side by side or one above the other. Click **③ Fullscreen** to expand the view.
- Use **Search (current pane)** to find text and **Export scrollback** to download terminal output. Check the output for sensitive information before sharing it.
- The status bar shows CPU, memory, disk usage, and cursor position. Use its font-size buttons and font/theme lists to adjust readability.

### File Browser

Hover over an icon on the **① toolbar** to see its label. Check the **② current path** before opening a folder in the **③ file list**. Use the breadcrumb path, **Parent directory**, or `..` to navigate. Click a file to select it. The **④ selected file** is highlighted.

![File browser toolbar, current path, and selected file](static/clustercloud-files-selected-en.png)

- **New folder / New file** opens a name dialog. Enter a name and click **OK**, or **Cancel** to close it.
- **Upload** opens the file-selection interface for the current directory. Check the destination before choosing a local file.
- **Download selected file** requires a selected file. The button is disabled when no file is selected.
- **Refresh** reloads the directory listing.

File changes affect the remote device. Check the destination, permissions, and any overwrite prompt before proceeding. For failures, see [File operations fail](#file-operations-fail).

### Remote Desktop

Open **Remote Desktop**. Use the **① protocol selector** to choose **VNC** or **RDP**, depending on device support. Wait until the **② connection status** reads **Connected** before using the desktop. Click **Terminal** to return to the shell.

![Connected Remote Desktop and its toolbar](static/clustercloud-remote-desktop-en.png)

- **③ Desktop controls:**
  - **Screenshot** captures the remote display.
  - **Fullscreen** expands the display. **Fit window / Actual size** controls scaling.
  - **Clipboard** opens clipboard controls.
- **④ Disconnect:** Close the remote desktop session without releasing the instance.

When **Not connected** appears, click **Connect** to start a session. Switching back to Remote Desktop after a disconnect does not reconnect automatically.

![Remote Desktop reconnect prompt](static/clustercloud-remote-desktop-disconnected-en.png)

If the device is unavailable, follow [The console says the device is temporarily unavailable](#the-console-says-the-device-is-temporarily-unavailable).

### Device Actions

**Actions** provides reboot, power, force-restart, and flash-mode controls. These can interrupt services and sessions. Verify the target and read any confirmation before proceeding.

![Device Actions menu](static/clustercloud-actions-en.png)

## My Profile

Open the account menu and choose **My profile** to manage account information.

![My profile](static/clustercloud-profile-en.png)

The profile page shows your account name, role, status, registration time, last sign-in, and sign-in IP. On the **① Profile** tab, edit your nickname or email address and click **Save**. You cannot change your username.

Use **② Password** to change your sign-in password and **③ API Keys** to manage credentials for automation.

### Change the Password

On the **Password** tab, enter your current password. Choose a new password of 8–64 characters (up to 72 bytes) and enter it in both **New password** and **Confirm password**. Make sure the two entries match, then click **Change password**. After the change, sign in again with your new password.

![Password change form](static/clustercloud-password-en.png)

### Manage API Keys

Open **API Keys** to use a key for scripts, CLIs, or MCP clients. The page shows the current key count and limit. The example account permits up to 10 keys. Enter a key name and click **Create key**. The full key is shown only once; save it immediately in a secure credential store. Never put it in source code, screenshots, browser-side code, or support tickets. If a key is lost, create a replacement. To retire a key, use the built-in API Guide’s revocation instructions, verify the key ID, and update any clients that depend on it.

![API Keys page](static/clustercloud-apikey-en.png)

> **Warning** — API keys inherit the account’s permissions. Never publish passwords, API keys, JWT tokens, or credential files. Revoking a key prevents clients using that key from authenticating.

## API Guide and MCP

Open **API Guide** from the page header. **API documentation** covers authentication, reservations, instances, files, sessions, and error codes. Select **MCP integration** for client installation and credential setup. Use the guide served by your deployment for current endpoint paths, fields, and installation commands.

Browser use does not require API or MCP setup. For credential handling, see [Manage API Keys](#manage-api-keys).

## Troubleshooting

### The application was rejected with `10054`

You’ve reached the daily request limit. Try again after midnight (server time). To request a higher limit, see [Application Limits](#application-limits).

### The application was rejected with `10023`

You’ve reached the maximum number of devices you can reserve at once. Check **My Devices** and wait for a reservation to expire or release a device you no longer need before applying again.

### The instance disappeared after expiry

Refresh **My Devices**. If the reservation has ended, [apply for another device](#apply-for-a-device). Availability and application limits still apply. Do not assume that a new reservation restores the old device or its files. Contact your administrator if you need help recovering access or data.

### The console says the device is temporarily unavailable

Return to **My Devices** and refresh the page. Check that the instance is still reserved by your account and online. This message can appear if the device no longer exists, your account no longer holds the reservation, or an administrator has disabled remote access. If you still cannot access an active instance, contact your administrator.

![Device temporarily unavailable message](static/clustercloud-expired-instance-en.png)

### The terminal or Remote Desktop cannot connect

Check network access, then open **My Devices** and verify that the instance is still reserved by your account and online. For a disconnected desktop, use the [Connect button](#remote-desktop). If an exclusive terminal channel is busy, check other open sessions. Report the connection mode and visible error to the administrator if the problem continues.

### File operations fail

Check the destination path and directory permissions. If Download is disabled, select a regular file first. Refresh the listing to verify whether an interrupted operation completed before retrying. Avoid repeated uploads to the wrong directory or attempts to alter protected system files.

### A password or API Key operation is unavailable

For a password change, check the current password, new-password length, and confirmation. 
For API keys, enter a key name and check the count against the displayed limit. 
Keep actual credentials out of error reports.

### A power or flash action is unavailable

Check the reservation and device status. Record the visible error, instance number, time, and request ID if shown, then contact the administrator. Avoid repeated device-state changes while investigating.
