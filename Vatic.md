# [Vatic](http://web.mit.edu/vondrick/vatic/) video annotation system


## Setup
* Load the base Vatic [[Docker image dump|docker]] into your docker environment
* Build the final Vatic image from [its Dockerfile](https://github.com/malmaud/vision_language_physics/blob/master/Docker/vatic/Dockerfile)
* Run it with `docker -p 1000:1000 -it [name of image you built above]`

## Annotating a video in offline mode
*Note*: Run these commands from `/vatic`

* Run the above setup instructions
* `turkic extract myvideo.mp4 myvideoframes` - Splits a video into frames, must create folder `myvideoframes` (using whatever name you want) 
* `turkic load (videoid) myvideoframes hand redball --offline` - Creates a new annotation task with id `videoid` that has two objects to be labeled, `hand` and `redball`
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