To make it easier for twitch broadcasters to archive their VoDs locally, I’ve created a tool that does so automatically.

Emphasis on **twitch broadcaster**, to be nice to Twitch’s resources as well as respect privacy settings on VoDs, the tool restricts its functionality to people with direct access to the channel in question.

# Purpose of the tool

Please keep the following things in mind:
* This is a tool for **broadcasters**, it will never allow you to download VoDs from channels for which you do not have an oauth key.
* This tool cannot unmute VoDs, the unmuted videos are not publicly available and this tool will only be able to download the videos without an audio track.
* This tool relies on internal Twitch systems, it may stop functioning at any time if Twitch decides to change something.
* Using [ffmpeg](https://www.ffmpeg.org/) *Twitch Archiver* can merge the video segments provided by Twitch into one single master file.

# Using the tool

1. Download the latest release from: <https://github.com/Kiskae/Twitch-Archiver/releases> (Latest version is ```2.1.4```)
  * The tool requires Java 8 or higher to run and can simply be double-clicked to execute
2. In order to prove you access, as well as tell Twitch you’re legit, use one of the following buttons on the `OAuth` panel:
  * **Authorize**: Follow the instructions on the popup dialog, which send the user to Twitch to authorize access. The application requests no access besides being able to see who the user who authenticated is, so the authorization cannot be used to change anything about the account. After authorizing the app you will be redirected to a blank page (or an error page) and you can finish the process by copying the URL into the aforementioned dialog.
    * Once you have been authorized you can **Export** the data to a file on your computer which the **Import** action can use to access the account without going through the entire authentication process again. This file can also be shared with other users to allow them to use this tool with your account.
  * **Import**: Use a previously created `.oauth` to authorize the user. Revoking access from the application will also break any associated `.oauth` files.
  * _Access can be revoked by hitting the `disconect` option listed under **Twitch Archiver** here: https://www.twitch.tv/settings/connections_
3. After a successful log-in the tool will show the channel associated with the oauth token.
  Select a limit of how many videos you want it to go back for and where to download the files to.
  * If you've previously downloaded videos, selecting the same folder will allow for downloads to resume
4. It will now show this screen:
![Twitch Archiver UI](http://i.imgur.com/XZEL0VX.png)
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
  * **Download Progress/Merge button**: A visual indication of video download progress. Once the video has been fully downloaded it will be replaced by a **merge** button.
  * **MP**: Count of parts that have been muted by Twitch, the cell will be green if there are no muted parts and red if there are.
5. Select the videos you want to download and hit “Download Selected Broadcasts”. Then be prepared to wait for a very long time.
6. Once the videos have been downloaded use the new **Merge** to create the full master files using ffmpeg.