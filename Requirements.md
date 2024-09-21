# Tested Windows versions

The following overview contains a list of Windows versions that have currently been tested with WIM-Backup.

> **Note**: These tests are a kind of **"Smoke Tests"** (backup/restore). The results were neither examined in detail nor observed over a longer period of time or otherwise subjected to in-depth evaluation tests. The results are therefore **without any guarantee**.

> Please note the **Disclaimer** in the [README.md](https://github.com/cregx/wim-backup#readme)

| Windows Version       | Smoke Test | Notes                       |
|---                    |---	     |---                          |
| Windows 10 1809       | passed     | 12-2022                     |
| Windows 10 21H2    	| passed     | 12-2022                     |
| Windows 11 22H2    	| passed     | 02-2023                     |
| Windows Server 2019  	| passed     | 01-2023                     |
| Windows Server 2022  	| passed     | 02-2023 Applicable with some restrictions. For more details, please read: [Use on Windows Server 2022 environment](https://github.com/cregx/wim-backup/wiki/Using-the-WIM-Backup#use-on-windows-server-2022-environment).|

# Creating a Bootable Medium (Rufus)

The following figure illustrates the steps necessary for the preparatory creation of a Win-PE-based, bootable USB medium that is to contain the deployable WIM-Backup.

Note: The program shown here is the Rufus program as an example. This can be downloaded from the following URL: [Rufus on GitHub](https://github.com/pbatard/rufus)

> Of course, any other tool can be used to create the required bootable media, e.g. [Ventoy on GitHub](https://github.com/ventoy/Ventoy).

![create-boot-medium-with-rufus](https://user-images.githubusercontent.com/14788832/215313376-fb046994-8b6f-4ceb-87e8-83e0fb6b4e0a.png)

# File System of the Target Drive

For most scenarios, especially if you are storing a Windows operating system or larger files, the target drive should be formatted with NTFS (recommended). NTFS supports large files (greater than 4 GB), file compression, and other Windows-specific features such as permissions.