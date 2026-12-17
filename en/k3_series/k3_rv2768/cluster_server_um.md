---
title: Cluster Server User Manual
sidebar_position: 5
---

# Cluster Server User Manual

## Revision History

| Version | Date | Notes |
| --- | --- | --- |
| V1.1 | 2026.12.14 | Restructured the manual, updated screenshots and procedures, and expanded the FAQ and troubleshooting sections. |
| V1.0 | 2026.11.19 | Initial release |

## Overview

Cluster Server is a web-based management platform for SpacemiT cluster servers. From a single interface, you can manage multiple devices, monitor their status, configure networks, upgrade firmware, deploy models, and run batch tasks.

To access Cluster Server, open its management URL in a web browser. No additional client software is required.

This manual explains how to log in and navigate the home page, then shows you how to use each feature.

Use the screenshots to find the controls described in this manual. Control names and locations may vary by software version, user role, and device capabilities. The screenshots show a demo system. Dates, addresses, readings, and settings are examples only. Some demo records and system messages appear in Chinese.

> **Note:** This manual describes functionality and does not grant authorization to perform operations. Before carrying out operations such as power control, network configuration, firmware updates, batch programming, or script execution, ensure that you have the appropriate authorization, verify the target devices and relevant configurations, and validate the procedures on authorized test devices.

## Connecting to Cluster Server

This section explains how to get the server's IP address, log in, and navigate the interface. If you already know the management URL, skip to [Logging In to Cluster Server](#logging-in-to-cluster-server).

### Getting the Cluster Server IP Address

Use the OpenBMC KVM console to access the server desktop remotely and have the Cluster Server management IP address. You do not need to connect a monitor or keyboard to the server.

1. Enter the OpenBMC management address in your browser to open the login page.
2. Enter your OpenBMC username `root` and password `Admin@1102` and click **Log in**. To change the interface language, use the **Language** drop-down list.
   ![OpenBMC login page](static/openbmc-login.png)

3. In the left sidebar, expand **Operations** and select **KVM**. The server screen appears on the right with the status as **Connected**.
   ![OpenBMC KVM console](static/openbmc-kvm.png)

4. In the KVM console, sign in to the Ubuntu desktop with the credentials provided for the server as username `ubuntu` and password `123`
   ![Ubuntu desktop in the KVM console](static/openbmc-kvm_01.png)

5. Click **Terminal** on the left side of the Ubuntu desktop.
6. Run `ip a` in the terminal.
7. Find the management interface (usually `enp1s0`) and note the IPv4 address after `inet`. If a VLAN subinterface such as `enp1s0.10` is also configured, choose the address your computer can reach.

   ![Management interface and IPv4 address](static/openbmc-kvm_02.png)

> **Note:** OpenBMC, Ubuntu, and Cluster Server use separate accounts. Change the default passwords for all systems promptly after initial deployment.

To check connectivity, run `ping <Cluster Server IP>` on your computer. Replace `<Cluster Server IP>` with the address you noted above.

### Logging In to Cluster Server

**Access addresses**

Use the appropriate URL for your deployment:

- **HTTP:** `http://<Cluster Server IP>:8080`. The default port is `8080`.
- **HTTPS:** If HTTPS is enabled, open `https://<Cluster Server IP>:443`. Your browser may display a warning if the server uses a self-signed certificate.
- **On the server:** If you are using a browser on the server itself, open `http://127.0.0.1:8080`.

**Default login credentials**

- **Username:** `admin`
- **Password:** `admin123`

If your administrator changed the port or default account during deployment, use the address and credentials provided by your administrator.

Enter your username and password and click **Login**.

![Cluster Server login page](static/bmc-login-en.png)

- Select **Remember Me** to stay signed in.
- Click the eye icon to show or hide the password you entered.
- Use **EN / 中文** in the upper-right corner to switch languages. Use the button next to the language selector to switch between light and dark modes.

Change your initial password promptly after your first login. See [Personal Information and Account Security](#personal-information-and-account-security).

If you forget your password, ask another administrator to reset it in **User Management**. Do not include actual passwords in screenshots, support tickets, or documentation.

### Navigating the Interface

After you log in, the home page opens.

![Home page and navigation](static/bmc-home-en.png)

**Main navigation and controls**

- Select a module in the left sidebar. Expand **Device Management**, **Network Management**, **Model Deployment**, **Batch Processing**, or **Log Management** to see its pages.
- Use the search box at the top to find menu items, not devices.
- Click the bell icon to open **Alert Management**.
- Collapse or expand the sidebar to adjust its width.
- At the bottom of the sidebar, you can switch languages, change the theme, open your profile, or log out.

## Home

The Home page shows cluster status, information about the management server, and shortcuts to frequently used features.

The three buttons next to the page title control the management server:

![Cluster Terminal, Cluster Desktop, and Power buttons](static/bmc-home-actions-en.png)

- **Cluster Terminal:** Open a shell on the management server, not an SSH session on a compute device.
- **Cluster Desktop:** Open the management server's remote desktop.
- **Power:** Before using the power controls, check how the action will affect users and running tasks.

### Status Summary

The four cards at the top of the page show the following counts:

![Home page status cards](static/bmc-home-stats-en.png)

- **Device Status:** Online devices / total devices.
- **Active Alerts:** Active alerts / total alerts recorded.
- **Upgrade Tasks:** Completed firmware upgrades / total upgrade tasks.
- **Script Tasks:** Completed script tasks / total script tasks.

### Basic Information

![Basic Information and Network Interfaces](static/bmc-home-basicinfo-en.png)

This panel shows the management server's model, software version, serial number, and installation location. Network Interfaces lists the addresses and gateways for each interface.

- **Installation location:** Click the edit icon next to the location and enter the new location. Click **Save** to apply the change or **Cancel** to discard it.
- **Network settings:** Click **Configure** next to the interface you want to update.

> **Note:** Changing the management IP address may disconnect your browser. Before saving, make sure you have another way to access the management server.

### Quick Access

![Quick Access shortcuts](static/bmc-home-shortcuts-en.png)

By default, **Quick Access** includes [Device Management](#device-management), [Firmware Upgrade](#firmware-upgrade), [Network Management](#network-management), [Script Management](#script-management), and [User Management](#user-management). You can click any shortcut to open the corresponding page.

To customize the panel, click **Edit Shortcuts** in the upper-right corner and select the shortcuts to display. Click **Save** to apply your changes or **Cancel** to discard them.

![Edit Shortcuts dialog](static/bmc-home-shortcuts-1-en.png)

### Cooling, Server Load, Alerts, and Firmware Upgrade

**Cooling Configuration**

![Fan speeds](static/bmc-home-cooling-en.png)

Each fan's speed is shown in revolutions per minute (RPM) and as a percentage of its rated speed.

**Server Load**

![Server Load chart and time ranges](static/bmc-home-load-en.png)

Select **CPU**, **AI**, or **Network** to switch metrics. Select **6H**, **24H**, **7D**, or **30D** to change the time range.

**Alert List**

![Alert List](static/bmc-home-alerts-en.png)

Review active alerts. Click **View More** to open [Alert Management](#alert-management).

**Firmware Upgrade**

![Firmware Upgrade](static/bmc-home-upgrade-en.png)

Review the upgrade queue and history. Click **View More** to open [Firmware Upgrade](#firmware-upgrade).

To view metrics for a single device, open [Device Monitoring](#device-monitoring) and select the device.

## Device Management

Use Device Management to check device status, monitor performance, and configure how Cluster Server connects to each device.

- **[Device List](#device-list):** Check device status, manage power, and open the console, system monitor, or remote desktop.
- **[Device Monitor](#device-monitoring):** Compare performance metrics across multiple devices.
- **[Device Binding](#device-binding):** Configure management IP addresses, SSH settings, and communication interfaces.

### Device List

![Device List](static/bmc-devices-en.png)

- **① Summary cards:** Check how many devices are online or offline. Select a card to filter the list by status.
- **② Device list:** Review device names, connection status, network details, hardware specifications, resource usage, and power status. **Power Status** is read-only. Use the controls in the target device's row to:
  - Manage power from the [power menu](#power-menu-options).
  - Open the [device console](#device-console) using the terminal icon.
  - [Monitor a single device](#monitoring-a-single-device) using the system monitor icon.
  - Open the [remote desktop](#remote-desktop-kvm) by clicking **KVM**.
- **③ Search and pagination:** Enter a device name to filter the list. Click **Reset** to clear the filters. Use the page controls to change pages or adjust the number of devices per page.

#### Power Menu Options

> **Warning:** Before changing a device's power state, make sure it isn't running any tasks that must not be interrupted.

- **Power on / Power off:** Switch the hardware power supply on or off. Cutting power stops the device immediately.
- **Start / Shut down:** Ask the BMC to start the system or shut it down normally without directly cutting power.
- **Reset / Force restart:** Reset performs a hardware reset. A forced restart may cycle power. Use it when the device is unresponsive.
- **Software restart:** Restart the operating system without cycling power.
- **Flash mode:** Prepare the device for firmware flashing. This interrupts running services. Follow the firmware flashing procedure to continue.

A success message confirms that the command was sent. Check the device list or monitor to verify the resulting state.

#### Device Console

In **Device List**, click the terminal icon in the device's row.

![Device console](static/bmc-console-en.png)

- **File manager:** Browse and manage files on the device in the left pane.
- **Terminal:** In the right pane, select SSH, Serial, or ADB to connect to the device.
- **Status bar:** Check the connection and current device metrics at the bottom of the page.

> **Warning:** Restarting the device from the upper-right corner interrupts the current session. Before leaving the console, make sure all foreground tasks have finished.

#### Monitoring a Single Device

In the **Action** column, click the **System Monitor** icon to open the device's monitoring page.

![System Monitor for a single device](static/bmc-system-monitor-en.png)

- **Charts:** The left pane shows temperature, CPU and memory usage, network upload and download speeds, disk usage, disk read and write speeds, and AI usage.
- **Device information:** The right pane shows hardware specifications, network details, and the last update time. The status bar at the bottom shows the connection status and current readings.
- **Time range:** By default, all charts show the last 24 hours. Set the start and end times in the upper-right corner to update all charts together.

#### Remote Desktop (KVM)

Before connecting, make sure the device is running the appropriate VNC or RDP service. In **Device List**, click **KVM** in the device's row.

![Remote desktop settings](static/bmc-kvm-settings-en.png)

Open the settings panel in the upper-right corner. Select VNC or RDP and enter the port and credentials for the service running on the device. Cluster Server proxies RDP connections.

### Device Monitoring

Open **Device Monitor** to compare performance across devices over the same time period.

![Device Monitor](static/bmc-device-monitor-en.png)

- **Device filter:** Select the devices to compare. If you leave the selection empty, the charts show all devices. Select fewer devices if the lines overlap.
- **Time range:** Choose a preset from 15 minutes to 7 days, or set the start and end times. All charts share the same time range. If the end time is close to the current time, the time window moves forward automatically.

The charts show AI usage, CPU usage, memory usage, temperature, download speed, upload speed, disk read speed, disk write speed, and disk usage, from top to bottom. A gap in a line means no samples were recorded for that period, not that usage was zero.

### Device Binding

> **Note:** Only users with the administrator role can access this page.

Use **Device Binding** to manage ADB serials, Fastboot ports, and serial port paths, as well as the management IP and SSH settings Cluster Server uses to connect to each device. Changes can affect terminal access, firmware flashing, and monitoring.

![Device Binding](static/bmc-device-binding-en.png)

> **Important:** If the page displays the YAML binding mode warning, Cluster Server reads bindings from the YAML file. Changes you make on this page have no effect.

- **Batch Bind Real IP:** Set each selected device's management IP to the device's reported IP address.
- **Batch Unbind:** Select the device rows you want to unbind, then click **Batch Unbind**. This clears the selected devices’ management IP and SSH settings. You cannot unbind an individual device from its row.
- **Device list:** Use **Device Name** and **Device Index** to identify the target device and review its management IP, SSH status, and port bindings. To edit its bindings, click **Edit** in that row’s **Actions** column.

#### Editing Port Bindings

Click **Edit** in the target device's row to open the port binding dialog.

![Device binding edit dialog](static/bmc-device-binding-dialog-en.png)

- **Management IP:** The IP address Cluster Server uses to reach the device over the network.
  - Click **Restore board IP** to fill in the device's current IPv4 address. Click **Save** to keep the change.
- **SSH port:** The default is 22. Valid ports range from 1 to 65535.
- **SSH username:** The default is `root`.
- **SSH password:** Leave this field blank to keep the existing password. Click the eye icon to show or hide the password you entered.
  - Changing the password stored by Cluster Server does not change the device's operating system password.
  - When ADB is unavailable, Cluster Server uses the management IP and SSH settings to deploy and start `spacemit_agent` over SSH.
- **Device Name / Device Index:** Use these read-only fields to verify the target device.
- **ADB Serial / Fastboot Port / Serial Port:** Click **×** to clear a field. Leave it blank to remove the binding when you save.
- **Save:** Check the management IP and connection settings before saving. In database binding mode, changes take effect immediately. Incorrect settings may prevent Cluster Server from connecting to the device.

## Network Management

This section explains how to check switch ports, configure network settings on individual devices, and synchronize clocks across the cluster.

- **[Switch Management](#switch-management):** Check port status and link speeds, upload configuration files, and apply configurations to the switch.
- **[Module Network](#module-network-management):** View and change each device's network interface and IP settings.
- **[Time Sync](#time-synchronization):** Configure the Cluster Server NTP service, set the BMC time source, and synchronize device clocks.

### Switch Management

Use the **Switch Management** tab to check port status and link speeds. Use **Configuration Management** to manage configuration files and apply them to the switch.

**Switch ports**

![Switch ports](static/bmc-switch-ports-en.png)

Each port card shows the connection status and negotiated link speed. In this example, the ports include `gi1-gi48` and `te1-te4`. Green indicates a connected port, and gray indicates a disconnected port. The last update time appears in the upper-right corner.

**Configuration Management**

![Switch configuration management](static/bmc-switch-config-en.png)

- **① Toolbar**
  - **Export Current Config:** Download a copy of the current configuration. The exported file includes command echoes and prompts. Remove them before importing the file.
  - **Import Config:** Upload a configuration file for storage. Importing the file does not apply it to the switch.
- **② Configuration files:** Check the name, filename, and size to identify the file you want to use.
- **③ Actions:** Each file has the following options:
  - **View:** Preview the file as text.
  - **Execute:** Open the preview dialog and check the filename and command count. To run the remaining commands even if one fails, select **Continue after a failed line**.

    > **Warning:** Applying a configuration may interrupt network connectivity. Cluster Server does not automatically back up the current configuration or provide a rollback option. Export and back up the current configuration before proceeding.

    After reviewing the commands, click **Execute** in the dialog to apply the configuration to the switch.

    ![Switch configuration preview](static/bmc-switch-preview-dialog-en.png)

  - **Download:** Download a saved configuration file.
  - **Delete:** Delete the saved file. This does not undo changes already applied to the switch.

### Module Network Management

Use **Module Network** to view and change network settings on **individual devices**, not on the management server.

![Module network settings](static/bmc-module-network-en.png)

- **① Toolbar:** Filter devices by interface (for example, `enP4p1s0`) or enter a keyword in the search box. Click **Export** to save the current overview as a CSV file or **Refresh** to reload it.
- **② Device list:** Review each device's IP address, gateway, DNS servers, and MAC address. To switch interfaces, use the drop-down list in the **Interface** column.
- **③ Configure:** Click **Configure** in the device's row. The dialog shows the selected interface as a read-only field.

**Network configuration dialog**

When you click **Configure**, Cluster Server retrieves the device's current settings. If the request fails, the dialog retains the values from the list. Check the device name in the title before making changes. The dialog opens in static IP mode by default.

![Static IP settings](static/bmc-module-network-dialog-static-en.png)

- **① Interface:** Shows the interface selected in the device list. You cannot change it here.
- **② DHCP (Auto):** Leave this checkbox cleared to enter a static IP address.
- **③ Static IP settings:** Fields marked with `*` are required. Enter the IP address, subnet mask, and gateway. **Gateway Metric** is optional and accepts values from 1 to 9999. Lower values take priority.
- **④ DNS Server:** Required. Separate multiple addresses with commas, for example, `10.0.26.18,10.0.26.19`.
- **⑤ MAC Address:** Optional. Enter an address manually, select **Use Real MAC Address** to use the device's hardware address, or click **Generate** for a random address. The device keeps its current address until you save.

Select **DHCP (Auto)** (②) to have a DHCP server assign the IP address.

![DHCP settings](static/bmc-module-network-dialog-dhcp-en.png)

- **① Interface:** Shows the selected interface and remains read-only.
- **② DHCP (Auto):** Selecting this option hides the IP address, subnet mask, gateway, gateway metric, and DNS server fields.
- **③ MAC Address:** This is the only address field you can edit in DHCP mode. The same options apply as in static IP mode.

**Save:** Send the configuration to the device. The connection may drop briefly. If the request times out, check whether the device is online before submitting again.

**Cancel:** Discard your changes without modifying the device.

### Time Synchronization

Use **Time Sync** to configure the Cluster Server NTP service, set the BMC time source, and synchronize device clocks.

> **Note:** Changing the server time affects log timestamps, certificate validation, and task ordering.

![Time synchronization](static/bmc-time-sync-en.png)

- **① Cluster Clock Source (Embedded NTP):** Use Cluster Server as the common time source for the cluster.
  - **Enable NTP Service:** Allow Cluster Server to provide time to NTP clients.
  - **Port:** Clients connect on port 123 by default. You normally do not need to change it.
  - **Listen Interface:** This read-only field identifies the interface that serves NTP requests.
  - **Time Source IP:** Enter the NTP server address that devices should use. If you leave this field blank, Cluster Server automatically detects its network interface's IP address.
  - **Scheduled Calibration:** Enable this option to synchronize online devices at the interval specified in **Calibration Interval**, in minutes.
  - **Save Config:** Apply your changes.
- **② BMC Time Synchronization**
  - **SpacemiT Cluster Time Source IP:** Enter the NTP server address for the BMC. The default is `192.168.1.50`.
  - **Sync BMC Time:** Send the specified time source address to the BMC.
- **③ Device Sync Status**

  > **Warning:** If you select no devices, **Sync Now** and **Apply Time Source** affect **all online devices**.

  - **Select devices:** To limit the operation to specific devices, select them first.
  - **Refresh Status:** Retrieve the current status without changing any settings.
  - **Sync Now:** Synchronize the selected devices once without changing their time source settings.
  - **Apply Time Source:** Send the NTP settings shown under **Configured NTP** to the selected devices.
  - **Device list:** Check each device's name, clock, configured NTP servers, current time source, synchronization status, and result.

The upper-right corner shows the server time, time zone, and NTP service status. Click **Stop Service** to stop providing time to clients. The button then changes to **Start Service**. Click **Refresh** to update the displayed status.

## Firmware Upgrade

Use the **Firmware Upgrade** page to manage firmware images, create upgrade tasks for one or more devices, and track upgrade progress and history.

> **Warning:** A firmware upgrade may erase the operating system and user data on the target devices and interrupt active Portal sessions. Before upgrading, back up important data, verify that the firmware is compatible with each target device, check whether anyone is using the devices, and confirm the maintenance window.

![Firmware Upgrade page showing the upgrade queue and history](static/bmc-firmware-en.png)

- **① Actions:** Use the two buttons in the upper-right corner to manage images and create tasks.
  - **[Manage Firmware](#manage-firmware):** Upload or delete firmware images.
  - **[Create Task](#create-task):** Select a firmware image and target devices, then specify how many times to retry a failed upgrade.
- **② Upgrade Queue:** Track pending and running tasks and check their progress.
  - **Stop** appears for running tasks. **Cancel** appears for pending tasks.
- **③ History:** Review completed, failed, and canceled upgrades.
  - **Reflash** creates a new upgrade task for the same device using the same firmware image.
  - **Delete** removes only the history entry. It does not uninstall or roll back the firmware on the device.

To investigate a failed upgrade, find the task in **History** and click **View Details** in the **Log** column to collect the task messages and execution log.

### Manage Firmware

Click **Manage Firmware** in the upper-right corner of the **Firmware Upgrade** page.

![Manage Firmware dialog showing the upload area and current firmware](static/bmc-firmware-manage-dialog-en.png)

- **① Upload area:** Click **Select File** or drag a `.tar.gz` or `.zip` firmware package into the upload area. Check the filename and file size before confirming the upload.
- **② Current Firmware:** Review the images stored on the server. To remove an image, click the trash icon next to it. You cannot delete an image while it is being uploaded or extracted.

### Create Task

Click **Create Task** in the upper-right corner of the **Firmware Upgrade** page to select the firmware and target devices and set the retry count.

![Create Task dialog showing firmware selection, target devices, and retry settings](static/bmc-firmware-create-dialog-en.png)

- **① Select Upgrade Firmware:** Choose a firmware image from the drop-down list.
- **② Select Upgrade Device:** Select at least one device in **Available Device(s)** on the left. Click the right arrow to move the devices to **Selected Device(s)** on the right.
  - You can search both lists, select all devices, invert the selection, or remove devices from the selection.
  - Before submitting the task, check the device names and the total number of devices in **Selected Device(s)**.
- **③ Retry on Failure:** Enter the number of times to retry a failed upgrade (0–99). Set the value to 0 to disable retries.

After verifying the firmware image and target devices, click **Confirm** to create the task. Track its progress in **Upgrade Queue**.

## Model Deployment and Inference

This section explains how to deploy models, start an inference service on a target device, and verify that the model responds to prompts.

- **[Model Deployment](#model-deployment):** Manage model packages on Cluster Server. You can either transfer models to individual devices or share them over NFS.
- **[Model Inference](#model-inference):** Run `llama-server` on a device and test the model through the chat interface.

### Model Deployment

The **Model Deployment** page has three tabs:

- On the [Model Deployment tab](#model-deployment-tab), upload and manage model files on the server and configure model startup parameters.
- **[Model Push](#model-push):** Copy model files to local storage on the target devices.
- **[Shared Mount](#shared-mount):** Share model files over NFS so devices can read them directly without a local copy.

#### Model Deployment Tab

![Model Deployment tab showing the upload controls and model list](static/bmc-model-deploy-list-en.png)

- **① Upload Model / Refresh:** Click **Upload Model** and choose **Upload Package** for a local file or **Upload from Network** for a download. Click **Refresh** to reload the model list.
  - To download a model, select **Upload from Network**. The following dialog opens:

    ![Download Model from Network dialog](static/bmc-model-download-dialog-en.png)

    - **Model Download URL:** Enter the HTTP or HTTPS link to the model package.
    - **Save Filename:** Enter a filename ending in `.tar.gz`, `.tgz`, or `.zip`.
    - **Start Download:** Click to start the download and track its progress, speed, and file size. To stop the download, click **Cancel Download**.
    - Once the download finishes, Cluster Server extracts the package into a separate directory and adds the model to the list. Do not submit the same file again while the download or extraction is in progress.
- **② Model list:** Each row shows the model filename, size, modification time, source, MD5 checksum, and available actions.
  - **MD5:** Click **Calculate** to generate the file's checksum. You can then copy it.
  - **Bind Config / Edit Config:** Click **Bind Config** to set startup parameters for a model. If the model already has a configuration, click **Edit Config** to open the following dialog:

    ![Edit Startup Config dialog](static/bmc-model-yaml-dialog-en.png)

    - **YAML Config Content:** Edit startup parameters such as the model path, context length, thread count, and port.
    - **Syntax check:** You cannot save a configuration with YAML syntax errors. Passing the check means the syntax is valid, not that the settings are suitable for the device.
    - **OK:** Save the configuration for use when you push the model or start the inference service.
  - **Push to Device:** Open the **Model Push** tab. This does not start the transfer.
  - **Delete:** Remove the model file from the server. This does not stop processes already running on the devices.

#### Model Push

![Model Push tab showing the model selector and device list](static/bmc-model-push-en.png)

- **① Refresh Devices:** Update the online status of each device.
- **② Select model to push:** Choose the model from the drop-down list.
- **③ Select devices:** Select the target devices. Only online devices are available for selection. The **Installed Models** column lists the models already on each device.

> **Warning:** Clicking the **×** on an installed model's tag deletes the model file from that device.

Before starting the transfer, make sure the model is compatible with each target device and that each device has enough free space. Check the device count on the **Push to Selected** button, then click it to start the transfer. Cluster Server extracts the package to `/opt/models/<package-name>/` on each device.

#### Shared Mount

With NFS, devices have read-only access to model files on Cluster Server. You do not need to push a copy to each device.

![Shared Mount tab showing the NFS service, model packages, and device mounts](static/bmc-model-share-en.png)

- **① Shared Service:** Check the **NFS Export** status and make sure the target device's IP address is within the allowed subnet.
  - To set up the export or change the allowed subnet, click **Configure Export** or **Edit Subnet** to open the following dialog:

    ![Configure NFS Export dialog](static/bmc-model-share-export-dialog-en.png)

    - **Allowed Device Network (CIDR):** Enter the subnet allowed to mount the shared directory in CIDR notation. You cannot use `0.0.0.0/0`.
    - **Confirm Export:** Verify the subnet, then click **Confirm Export** to apply the settings.

  > **Warning:** Changing the subnet may interrupt inference tasks that use shared models. Clicking **Unexport** stops sharing the directory.

- **② Sharable Model Packages:** Find the model package and click **Prepare for Sharing** to extract it to the shared directory. For a package that is already prepared, the button is labeled **Re-extract**.
- **③ Device Mount:** Select the target devices and click **Mount**. Check **Mount Status** for each device. If a mount fails, check the **Notes** column for details.

Once the directory is mounted, open [Model Inference](#model-inference). In **Inference Settings**, set **Model Source** to **Cluster Shared Model**.

### Model Inference

Start `llama-server` on the target device, then send a chat message to check that the model responds.

![Model Inference chat interface](static/bmc-model-inference-en.png)

- **Device and service status:** The label at the top shows the selected device and whether the service is running, for example, `sub0-0 · Not Running`.
- **New Chat:** Clear the current conversation without stopping the inference service.
- **Inference Settings:** Click **Inference Settings** to open the panel on the right.

  ![Inference Settings panel](static/bmc-inference-settings-en.png)

  - **Device:** Select the device that will run the inference service.
  - **Model Source:** Select **Device Local Model** if you pushed the model to the device. Select **Cluster Shared Model** if the device has mounted the shared directory over NFS.
  - **Model Filename:** Select the model file to load.
  - **Extra Args (optional):** Enter any additional arguments for `llama-server`. Refer to the configuration supplied with the model for the appropriate values.
  - **Start / Stop:** Start or stop `llama-server`. **Start** is disabled while the service is running. **Stop** is disabled when the service is not running.
  - **Check Status / View Logs:** Click **Check Status** to check the service without starting it. To view startup logs, select a device first, then click **View Logs**.
- **Message input:** Press **Enter** to send a message or **Shift+Enter** to insert a line break. Use the image button on the left to attach images, up to the limit shown in the interface.
- **Send / Stop Generation:** You can send a message when the service is running and the input is valid. While the model generates a response, **Stop Generation** replaces **Send**. It stops only the current request, not the inference service.

If the service is not running, **Send** is disabled. The page prompts you to select a device in **Inference Settings** and start `llama-server`.

## Batch Processing and File Sharing

This section explains how to run scripts, transfer files, and read or write device identifiers across multiple devices. It also covers how to share files from Cluster Server over NFS.

- **[Script Management](#script-management):** Manage the script library and run scripts directly on selected devices.
- **[Script Jobs](#script-jobs):** Create background tasks, track their progress, and review past runs.
- **[Bulk Upload](#bulk-upload):** Copy local files to multiple devices.
- **[Bulk Writing](#bulk-writing):** Write values to device identifier fields on multiple devices.
- **[Bulk Reading](#bulk-reading):** Read device identifier fields from multiple devices and export the results as a CSV file.
- **[NFS Share](#nfs-share):** Manage shared files on the server and mount the shared directory on devices.

### Script Management

Use the library at the top of the page to manage scripts. In the lower panel, select the devices on which to run a script.

![Script library, Script Run panel, and execution results](static/bmc-scripts-en.png)

- **① Script library:** Each row shows the script name, description, and available actions.
  - **Upload Script:** Click **Upload Script**, enter a name, select a script file, and click **OK**.

    ![Upload Script dialog](static/bmc-script-upload-dialog-en.png)

    - The script name is required and can contain up to 100 characters. The optional description can contain up to 255 characters.
    - Choose a `.sh` or `.bash` file.
    - If a script with the same name already exists, Cluster Server asks you to confirm before overwriting it.
  - **Search:** Filter the library by script name.
  - **Load:** Open the script in the **Script Run** panel without running it.
  - **Edit:** Change the script in the dialog, then click **OK** to overwrite the copy in the library.

    ![Edit Script dialog](static/bmc-script-edit-dialog-en.png)

  - **Delete:** Remove the script from the library, which does not undo any actions it has already performed.
- **② Script Run:** You can edit the script before running it. Changes made in this panel do not affect the copy in the library.
  - **Select Devices (Multiple):** Choose the target devices. Click **Select All** to select all devices or **Clear** to clear the selection.
  - **Timeout (seconds):** Set how long to wait for the script to finish. The default is 60 seconds and the maximum is 86,400 seconds.
  - **Run Script:** Check the script and the selected devices, then click **Run Script**.
- **③ Execution Result:** Check the status, output, and any errors for each device.

### Script Jobs

Submit a script as a background task. Use **Task Queue** to track progress and **History** to review the results.

![Script Jobs page showing Create Task, Task Queue, and History](static/bmc-script-jobs-en.png)

- **① Create Task:** Click **Create Task**, complete the fields below, and click **Confirm**.

  ![Create Task dialog](static/bmc-script-create-task-dialog-en.png)

  - **Task Name:** Enter up to 64 characters. If you leave this field blank, Cluster Server uses the script name.
  - **Select Script:** Choose a script from the library. This field is required.
  - **Timeout (seconds):** Enter a time limit in seconds. This field is required. Enter `0` to disable the timeout.
  - **Select Devices:** Select at least one device under **Available Devices** on the left. Click the right arrow to move it to **Selected Devices** on the right. You can search both lists.
- **② Task Queue:** View pending and running tasks. **Stop** is available only for running tasks. Stopping a task does not undo commands that have already run.
- **③ History:** Review successful, failed, and stopped tasks. **Delete** removes only the history entry. Changes already made on the devices remain in effect.

Both **Task Queue** and **History** support the following actions.

- **Rerun:** Create and run a new task with the original settings. Execution starts from the beginning.
- **View:** Click **View** in the **Details** column to open **Message Detail**. Review the job summary and select a device to see its execution log.

![Message Detail panel showing the job summary and device execution log](static/bmc-script-job-detail-en.png)

### Bulk Upload

Use **Bulk Upload** to copy local files to a specified directory on multiple devices.

![Bulk Upload page showing the destination, device selection, and file controls](static/bmc-batch-upload-en.png)

- **① Overview:** Check the number of selected devices, the file selection, and the destination path.
- **② Bulk Upload:** Enter the destination directory on the devices in **Remote Path**. To create the directory if it is missing, select **Create target directory if it does not exist**.
- **③ Device selection and file upload**
  - **Device Selection:** Click **+** on the **Device Selection** card to add a device. Click **×** on a device card to remove it from the selection. You can also use **Select All** or **Clear**.
  - **Select File:** Click the upload area and choose one or more local files.
  - **Start Upload:** Check the destination path, files, and target devices, then click **Start Upload**. Each device card shows the upload status for that device.
  - **Cancel Upload:** Stop the current transfer.

### Bulk Writing

> **Note:** Only users with the administrator role can access this page.

Use **Bulk Writing** to write device identifier fields on multiple devices. You can specify a storage area for each field.

> **Warning:** All selected devices receive the same values. Before writing, check each target device against the approved list. Never assign an identifier unique to one device to multiple devices.

![Bulk Writing page showing the fields, storage areas, values, and device list](static/bmc-batch-flash-en.png)

- **① Overview:** Check the number of selected devices, the number of fields to write, and the current status.
- **② Bulk Writing:** Check the field, storage area, and value in each row. Click **Add Field** to add a row or **×** at the end of a row to remove it.
- **③ Device Selection:** Select devices individually or click **Select All**. Check the selected device count in the upper-left corner of the list.

After checking the fields, values, and target devices, scroll to the bottom of the list and click **Start Writing** in the lower-right corner. Check the **Status** column for each device's progress.

![Start Writing button below the device list](static/bmc-batch-flash-action-en.png)

### Bulk Reading

> **Note:** Only users with the administrator role can access this page.

Use **Bulk Reading** to read the same device identifier field from multiple devices and export the results as a CSV file.

![Bulk Reading page showing the field selector and device list](static/bmc-batch-read-en.png)

- **① Overview:** Check the number of selected devices, the selected field, and the overall status as the operation progresses.
- **② Bulk Reading:** Select the field to read, such as `product_name` (board number).
- **③ Device list:** Select the devices to read from or click **Select All**.

Check the field and target devices, then scroll to the bottom of the list and click **Start Reading** in the lower-right corner.

![Start Reading button below the device list](static/bmc-batch-read-action-en.png)

When the operation finishes, match each device name to its field value and status. Once results are available, click **Export CSV** to save them.

### NFS Share

Devices have read-only access to files in the server's shared directory over NFS.

![NFS Share page showing file sharing, shared files, and device mounts](static/bmc-file-share-en.png)

- **① File Sharing:** Check the server IP address, shared directory, device mount point, allowed network, and export status. Click **Refresh** to update the status.
- **② Shared Files:** Click **Upload File** to copy a local file to the shared directory. An existing file with the same name may be overwritten.
  - You can download or delete files from the list. Before confirming a deletion, check whether any devices or tasks are reading the file. Deleting it may interrupt those tasks.
- **③ Device Mounts:** Select the target devices and click **Mount Selected Devices** or **Unmount Selected Devices**. You can also use the controls in a single device's row. Check **Mount Status** for each device afterward.

## Thermal Management

Use the **Thermal Management** page to monitor fan speeds and device temperatures or set a target speed for all fans.

![Thermal Management showing fan controls, current fan speeds, and device temperature trends](static/bmc-fan-control-en.png)

- **① Fan Speed Control:** Use the **Manual Mode** switch to select automatic or manual fan control.
  - **Automatic control:** Turn off **Manual Mode** to let the BMC regulate fan speeds automatically using PID control. The **Target Speed** slider is disabled in this mode.
  - **Manual control:** Turn on **Manual Mode** and drag the **Target Speed** slider to set the fan speed. Release the slider, review the target speed in the confirmation dialog, and confirm the change. The setting applies to all fans.
- **② Current Speed:** Each card shows the fan number, actual speed in revolutions per minute (RPM), and speed as a percentage of the rated speed.
- **③ Temperature Trends for All Devices:** Select the start and end times in the upper-right corner of the chart to compare device temperatures over the selected period.

## Alert Management

Use **Alert Management** to review active and resolved alerts, filter alert records, and configure device thresholds and Webhook notifications.

**View Alerts**

![Alert Management: statistics, filters, and alert list](static/bmc-alert-management-en.png)

- **① Summary cards:** **Active Alerts** and **Resolved Alerts** count alerts by status. **Warning Alerts** and **Critical Alerts** count them by severity. An alert can be critical and resolved, as shown for the offline-device alerts in the example.
- **② Filter alerts:** Filter by device name, status, severity, or metric, then click **Search**. To find alerts that have not cleared, select the active status. Click **Reset** to clear the filters.
- **③ Alert list:** Find a record by device and metric. Compare **Threshold** with **Alert Value**, and check **Message** for details. For a resolved alert, compare **Triggered At** and **Resolved At** to see how long it lasted.
  - **Delete:** Removes the alert record only. It does not fix the underlying fault.

**Configure Alerts**

Scroll down to **Alert Configuration** to set device thresholds and Webhook notifications.

![Alert Configuration: device thresholds and Webhook settings](static/bmc-alert-config-en.png)

- **④ Device alerts:** Turn on **Enable Device Alerts**. Set the **Warning Threshold** and **Critical Threshold** for CPU Temperature, CPU Load, Memory Load, and Disk Usage.
- **⑤ Webhook notifications:** To send alerts to an external system, turn on **Enable Webhook** and enter the URL provided by the receiver.
  - **Timeout (seconds):** Set how long to wait for a response to each notification request.
  - **Enable Retry:** Turn this on to retry failed deliveries. Set **Max Retry Attempts** and **Initial Retry Delay (milliseconds)**. The initial delay is the wait before the first retry.
  - **Headers (JSON):** Enter additional headers required by the receiver, such as a source identifier or authentication information. Leave the existing value unchanged unless the receiver requires different headers.
- **⑥ Configuration actions:** The upper-right corner of **Alert Configuration** has these controls:
  - **Load Config:** Reload the saved configuration.
  - **Restore Default:** Reset the fields to their default values.
  - **Save:** Review the thresholds and notification settings, then save the current configuration.

## Log Management

Expand **Log Management** in the sidebar and choose the log that matches what you need to investigate.

- **[Service Log](#service-log):** Monitor live service output or search past entries.
- **[Device Log](#device-log):** Search a device's logs by keyword or download them.
- **[Device Operation Log](#device-operation-log):** Check who performed an operation, when it occurred, which device was involved, and whether it succeeded.

### Service Log

**View live logs**

![Live service log toolbar](static/bmc-service-log-en.png)

- **① Live:** View the latest service output.
- **② Filter and display controls:** Enter a search term in **Filter by keyword**, then click **Apply Filter**.
  - **Pause / Resume:** Pause or resume updates on the page. The server continues to record logs while the display is paused.
  - **Auto Scroll:** Select this option to follow the latest entry. Clear the checkbox to read earlier entries.
  - **Clear:** Clear the entries from the current view. Log files on the server remain intact.

**Search historical logs**

![Service log history toolbar](static/bmc-service-log-history-en.png)

- **① History:** View earlier service logs.
- **② Search and refresh:** Enter a keyword and click **Search**. Use the page controls to browse matching entries. Click **Refresh** to reload the logs.

**Export logs**

On the **Live** or **History** tab, click **Export Logs**. Select **Current Page Logs** or **All Logs**, then click **Export Logs** in the dialog to start the download.

![Export Service Logs dialog](static/bmc-log-export-dialog-en.png)

**Configure log rotation**

Log rotation limits how much disk space logs use by controlling file size and how long older files are kept. On the **History** tab, click **Log Rotation** to adjust these settings.

![Log Rotation dialog](static/bmc-log-rotation-dialog-en.png)

- **Max File Size (MB):** When the current file reaches this size, the service writes subsequent entries to a new file.
- **Retention Period (days) / Max Backups:** Set how long to keep older files and how many to retain. Lowering either limit may shorten the period covered by the available logs.
- **Compress:** Select **Yes** to compress older log files with gzip and save disk space.

Review the settings, then click **Save**.

### Device Log

![Device Log toolbar](static/bmc-device-log-en.png)

**Search and download:** Select a device from the drop-down list. To find specific entries, enter a keyword in **Filter by keyword** and click **Search**. To save the device logs locally, click **Download**.

### Device Operation Log

![Device Operation Log filters and column headings](static/bmc-operation-log-en.png)

- **① Filter records:** Filter by user, device, operation type, or status. To narrow the time range, set **Start Time** and **End Time**. Click **Search** to see the results or **Reset** to clear the filters.
- **② Review results:** Use **Operation Time**, **User**, and **Device Name** to find the record. Check **Operation** and **Status** to see what happened. If the operation failed, check **Error Message**. Scroll right if the column is out of view.

## User Management and Personal Information

This section explains how to manage platform accounts, update your profile, change your password, and upgrade SpacemiT Cluster.

- **[User Management](#user-management):** Find, create, and manage platform accounts.
- **[Personal Information and Account Security](#personal-information-and-account-security):** Update your profile, change your login password, and upgrade the management platform.

### User Management

> **Note:** Only users with the administrator role can access this page.

![User Management showing the search field, Add Account button, and Actions column](static/bmc-users-en.png)

**① Find an account**

Enter your search terms in **Search user** below the account list. Click **Reset** to clear the search. Before making changes, check the **Username**, **Nickname**, and **Email** to make sure you have the right account.

**② Add an account**

Click **Add Account** and fill in the following fields.

- **Username:** Required. Enter up to 8 characters.
- **Password:** Required. Use 8–15 characters. Include at least three of the four character types (uppercase letters, lowercase letters, numbers, and special characters). Avoid common weak passwords and passwords that contain the username.
- **Nickname and Email:** Both fields are optional. The nickname can contain up to 8 characters and the email address up to 128 characters.
- **Role:** Choose a role that gives the user access to the menus and actions they need.

Review the account details and role, then click **Confirm** to create the account.

**③ Manage existing accounts**

Find the account and choose an available option in the **Actions** column.

- **Edit:** Update the nickname or email address. The username is read-only. Administrators can also change the role.
- **Change Password:** Enter the new password twice to confirm it. The same password requirements apply as when you create an account.
- **Delete:** Once you delete an account, the user can no longer log in with it.

### Personal Information and Account Security

Click your avatar at the bottom of the left sidebar to open **Personal Info**. Here you can review your account details, update your profile, change your login password, and upgrade the platform.

![Personal Info and Account Security controls](static/bmc-profile-en.png)

- **① Edit personal information:** Click **Edit**, change your nickname or email address, then click **Save**. Click **Cancel** to discard your changes.
- **② Account Security:** Click **Change Password** to change your Cluster Server login password. The device's root and VNC passwords remain unchanged.
- **③ Online Upgrade:** Click **Open Upgrade** to update the SpacemiT Cluster management platform. To upgrade firmware on a compute device, see [Firmware Upgrade](#firmware-upgrade).

> **Note:** Only users with the administrator role can access **Online Upgrade**.

![Open Upgrade button in the Online Upgrade panel](static/bmc-profile-upgrade-en.png)

**Upgrade SpacemiT Cluster**

![Online Upgrade showing version information, package upload, upgrade status, and history](static/bmc-online-upgrade-en.png)

> **Note:** Keep the **Online Upgrade** page open throughout installation. In the version shown, the service restarts automatically. If your version prompts you to restart SpacemiT Cluster, follow the on-screen instructions.

- **Check the version and platform:** Under **Current Version**, check the installed version and **Platform**. Obtain a SpacemiT Cluster `.deb` package for that platform.
- **Upload the package and confirm the upgrade:** Click **Select File** or drag the `.deb` file into **Upload Package**. Cluster Server automatically uploads and verifies the package. Once verification succeeds, check the target version and follow the prompt to confirm the upgrade.
- **Check the result:** Click **Refresh Status** and check **Upgrade Status**. If the status is **Succeeded**, verify that **Current Version** matches the target version.
- **Review upgrade history:** Scroll to **Upgrade History** at the bottom of the page. If an upgrade failed, check the **Reason** column for that entry.

## Appendix A. FAQs and Troubleshooting

**Q1. What should I do if I can't log in to Cluster Server?**

- Check that the URL in your browser is the management address for Cluster Server.
- Check your username and password. If you still can't log in, ask your administrator to check your account status.

See [Logging In to Cluster Server](#logging-in-to-cluster-server).

**Q2. Why can't I find a device in Device List?**

Clear the filters and refresh the list. If the device still doesn't appear, check its network connection and binding settings.

See [Device List](#device-list) and [Device Binding](#device-binding).

**Q3. What should I check if I can't connect to a device over SSH or a serial port?**

First, make sure the device is online. Then check the connection method you are using.

- **SSH:** Verify the device's management IP address and SSH port.
- **Serial:** Verify the serial port address assigned to the device and check whether another session is using the port.

See [Device Binding](#device-binding) and [Device Console](#device-console).

**Q4. What should I do if a firmware upgrade appears to be stuck?**

- Find the device in **Upgrade Queue** and check the task's status and progress.
- If the upgrade failed, find the task in **History** and click **View Details** in the **Log** column. Review the log to identify the cause and verify that the firmware is compatible with the device before deciding whether to retry.

See [Firmware Upgrade](#firmware-upgrade).

**Q5. How do I reconnect to a device after changing its network settings?**

- Use another available management connection to log in to the device. Check the active network interface, IP address, and gateway.
- Check the link status of the switch port connected to the device.

See [Module Network Management](#module-network-management) and [Switch Management](#switch-management).

**Q6. Why is historical data missing from Device Monitor?**

Check the selected time range and whether the device was online during that period. If the data is still missing, ask your administrator to check the monitoring data collection service. A gap in the data does not mean resource usage was zero.

See [Device Monitoring](#device-monitoring).

**Q7. How do I investigate an alert that remains active?**

Compare **Alert Value** with **Threshold**, then review how the device's readings have changed since the alert was triggered. Deleting the alert record does not resolve the underlying problem.

See [Alert Management](#alert-management) and [Device Monitoring](#device-monitoring).

**Q8. Why can't a device read a file shared over NFS?**

- Check **Shared Files** to confirm that the file was uploaded.
- Verify that the server has exported the shared directory and that the device's IP address is within the allowed subnet.
- Under **Device Mounts**, confirm that the device has mounted the shared directory.

See [NFS Share](#nfs-share).

**Q9. Why can't I send a message on the Model Inference page?**

- Open **Inference Settings** and check the selected device, model source, and model filename.
- For a local model, verify that the model is installed on the device. For a shared model, verify that the device has mounted the shared directory.
- Click **Check Status** to see whether the inference service is running. If the service failed to start, click **View Logs** to investigate.

See [Model Deployment](#model-deployment) and [Model Inference](#model-inference).

## Appendix B. Routine Health Checks and Troubleshooting

### Checking Cluster Health

Follow these steps to identify offline devices, unusual readings, and unresolved alerts.

1. On the [Home](#home) page, check the total number of devices, how many are online, the number of active alerts, and which tasks are running. Record the time of the check.
2. In [Device List](#device-list), filter for offline devices and record their names.
3. In [Alert Management](#alert-management), filter for active alerts. For each alert, record the device name, the affected metric, and the time the alert was triggered.
4. In [Device Monitor](#device-monitoring), select the affected devices. Choose a time range that spans the period before and after each alert was triggered, then review the trends.
5. In [Log Management](#log-management), compare the service logs, device logs, and device operation logs for the same period. Record any unusual activity.

### Troubleshooting a Single Device

An online status means Cluster Server can detect the device. Individual services on the device may still be unavailable.

1. **Identify the device and the time of the problem.** In **Device List**, verify the device name and check whether the device is online. Record when the problem occurred.
2. **Check resource usage.** In **Device Monitor**, review CPU load, temperature, memory usage, and disk usage before and after the problem occurred. For slow transfers, also check network and disk throughput.
3. **Review recent operations.** In [Device Operation Log](#device-operation-log), filter by device and time. Look for restarts, upgrades, or network configuration changes shortly before the problem occurred. Compare the timestamps to identify events worth investigating.
4. **Look for errors.** In [Device Log](#device-log), select the same device and search by keyword. If several devices experienced problems at the same time, also check the [Service Log](#service-log).

**When reporting a problem**, include the device name, the time of the incident, the symptoms, and any relevant alerts and error messages. Before sharing screenshots or logs, redact passwords, tokens, sensitive IP addresses, and download links that contain authentication information.
