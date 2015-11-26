To make it easier for twitch broadcasters to archive their VoDs locally, I’ve created a tool that does so automatically.

Emphasis on **twitch broadcaster**, to be nice to Twitch’s resources as well as respect privacy settings on VoDs, the tool restricts its functionality to people with direct access to the channel in question.

# Purpose of the tool

Please keep the following things in mind:
* This is a tool for **broadcasters**, it will never allow you to download VoDs from channels for which you do not have an oauth key.
* This tool cannot unmute VoDs, the unmuted videos are not publicly available and this tool will only be able to download the videos without an audio track.
* This tool relies on internal Twitch systems, it may stop functioning at any time if Twitch decides to change something.
* Twitch stores videos in chunks, to make it easy for broadcasters to merge these chunks back into a single file the tool outputs a [FFmpeg](https://www.ffmpeg.org/) concat file. See the notes about the different VoD types to see which command should be used to merge the chunks together.

# Using the tool

1. Download the latest release from: <https://github.com/Kiskae/Twitch-Archiver/releases> (Latest version is ```1.6```)
  * The tool requires Java 7 or higher to run and can simply be double-clicked to execute
2. In order to prove you access, as well as tell Twitch you’re legit, you need to provide an oauth token. (Basically a secure password replacement that hides your password from the tool)
  * You can use this site to get such a token: [TwitchApps](http://www.twitchapps.com/tmi/)
  * _Note for those concerned with security, the above mentioned website is used to generate oauth tokens for remote twitch chat log-in, it does not have permission to access private or broadcasting information. The Twitch-Archiver tool never saves your oauth token._
3. After a successful log-in the tool will show the channel associated with the oauth token.
  Select a limit of how many videos you want it to go back for and where to download the files to.
  * If you've previously downloaded videos, selecting the same folder will allow for downloads to resume
  * _Note: It takes 1 second to retrieve the VoD information for 1 video, so if you have a lot of past broadcasts and only want to see recent ones SET A LIMIT. Once it starts gathering information it cannot be cancelled._
4. It will now show this screen:
![Twitch Archiver UI](http://i.imgur.com/Cv4EtvW.png)
The columns in order:
  * **D**: Whether the video is set to be downloaded.
  * **VoD title**: Title of the video.
  * **Video Length**: Length of the video.
  * **Video Views**: Views of the video on Twitch.
  * **Approximate File Size**: The approximate size of the video if it was streamed at 2.5Mbps, which is the average for good quality streams, just to give an indication of possible size.
  * **Recording Date**: Time at which the broadcast was originally started (in UTC).
  * **TP**: Twitch splits up the video in chunks, this is the total number of chunks.
  * **DP**: Number of chunks already successfully downloaded.
  * **FP**: Number of chunks that failed to download, this can be because the video failed to download or Twitch got annoyed.
  * **Download Progress**: A visual indication of video download progress.
  * **MP**: Count of parts that have been muted by Twitch, the cell will be green if there are no muted parts and red if there are.
5. Select the videos you want to download and hit “Download Selected Broadcasts”. Then be prepared to wait for a very long time.

Twitch has two different VoD systems, you can see which one your account uses by looking at the URLs of your past broadcasts, please check to see if there are peculiarities regarding that type of VoD:
* If the URL contains ```/v/``` see: [HLS VoDs](#notes-about-hls-vods)
* If the URL contains ```/b/``` see: [Legacy VoDs](#notes-about-legacy-vods)

## Notes about HLS VoDs

The FFmpeg command to merge files together is:
```ffmpeg -f concat -i ffmpeg-concat.txt -bsf:a aac_adtstoasc -c copy out.mp4```

**NOTE**: Twitch has changed their storage format and the above command probably will no longer work. A new version of the tool is in development but this version can be used if the following command is used:
```ffmpeg -i "concat:<file1>|<file2>" -bsf:a aac_adtstoasc -c copy out.mp4``` where the <file*> part is each file in the `ffmpeg-concat.txt` file.

This command needs to be run inside the folder containing the video fragments and ```ffmpeg-concat.txt``` file

Peculiarities:
* The muted parts count is an educated guess, due to the format in which these VoDs are stored there is no known way to accurately determine it.
* The chunks are of the file type ```MPEG transport stream```, which probably won't be read by most editors. Merging the chunks with FFmpeg is highly advised for this reason.

## Notes about legacy vods

The FFmpeg command to merge files together is:
```ffmpeg -f concat -i ffmpeg-concat.txt -c copy out.mp4```

This command needs to be run inside the folder containing the video fragments and ```ffmpeg-concat.txt``` file

Peculiarities:
* There have been cases where chunks have simply gone missing from the Twitch servers. If a video consistently fails to download after several tries spread over several days the video is probably irretrievable.