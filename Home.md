# Speedrun Load Remover
+ [What is it?](#what-is-it)
+ [Quickstart guide](#quickstart-guide)
+ [Opening a video](#opening-a-video)
+ [Timing the run: RTA](#rta)
## What is it?
Speedrunning is the hobby of playing video games with the goal of finishing them as fast as possible. In order to make competition healthy, communities agree on timing standards, one of which is RTA (real time attack), where players rely on a timer external to the game they are playing. This method, however, implies that timing errors such as framerate drops and loading times will be introduced to the final time, giving an advantage to players with better hardware. Out of the two, loading times can be relatively easily accounted for, and, depending on the level of competition and the variance of loading times among different systems, the need for what is called loadless timing might become imperative.

This tool aims to rid runners of the time consuming task of manually retiming their runs using video editing software or otherwise. To achieve this, it employs computer vision to detect and count all "now loading" frames in a video file of a speedrun.
## Quickstart guide
1. Open your video file or paste your YouTube video ID (e.g. C_VheAwZBuQ).
2. Navigate to and mark the time start and time end frames of the speedrun, effectively getting the RTA time.
3. Select an appropriate subregion of your video.
4. Navigate to and mark the frame to be used as the template for the game's loading screen.
5. Calculate the loadless time.
## Opening a video
You have the option to open a local video file or download a YouTube video. Start by clicking `Open`. Choose a video file or paste *only* the ID of your YouTube video in the file name box. The video ID is the alphanumeric string that follows `watch?v=` in a YouTube URL (e.g. htt<span></span>ps://www.youtube.com/watch?v=**dQw4w9WgXcQ**). The YouTube video will be downloaded to the folder open in the dialog.
+ If your video fails to download, it could be a shortcoming of the downloading libraries. You can try downloading it using a different service and loading it locally.
+ If the downloaded video is of .webm format, it will not work, as it is not supported by the WPF MediaElement class used to play the videos. You will have to convert it to another format such as .mp4 and load it again.
## Timing the run
### RTA
Getting the RTA time is as simple as marking the first and last frame of the run, as agreed upon by your speedrunning community. Navigate the video using the slider, click the `<` and `>` buttons to advance by one frame, or shift-click them to advance by one second. Clicking the buttons will pause the video. Clicking `Mark S` will mark the currently visible frame as the first frame of the run. Clicking `Mark E` will mark the frame prior to the currently visible one as the last frame of the run. Thus, for a hypothetical one-frame run, you would click `Mark S`, `>`, `Mark E`. If left unmarked, the frames will default to first and last frame of the video.