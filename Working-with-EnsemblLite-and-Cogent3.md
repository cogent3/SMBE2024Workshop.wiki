### Working with EnsemblLite and Cogent3 environment

> **Note**
> The images below are from an earlier workshop, so container and filenames may differ.

1. Open VS Code
1. Select "Open Folder" from the File menu
1. Navigate to the Cogent3_Workshop_2024 folder and select it
1. Select "Open" to open the folder
1. Select "Reopen in Container" when prompted, or if that times out you can invoke "reopen in container" from the Remote Explorer menu which can be invoked from the icon at the bottom left of the VS Code window that looks like **≶**.
![[screenshots/Reopen_in_container.png]]
1. VS Code will now build the container and install cogent3 and all of its dependencies.  This may take a few minutes (from 1 to 10 in our experience across a variety of laptops).  This delay should only be required the first time you open the container in VS Code.
1. When the container is ready, you will see the remote status (see #1 below) change to Cogent3 Workshop. 
![[screenshots/container_ready.png]] 
The terminal prompt should identify that you are in the (C3) virtual environment (see #2 below)
![[screenshots/container_opened.png]]
1. You can now open the sample notebook by selecting it from the file explorer on the left of the VS Code window.  You can also create a new notebook by selecting "New Notebook" from the File menu.  When you load a notebook, VS code should select the Cogent3 Workshop kernel for you.  If it does not, you can select it from the kernel menu (see #3 above).
1. Note that the sample notebook includes a cell that imports cogent3, and prints out it's version.  If you can run that cell without error, then you have successfully configured your environment and are ready for the workshop.
![[screenshots/container_notebook.png]]

### Download Screencasts

<details>
<summary><strong>Working with Cogent3 on Mac</strong></summary>

[![Working with Cogent3 on Mac](screencasts/mac_working_cogent3.png)](screencasts/mac_working_Cogent3.mp4)

</details>

<details>
<summary><strong>Working with Cogent3 on Linux</strong></summary>

[![Working with Cogent3 on Linux](screencasts/linux_working_Cogent3.png)](screencasts/linux_working_Cogent3.mp4)

</details>

## Expanding the downloaded data for the great apes

Within the terminal of VS Code connected to the cogent3 VM, change into the data directory.

```shell
$ cd ~/workshop/data
```
then decompress and untar the archive.

```shell
$ tar zxf apes_112.tar.gz 
```
This will take a couple of minutes (depending on your laptop). It will print some warnings to screen (e.g. "`tar: Ignoring unknown...`", ignore them.

## Sending a file to the Cogent3 environment

Now you can [[Send files to the workshop environment]] to work with.