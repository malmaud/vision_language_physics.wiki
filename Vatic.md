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

## Dump format

>     1   Track ID. All rows with the same ID belong to the same path.
    2   xmin. The top left x-coordinate of the bounding box.
    3   ymin. The top left y-coordinate of the bounding box.
    4   xmax. The bottom right x-coordinate of the bounding box.
    5   ymax. The bottom right y-coordinate of the bounding box.
    6   frame. The frame that this annotation represents.
    7   lost. If 1, the annotation is outside of the view screen.
    8   occluded. If 1, the annotation is occluded.
    9   generated. If 1, the annotation was automatically interpolated.
    10  label. The label for this annotation, enclosed in quotation marks.
    11+ attributes. Each column after this is an attribute.