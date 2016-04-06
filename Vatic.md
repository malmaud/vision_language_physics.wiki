# [Vatic](http://web.mit.edu/vondrick/vatic/) video annotation system


## Setup
* Run an interactive [[docker container|docker]] based on the image `vatic`. The `vatic` service runs on port 1000 in the container, so forward to that port from the host. 
* Start the apache server - `apache2ctl graceful`
* Start the MySQL server - `mysqld`

## Annotating a video in offline mode
*Note*: Run these commands from `/vatic`

* Run the above setup instructions
* `turkic extract myvideo.mp4 myvideoframes --offline` - Splits a video into frames, must create folder `myvideoframes` (using whatever name you want) 
* `turkic load (videoid) myvideoframes hand redball` - Creates a new annotation task with id `videoid` that has two objects to be labeled, `hand` and `redball`
* `turkic publish --offline` - Returns a URL to visit to perform the annotation
* `turkic dump (videoid) -o output.txt` - Dumps the annotation information to a file 
* `turkic delete (videoid)` to remove `videoid` from the task once annotation is complete