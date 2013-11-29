These notes were started following my experience of learning asterisk.
It seemed to take a long time before I could do anything.
What I was looking for was a more test driven approach.

## What is Asterisk

Asterisk is an open source PBX (Private Branch Exchange), that is a communication platform.
The core part of Asterisk is the Dial Plan.
The dial plan is a routing and control system for input and output channels.

## Setting Up a Development Environment

* Host Windows 7
* VM 1 - Asterisk01 Ubuntu 12.04 + GUI
* VM 2 - Asetrisk03 Ubuntu 12.04

## Starting with Asterisk

* Install Asterisk on Ubuntu
* Make automated calls using Call Files
* Make automated calls using amiOrignate.py

## Install Asterisk PBX

These notes are based on the book _Asterisk the Definitive Guide Edition 4_

* Record Hardware/Software Configuration
* Create a Virtual Machine
* Install unbuntu 12.04
* Install asterisk 11

### Initial Configuration

* Hardware
** Intel Core i5
** 6 GB Ram
** HDD - not SSD
* Guest OS - Windows 7 Ultimate
* VM - Virtual Box version 4.2.16 r86992

### Create Virtual Machine

* **Name and operating system**
 * Name: Asterisk03
 * Type: Linux
 * Version: Ubuntu (64 bit)
* **Memory Size**: 2048 MB
* **Hard drive** Create a virtual hard drive now
* **Hard drive file type** VDI
* **Storage on physical hard drive** Dynamically allocated
* **File location and size** <TODO> 25GB

* Set network to Bridged Adapter

### Install unbuntu 12.04

* Start VM Asterisk03
* Select start-up disk
** ubuntu-12.04.3-server=amd64.iso
* Following instructions in the book.

Install VM additions

* In Viirual Box
 * sudo apt-get install dkms
 * sudo apt-get install virtualbox-guest-additions

To use shared folders:

* sudo apt-get install virtualbox-ose-guest-utils

### Install Asterisk

Stop at:

```bash
$ sudo mkdir -p /etc/asterisk
$ sudo chown asteriskpbx:asteriskpbx /etc/asterisk
```

#### Start Asterisk

```bash
$ asterisk -c
```

The top line will read:

## Adding A New Module

* Install the new module using apt-get etc.
* Run make menuselect
* Run make install

## Asterisk Programming / APIs
Asterisk currently includes a total of eight interfaces:

1. The internal C language interfaces
1. The Dialplan scripting language(s)
1. The Asterisk Gateway Interface (AGI)
1. The Asterisk Manager Interface (AMI)
1. The External IVR interface / protocol
1. The Asterisk Command Line Interface (CLI)
1. The outgoing call file spool
1. The Asterisk configuration files

## The CLI - Command Line Interface

```text
channel originate SIP/111@localhost extension 1004@pbx_config
```

## The Dialplan

### Four Main Concepts

1. Contexts
1. Extensions
1. Priorities
1. Applications

```text
exten => <exten>,<priority>,<application>
    same => <priority>,<application>
    same => <priority>,<application>
```
Following this forma the priorty of the first line will always be 1:
```text
[<context>]
exten => <exten>,1,<application>
    same => <priority>,<application>
    same => <priority>,<application>
```

### Dial Plan 1.
```text
[inbound]
exten => <exten>,1,NoOp()
    same => n,Answer()
    same => n,Wait(5)
    same => n,HangUp()
```


### Dial() Application
```text
Dial(<devices>,<timeout>,<options>,<url>)
```

```text
[answerphone]
exten => _X.,1.NoOp()
    same => n,Wait(5)
    same => n,Answer()
    same => n,Wait()
    same => n,Hangup()
```
## Call Files

Call files are an easy way to generate calls in asterisk.

```ini
Channel: SIP/400@192.168.2.210
MaxRetries: 2
RetryTime: 20
WaitTime: 10
Context: incoming
Extension: 400
Priority: 1
Archive: yes
```

## The Dial Application

```text
    Dial(<device>,[timeout],[options],[url])
```

## AMI - Asterisk Management Interface

```text
$ telnet 127.0.0.1 5038
. . .
Asterisk Call Manager/1.3
Action: Login
Username: starpy
Secret: St4rpy

Response: Success
Message: Authentication accepted

Event: FullyBooted
Privilege: system,all
Status: Fully Booted
```
### OriginateAmi

```text
./amioriginate.py -u hello -p world -c cdrtest -e 111 -P 1 SIP/111@192.168.2.210
```

## Web Services

## .NET Integration

* The SYNSIP .Net API
 * http://www.synsip.eu/index.php?page=net-api-for-asterisk

## Callback

## Calendar Integration