![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

![logo](images/sherpa.wiki.png)<br>
![#c5f015](images/lime.png) sherpa: a mini-package-manager for QNAP NAS
============================================
[![Latest Release](https://img.shields.io/github/v/release/OneCDOnly/sherpa?logo=github&label=latest%20release&style=flat-square)](https://github.com/OneCDOnly/sherpa/releases/latest) ![Static Badge](https://img.shields.io/badge/release_status-beta-orange?logo=github&style=flat-square) ![Project Launch](https://img.shields.io/date/1494050732?logo=github&label=project%20launch&style=flat-square)

The world's first multi-action CLI package-manager!

It's [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software), and written entirely in [Bash 3.2](https://en.wikipedia.org/wiki/Bash_(Unix_shell)).

Package management via **sherpa** provides features like easy application backup, upgrading, service and daemon management, multi-threaded operation, self-checking and repair, and all operations may be automated via cron.

> [!IMPORTANT]
> This is a command-line package and service manager, it's in beta status, and packages have been known to break due to auto-upgrades going wrong. If you would like-to (and are able-to) help by diagnosing and providing logs, and don't mind things breaking from time-to-time, please use this package. If you're looking for complete stability and want a "set-and-forget" solution, it won't be found here just yet. <b>Do not</b> use <b>sherpa</b> in production environments, unless you're comfortable with the CLI and debugging bash and Python scripts, and/or can afford for applications to be out-of-order for extended periods of time.
>
> That said: the majority of development is now complete, and I'm currently working-on increasing stability during auto-package upgrades. So, <b>sherpa</b> will work beautifully on a fresh (or new) system, but can experience issues when individual application updates are released.
>
> Fair warning: this is an unusually large bash script. It runs painfully slow on NAS with ARMv5 CPUs and early ARMv7 CPUs (identified by <b>sherpa</b> as "a19" or "a31" in the title/version line). These NAS are all end-of-life, and no-longer supported by QNAP. Please consider upgrading to something newer and faster.

<b>[Click here for installable packages](Packages)</b>

The aim of this project is to support **all** current QNAP NAS models (and some not-so-current) and **all** QTS & QuTS hero versions from v4.0-onward. Please advise if you encounter any errors when running it on your NAS.
## ![#c5f015](images/lime.png) Installation
- [SSH](https://www.qnap.com/en/how-to/faq/article/how-do-i-access-my-qnap-nas-using-ssh) into your NAS, and install the QPKG manually at the command-prompt:
```
curl -skL https://tinyurl.com/get-sherpa > /share/Public/sherpa.qpkg;
sudo sh /share/Public/sherpa.qpkg;
```
## ![#c5f015](images/lime.png) Usage
- At the command-prompt, run:
```
sudo sherpa
```
... and follow the help from there.

If `sudo` is unavailable in your version of QTS, [SSH](https://www.qnap.com/en/how-to/faq/article/how-do-i-access-my-qnap-nas-using-ssh) into your NAS as the 'admin' user instead, and run:
```
sherpa
```
If you have suggestions, advice, comments or concerns, please either create a new [issue](https://github.com/OneCDOnly/sherpa/issues/new), or you are most welcome to start a new [discussion](https://github.com/OneCDOnly/sherpa/discussions/new/choose) topic.

This project is a community effort, and was built with combined feedback from many members of the [QNAP](https://forum.qnap.com/viewtopic.php?f=320&t=132373) community forum. Thank you to everyone who has contributed. 🤓
