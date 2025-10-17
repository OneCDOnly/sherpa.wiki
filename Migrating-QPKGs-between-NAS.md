![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

It's possible to migrate your sherpa application configs between an old NAS and a new NAS. Here's a basic guide showing how to do this. 

> [!IMPORTANT]
> Volume and paths names stored in each application config must be updated manually if they differ between your old and new NAS. If-required, it's beyond the scope of this guide.
> 
> Your sherpa applications will be installed automatically on the new NAS if a configuration backup is found for each package. Your remaining QPKGs will require manual installation. 

1. On your old NAS, begin by stopping (and disabling) all sherpa QPKGs. If these QPKGs are left running, their databases will get out-of-sync with the instances on your new NAS very quickly:
	```
	sherpa stop installed disable installed
	```
2. Backup all your sherpa QPKGs. Only those that support 'backup' will do-so:
	```
	sherpa backup installed
	```
3. Create a single archive of these backups. This makes it straightforward to transfer to the new NAS. This archive file will be placed in `/share/Public`. I've created an online script to do this:
```
curl -skL https://raw.githubusercontent.com/OneCDOnly/sherpa/unstable/support/build-backup-archive.sh | sudo bash
```
4. At this point, you'll need to transfer the archive file across to the new NAS and put it in `/share/Public`. Any method is fine: USB drive, across your LAN with SMB, NFS etc, or even `scp` if you're feeling adventurous.

5. Once-done, deploy the backup files into the correct location on the new NAS (with another online script):
```
curl -skL https://raw.githubusercontent.com/OneCDOnly/sherpa/unstable/support/deploy-backup-archive.sh | sudo bash
```
6. Ensure you've installed sherpa: 
```
curl -skL https://tinyurl.com/get-sherpa > /share/Public/sherpa.qpkg;
sudo sh /share/Public/sherpa.qpkg
sherpa check
```
7. Finally, 'rebuild' your QPKGs. Only QPKGs with backup files will be rebuilt. A 'rebuild' installs the QPKG, then restores the backup data into the application configuration again:
```
sherpa rebuild all
```
