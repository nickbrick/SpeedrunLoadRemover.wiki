# Speedrun Load Remover
+ [What is it?](##what-is-it?)
## What is it?
Speedrunning is the hobby of playing video games with the goal of finishing them as fast as possible. In order to make competition healthy, communities agree on timing standards, one of which is RTA (real time attack), where players rely on a timer external to the game they are playing. This method, however, implies that timing errors such as framerate drops and loading times will be introduced to the final time, giving an advantage to players with better hardware. Out of the two, loading times can be relatively easily accounted for, and, depending on the level of competition and the variance of loading times among different systems, the need for what is called loadless timing might become imperative.

This tool aims to rid runners of the time consuming task of manually retiming their runs using video editing software or otherwise. To achieve this, it employs computer vision to detect and count all "now loading" frames in a video file of a speedrun.
## Quickstart guide
1. Open your video file or paste your YouTube video ID (e.g. C_VheAwZBuQ).
2. Navigate to and mark the time start and time end frames of the speedrun, effectively getting the RTA time.
3. Select an appropriate subregion of your video.
4. Navigate to and mark the frame to be used as the template for the game's loading screen.
5. Calculate the loadless time.