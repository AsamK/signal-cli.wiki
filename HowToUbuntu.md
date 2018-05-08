# Getting up and running on Ubuntu/Debian

While the experienced developer will most likely delve into the source code and compile it, this is not necessary. For just using signal-cli, only a few steps are necessary. I will document them following what I did on Ubuntu 14.04 (but this should also work with little or no modification for other platforms).

## Prerequisites

* Java Runtime Environment installed (Ubuntu package "default-jre" or "default-jre-headless"; on Ubuntu 14.04 this installs the Java 8 Runtime Environment)
`sudo apt-get install default-jre`
* Java Runtime Environment configured with unlimited strength crypto (follow download links and instructions on [[StackOverflow|http://stackoverflow.com/a/6481658]])

## Installation
Unpack a release from [[https://github.com/AsamK/signal-cli/releases]], e.g. to `~/signal-cli`.

Open a command line and change to the subdirectory `bin` where the release has been unpacked into:

> cd ~/signal-cli/bin

## Set up an account

Note: In Signal/signal-cli the account is called "username", which is slightly misleading, since it is a phone number including the country code. The used phone number is required for one-time verification of the installation. In this example I will use two German cell phone numbers, thus they will start with +491515...

1. Register your phone number
Enter 

> ./signal-cli -u +4915151111111 register

on the command line. If all goes well, there is no reply. Execution takes a few seconds.
+491515111111 is thus the phone number that will be used by the signal-cli installation.

After a few seconds, you will receive an SMS on the cell phone with phone number +4915151111111 that contains the verification code (123-456 in this example):

> Your TextSecure verification code: **123-456**
> 25 Feb. 2017 10:52

2. Verify your phone number
Enter 

> ./signal-cli -u +4915151111111 verify **123-456**

on the command line. Again, no reply if all is fine.

## Send a first message from the command line
We assume that the receiver of the message has the phone number +4915152222222. Enter 

> ./signal-cli -u +4915151111111 send -m "My first message from the CLI" +4915152222222

on the command line. Again, no reply if all is fine.

Within a few seconds, the Signal App on the cell phone +4915152222222 will receive the message.

## Send a first reply to the command line
With the same setup, enter a message (e.g. "First reply to the CLI") on the cell phone +4915152222222.

Enter 

> ./signal-cli -u +4915151111111 receive

on the command line. This gets more output after a few seconds:

>Envelope from: +4915152222222 (device: 1)
>Timestamp: 1488016532387 (2017-02-25T09:55:32.387Z)
>Message timestamp: 1488016532387 (2017-02-25T09:55:32.387Z)
>Body: **First reply to the CLI**
>
>Envelope from: +4915152222222 (device: 1)
>Timestamp: 1488017026720 (2017-02-25T10:03:46.720Z)
>Got receipt.

The message is contained in the line starting with 
> Body: