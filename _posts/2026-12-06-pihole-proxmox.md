---
title: HowTo | Install Pi-Hole on Proxmox as a LIX Container
date: 2026-12-06 12:12:00 -0400
categories: [Notes, HowTo]
tags: [notes, howto, proxmox, adblocking, pihole]  # TAG names should always be lowercase  
mermaid: true  
image: 
  path: /assets/img/pihole_promox/proxmox_pihole_thumbnail.png
---
We will be running Pi-Hole not on a full Virtual Machine but rather on a **LXC(Linux Container)**. <br>
So let's understand what is a LXC first? <br>
> LXC stands for Linux Containers. <br>
They share the same linux kernel being provided by Proxmox and then it just gather just enough to run your program without all the unncessary components that come along with a full Virtual Machine. <br>
Claude explanation: LXC (Linux Containers) is OS-level virtualization. Instead of emulating hardware and booting a whole separate operating system the way a VM does, a container runs as isolated processes on the host's own kernel. In Proxmox, that means every LXC shares the Proxmox host's Linux kernel.<br>
{: .prompt-info }


## Step 1. We need to download the LXC template first
Proxmox contains several different templates for its LXC containers, and we need to download one first in order to create our container. <br>
Below is a screenshot of where to access the download button on Proxmox VE.
![Template Download](/assets/img/pihole_promox/ct_template.png)
Just search `debian` <br>
![Debian Template](/assets/img/pihole_promox/debian_template.png)


## Step 2. Create a Debian LXC Container
Download the Debian 13 (Trixie) LXC template:
- Select your Proxmox node.
- Go to local → CT Templates.
- Click Templates.
- Download the latest Debian 13 standard template.

![Create CT](/assets/img/pihole_promox/create_ct.png)
Create CT

## Step 3. Configure the Container

Following our the settings I chose for my setup:

| Setting | Value |
| ------- | ----- |
| Hostname | pihole|
| Container ID | 110 |
|Password| `your choice`|
| CPU cores | 1 |
|RAM| 512MG|
|Disk| 4 GB|
|Network| Same Adapter as your home network|
|IPv4| Always Static and within home network's range|
| Gateway | your home router's address |

![Initial Setup](/assets/img/pihole_promox/container_setup.png)

**Final Setup**
![Final Setup](/assets/img/pihole_promox/final_container_setup.png)

## Step 4. Start the Container after Creating it
I found out the LXC does not start automatically and we need to press the `Start` button and then proceed to `Console` button. 
![Start Container](/assets/img/pihole_promox/start_the_container.png)
Login with the same credentials as your Proxmox VE environment.

### Upgrade all the Debian packages

```bash
apt update && apt upgrade -y
```
> Curl installation is needed in order to install Pi-Hole via console.
{: .prompt-info }

```bash
apt install curl
```

## Step 5. Install Pi-Hole on your Container Now
Official documentation on how to install it can be found [here](https://docs.pi-hole.net/main/basic-install/)

The command I used: <br>

```bash
curl -sSL https://install.pi-hole.net | bash
```
Follow the defaults for the most part. 

> Note the password that it give you after the install. 
{: .prompt-warning }

![Proxmox Install](/assets/img/pihole_promox/pihole-successful-install.png)

Once the installation is finished you can just proceed to the URL provided to access the interface. In my case it is `http://192.168.1.50/admin/login`

## Step 6. Add Blocklists and update Pi-Hole and setup upstream DNS
I have found out that you have to configure the block lists and there are several of them available online. Once you add a list on the web page here:
![List Page](/assets/img/pihole_promox/pi-hole-list-pages.jpeg)
You must push the update by: `pihole -g`.


