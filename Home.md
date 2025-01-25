# Tech Journal: Milestone Bare Metal 1 - ESXi Setup

## Overview
This journal details the steps taken to access and install ESXi 8.x on a physical server located in the Freeman data center. The goal is to establish a management virtual machine and deploy basic services such as networking, firewall, and virtual machines.

## Initial Setup
**Date:** [Insert Date]

1. **Accessing Server Console iKVM**
   - Logged into the iKVM interface using the provided credentials.
   - Observed the server's hardware status to ensure everything was functioning correctly before proceeding.

2. **Preparing the ESXi Installer**
   - Created a bootable USB stick with the ESXi 8.x installer using Rufus.
   - Verified the integrity of the USB stick by checking the filesystem for errors.

## Installation Steps
**Date:** [Insert Date]

1. **Booting to ESXi Installer USB Stick**
   - Restarted the server via iKVM.
   - Selected the USB boot option in the BIOS settings.

2. **Installing ESXi**
   - Followed on-screen prompts to begin the installation.
   - Selected the appropriate drive for installation and confirmed the decision.
   - Entered the required configuration settings, such as:
     - Hostname: esxi-server
     - Root password: [Set a secure password]

3. **Configuring the Management Network**
   - Assigned a static IP address to the management network.
     - IP Address: 10.0.17.100
     - Subnet Mask: 255.255.255.0
     - Default Gateway: [Insert Gateway IP]
   - Verified the network configuration and ensured connectivity by pinging the default gateway.

## Accessing ESXi Web Interface
**Date:** [Insert Date]

1. **Logging into the ESXi Web Interface**
   - Accessed the web interface using a browser with the URL: `https://10.0.17.100`
   - Logged in with root credentials.

2. **Removing the IPMI Interface Connection**
   - Navigated to the networking section and removed the IPMI interface to ensure there were no conflicts.

3. **Configuring Secondary Datastores**
   - Checked for any additional datastores available for use.
   - Configured and formatted the secondary datastore as needed.

## Virtual Network Creation
**Date:** [Insert Date]

1. **Creating a Virtual 480-WAN**
   - Set up a new virtual network named "480-WAN."
   - Configured the network settings according to the specifications provided in the lab instructions.

2. **Deploying the Cyber.local Gateway System (480-fw)**
   - Created a new virtual machine for the firewall.
   - Installed the necessary software and configured basic firewall rules.

3. **Deploying the 480-WAN Based Virtual Machine (xubuntu-wan)**
   - Launched a new virtual machine using the Xubuntu image.
   - Configured network settings to connect to the 480-WAN.

## Testing and Validation
**Date:** [Insert Date]

1. **Running Tracepath from xubuntu-wan**
   - Logged into the xubuntu-wan VM.
   - Executed `tracepath champlain.edu` to verify connectivity.
   - Captured results showing 4 hops and the final IP address.

2. **Verifying Network Connectivity**
   - Used `curl champlain.edu` to test HTTP connectivity from xubuntu-wan.

## Video Demonstration Preparation
**Date:** [Insert Date]

1. **Structured Walkthrough of Content**
   - Compiled all documentation and configuration steps into a coherent format for video demonstration.
   - Ensured clarity and professionalism in presentation by rehearsing key points.

2. **Recording the Video**
   - Recorded a walkthrough of the setup process, demonstrating each step and the final testing results.

## Conclusion
This tech journal captures the detailed steps taken to complete the ESXi installation and subsequent virtual machine deployment. The structured walkthrough and video demonstration will serve as evidence of the successful setup and configuration of the server environment.

---

### Additional Notes
- Ensure to keep backups of all configuration files and scripts used during the setup.
- Document any issues encountered during the installation and how they were resolved for future reference.