![logo](images/sherpa.wiki.png)

<p align="center"><i>The world's first multi-action CLI package-manager!</i></p>


## Description

A mini-package-manager for QNAP NAS. It's [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) and is written entirely in BASH.

Package management via **sherpa** provides extra features like easy application backup and upgrading, service and daemon management, self-checking and repair, and operations may be automated via cron.

<b>[Click here for available packages](https://github.com/OneCDOnly/sherpa/wiki/Packages)</b>

The aim of this project is to support **all** QNAP NAS models and **all** QTS & QuTS hero versions. Please advise if you encounter any errors when running it on your NAS.


## Requirements

- Any model QNAP NAS running QTS 4.0 or-later.


## Installation

1) [Click here to download the **sherpa** QPKG](https://github.com/OneCDOnly/sherpa/releases/download/v230227/sherpa_230227.qpkg).

2) Install the QPKG manually through your QTS App Center UI. This QPKG is not digitally signed, so you'll need to allow unsigned packages to be installed in your App Center before installing it. It can "sign" itself (and all supported QPKGs) after installation.


## Usage

1) [SSH](https://www.qnap.com/en/how-to/faq/article/how-do-i-access-my-qnap-nas-using-ssh) into your NAS,

2) Then at the command prompt, run:

```
$ sudo sherpa
```

... and follow the help from there.

If `sudo` is unavailable in your version of QTS, SSH into your NAS as the 'admin' user instead, and run:
```
# sherpa
```


## Popular content

  * [Installing packages](Installing-packages)
  * [Updating & upgrading](Updating-&-upgrading)
  * [Multiple-actions](Multiple-actions)
  * [For previous users](For-previous-users)
  * [Actions](Actions)
  * [Package abbreviations](Package-abbreviations)
  * [Notes](Notes)
  * [Known issues](Known-issues)
  * [Problems?](Problems)

If you have suggestions for content, please create an [issue in this repository](https://github.com/OneCDOnly/sherpa/issues).

