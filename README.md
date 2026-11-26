# MatLab--Circular-Object-Detection

Simple circle detector using MatLab.

A MATLAB script that reads a video of three round robots moving through a floor plan, detects the circular objects in every frame with the circular Hough transform, draws a bounding box around each one and writes the annotated frames back into a colour video. It was built as Mini Project 2 of the Advanced Media Lab course (DMET1002).

![Annotated frame with three detected circles and their bounding boxes](Output%20Images/100.jpg)

## Task

1. Read the video.
2. Find a suitable and simple way to detect ONLY the blue circles in the given video.
3. In each image, extract the circles and their information (radius, centers).
4. Draw a bounding box around the detected circles.
5. Save an output color video of the circles with the bounding boxes around them.

## Method

1. **Read the video** with `VideoReader('Input.mp4')` and open a `VideoWriter('Output')` for the result.
2. **Detect circles** in each frame with `imfindcircles(frame, [5 25])`, which returns the centre and radius of every circle with a radius between 5 and 25 pixels.
3. **Mark the circles**: `viscircles` outlines each detected circle in red.
4. **Draw bounding boxes**: for the three detected centres the script draws a cyan square (28 x 28 px, centred on the circle) with `rectangle`.
5. **Save the frames**: each annotated figure is saved as `<frame number>.jpg` in `Output Images/`.
6. **Build the output video**: all saved frames are read back in order and written to `Output.avi`.

A commented-out single-frame version at the top of `MP2.m` shows the same steps on one frame (frame 6), and a commented `imdistline` call was used to estimate the circle radius by dragging.

## Tech stack

- MATLAB
- Image Processing Toolbox (`imfindcircles`, `viscircles`)

## Repository structure

```
.
├── MP2.m            # the detection script
├── Input.mp4        # input video
├── Output Images/   # 869 annotated frames (1.jpg ... 869.jpg)
├── Output.avi       # output video built from the annotated frames
└── README.md
```

## How to run

1. Open the repository folder in MATLAB (with the Image Processing Toolbox installed).
2. In `MP2.m`, change the two hard-coded output paths (`ImgName = strcat("D:\...\Output Images/", ImgName);`) to the `Output Images` folder on your machine.
3. Run `MP2.m`. The script prints the frame count and the current frame number, saves one annotated image per frame and writes `Output.avi` at the end.

## Results

The repository contains the 869 annotated frames in `Output Images/` and the final video `Output.avi`. Each frame shows the three robots with a red circle outline and a cyan bounding box.

| Frame 1 | Frame 100 |
| --- | --- |
| ![Frame 1](Output%20Images/1.jpg) | ![Frame 100](Output%20Images/100.jpg) |

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
