---
title: HowTo | Install Pi-Hole on Proxmox
date: 2026-12-06 12:12:00 -0400
categories: [Notes, HowTo]
tags: [notes, howto, proxmox, adblocking, pihole]  # TAG names should always be lowercase  
mermaid: true  
image: 
  path: /assets/img/pihole_promox/proxmox_pihole_thumbnail.png
---

## Download the template first
In order to create your container you need to download a template first. <br>
Below is a screenshot of where to access the download button on Proxmox VE.
![Template Download](/assets/img/pihole_promox/ct_template.png)

**What is a proxmox LXC container?** <br>
LXC stands for Linux Containers. <br>


## Create a Debian LXC Container
Download the Debian 13 (Trixie) LXC template:
- Select your Proxmox node.
- Go to local → CT Templates.
- Click Templates.
- Download the latest Debian 13 standard template.

![Create CT](/assets/img/pihole_promox/create_ct.png)
Create CT

## Configure Your Container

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

## Start Your Container after Creating it
![Start Container](/assets/img/pihole_promox/start_the_container.png)
Login with the same credentials as your Proxmox VE environment.

Upgrade all packages and make sure the system is up to date before Pi-Hole installation.

```bash
apt update && apt upgrade -y
```
You need to install curl first then before proceeding to Pi-Hole install.

```bash
apt install curl
```

## Install Pi-Hole on your Container Now
Official documentation on how to install it can be found [here](https://docs.pi-hole.net/main/basic-install/)

The command I used: <br>

```bash
curl -sSL https://install.pi-hole.net | bash
```
Follow the defaults for the most part. 
Note the password that it give you after the install.
[insertscreenshots]

## Add Blocklists and update Pi-Hole and setup upstream DNS

> I couldn't setup the automatic DHCP for my ISP provided router. They have restricted the access.

