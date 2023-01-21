# Tested Windows versions

### The following overview contains a list of Windows versions that have currently been tested with WIM-Backup.

> **Note**: These tests are a kind of **"Smoke Tests"** (backup/restore). The results were neither examined in detail nor observed over a longer period of time or otherwise subjected to in-depth evaluation tests. The results are therefore **without any guarantee**.

> Please note the **Disclaimer** in the [README.md](https://github.com/cregx/wim-backup/edit/main/README.md)

| Windows Version | Smoke Test | Notes |
|---              |---	       |---    |
| W10 1809        | passed     |       |
| W10 21H2    	  | passed     |       |
| Server 2019  	  | passed     |       |

# Creating a Bootable Medium (Rufus)

The following figure illustrates the steps necessary for the preparatory creation of a Win-PE-based, bootable USB medium that is to contain the deployable WIM-Backup.

Note: The program shown here is the Rufus program as an example. This can be downloaded from the following URL: [Rufus on GitHub](https://github.com/pbatard/rufus) or [Official Website](https://rufus.ie/)

Of course, any other tool can be used to create the required bootable media.
![create-boot-medium-with-rufus](https://user-images.githubusercontent.com/14788832/212533367-aa99543f-02b1-448d-8346-b86a431e2986.png)
