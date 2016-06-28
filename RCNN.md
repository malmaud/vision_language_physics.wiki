RCNN detects and classifies bounding boxes in each frame of a video.

To use from the docker image:

* `cd vision_language_physics/Docker/rcnn`
* `cd caffe-fast-rcnn && docker build -t caffe_fast_rcnn .`
* `cd py-faster-rcnn && docker build -t py-faster-rcnn .`
* `docker build -t rcnn .`

Assume `mydir` is a folder on the host machine holding frame stills with a `jpg` extension, where each filename ends with a number indicating its frame id (eg, "output003.jpg"). Run

`nvidia-docker run -v mydir:/frames rcnn`

and all frames will be processed. A file called `rcnn.csv` will be created in `mydir` with the bounding boxes for each object.