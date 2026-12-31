<p align="center">
  <img src="images/banner.png" alt="Rove, a fast file manager for Windows">
</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Rove/releases/latest/download/Rove-Setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-7B2FF0?style=for-the-badge" height="42" alt="Download Rove for Windows"></a>
</p>

<p align="center">Windows 10 (1809 or newer) and Windows 11, 64-bit · about 27 MB · no administrator rights needed</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Rove/raw/main/video/rove-launch-film.mp4"><img src="images/launch-film-preview.webp" width="300" alt="The Rove launch film: the window slides out of the purple folder, opens a folder, scrolls through photos and selects some"></a>
  <br>
  <a href="https://github.com/PxalFPS/Rove/raw/main/video/rove-launch-film.mp4">Download the launch film with sound</a> (15 seconds, 7 MB)
</p>

![Rove showing a folder of photos with a preview beside it](images/grid.png)

Rove is a file manager you can use instead of File Explorer. It's written in Rust and drawn on your graphics card. When you turn it on as the default, your folders, drives and **Win+E** open in Rove.

## What it does

- **Tabs.** Keep several folders open in one window. They come back when you restart Rove.
- **Two folders side by side.** Press **Ctrl+Shift+D** to split the window and **F6** to switch sides. **Shift+F5** copies what you selected to the other side, and **Shift+F6** moves it.
- **Previews.** Select a photo, video, PDF, document or code file to see it beside the list.
- **Media player and picture viewer.** Watch videos and look through pictures in Rove's own window, with nothing else to install.
- **File picker.** Rove's own window for opening files, saving them and choosing folders. In another program's Open or Save window, press **Ctrl+Alt+O** to choose with Rove instead. You can turn it off in **Settings → Windows Integration**.
- **Six views.** Details, list, grid, cards, columns and photos.
- **Search and filter.** Find files by name, or filter the folder you're in as you type.
- **Archives.** Open ZIP, 7z, TAR and ISO files like folders.
- **Tags.** Make your own colour tags and find everything that has one.
- **Command palette.** Type what you want to do instead of looking for it in a menu.
- **Looks.** Dark, light and black themes, accent colours, and glass effects on Windows 11. Rove's folder icon takes your Windows accent colour too.
- **Automatic updates.** Rove looks for a new version every hour and downloads it from GitHub. An **Update** button then appears at the top of the window. You can also check yourself in **Settings → System → Updates**, or turn it off there.

| | |
| --- | --- |
| ![Two folders side by side](images/two-panes.png) | ![Details view with a preview](images/details.png) |

## Install

1. [Download Rove-Setup.exe](https://github.com/PxalFPS/Rove/releases/latest/download/Rove-Setup.exe) and open it.
2. Rove isn't code signed yet, so Windows may say **Windows protected your PC**. Select **More info**, then **Run anyway**.
3. Leave **Use Rove instead of File Explorer** on if you want folders and Win+E to open in Rove, and **Use Rove File Picker** on if you want its file picker. Then press **Install**.

<p align="center">
  <img src="images/installer.png" width="640" alt="The Rove installer, with switches for replacing File Explorer, for the file picker and for a desktop shortcut">
</p>

**Going back to File Explorer.** In Rove, open **Settings → Windows Integration** and turn it off. Removing Rove in Windows' **Settings → Apps** also gives your folders back to File Explorer.

<details>
<summary>Check your download</summary>

Run this in PowerShell from the folder with the file:

```powershell
Get-FileHash .\Rove-Setup.exe
```

Version 0.4.1 should show:

```
5c7e672c609d7e8cfcf59548a6fd80f2df515ef3d73f41e99630feee7b229f89
```

</details>

## Good to know

- This is an early version. It has been tested on Windows 11. It's built for Windows 10 too, but hasn't been tried on one yet. Some glass effects need Windows 11.
- Windows still uses File Explorer for the desktop, the taskbar and the Open and Save windows of other programs. Rove doesn't replace those or remove File Explorer. The file picker's shortcut works in Windows' standard Open and Save windows, not in ones a program draws itself or in programs running as administrator.
- With Rove as the default, or with the file picker on, it starts with Windows and waits in the background so that Win+E and the shortcut work.
- Your settings stay on your PC, in `%APPDATA%\rove`.

## Credits and licence

Rove is adapted from [RustyFiles](https://github.com/gelenmedya/rustyfiles) by gelenmedya, which is under the MIT licence. See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Rove isn't connected to or endorsed by the RustyFiles project.
