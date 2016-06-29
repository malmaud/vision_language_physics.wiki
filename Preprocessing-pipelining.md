Full process to go from nothing to a processed video:

1) Record videos using the custom-made Kinect recorder GUI

2) Run `extract_frames.jl`, changing the `basedir` variable to point to the folder with the videos. This will extract all the individual frames from both the color and depth channels.

3) Run the [[rcnn]] docker image to generate detections in each of the extracted frames.

4) Run `process_scene.jl` to create a `scene.jld` file for each video. Defined in `Scenes.jl`, it contains an instance of the `Scene` type that contains all the information about the scene needed for the rest of the model.