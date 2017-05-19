## Requirements

1. [Youtube DL](http://rg3.github.io/youtube-dl/download.html) : Download video from YouTube
1. [FFmpeg](https://ffmpeg.org/download.html) : Convert video to mp3

## Configuration

### Linux Mint

Open add-on **preferences** (about:openwith)

Click **Add** button, then open following path: **/usr/bin/gnome-terminal**

In the newly created section, Click **Edit** button

- **Name** : `Youtube mp3`
- **Arguments** : 
```
-e "youtube-dl --extract-audio --audio-format mp3 --audio-quality 0 -o '/home/username/Music/%(title)s.%(ext)s' %s"
```
_Replace **/home/username/Music** as the path to your output directory_

### Windows

Create a new directory by name **youtube2mp3** (or any name) to contain the installation file. E.g. **C:\Users\username\Documents\youtube2mp3**

Copy **youtube-dl.exe** file into **youtube2mp3** directory

Extract the downloaded file from FFmpeg, in **bin** directory, copy two files **ffmpeg.exe** and **ffprobe.exe** into **youtube2mp3** directory

Adding **youtube2mp3** directory to [PATH Environment Variable](https://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/) (a.k.a. Windows System PATH)

Open add-on **preferences** (about:openwith)

Click **Add** button, then select path to **youtube-dl.exe** file in **youtube2mp3** directory

In the newly created section, Click **Edit** button

- **Name** : `Youtube mp3`
- **Arguments** : 
```
--extract-audio --audio-format mp3 --audio-quality 0 -o "C:/Users/username/Music/%(title)s.%(ext)s" %s
```
_Replace **C:/Users/username/Music** as the path to your output directory_

## Translation

* [:vietnam: Vietnamese](https://gist.github.com/baivong/c192ab956d4c100a85d618a787c30b46#gistcomment-2099370)
