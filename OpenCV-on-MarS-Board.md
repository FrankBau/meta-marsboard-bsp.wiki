# Prerequsites:

* a working bitbake environment on the build host
* a MarS Board
* basic knowledge of [OpenCV](opencv.org)

optional:
* a HDMI monitor for video output 
* an USB keyboard and mouse for text input (e.g. `waitKey`)
* a video file for testing
* a camera for live video input

# Procedure

The latest commit contains a recipe `image-multimedia-full-with-opencv`, bitbake that, install and boot it on the target (MarS Board).

Notice that the image is quite large. In the rootfs you find the following new folders and files:

* include files in `/usr/include/opencv2`
* libraries in `/usr/lib/libopencv*`

# Example 1: compile and link on the target

On the target, create two files in a new folder:

hello_opencv.cpp:

    #include <opencv2/core/core.hpp>

    int main()
    {
        cv::Mat image;
        return 0;
    }

Makefile:

    # the include path /usr/include should already be set

    # check /usr/lib/libopencv*.so in case you need more
    OPENCV_LIBS = -lopencv_core -lopencv_highgui -lopencv_imgproc -lrt -lpthread -lm -ldl

    hello_opencv: hello_opencv.cpp
            g++ -o $@ $< -L/usr/local/lib/  $(OPENCV_LIBS)


Hint: `pkg-config --libs opencv` lists all libs on which the opencv package depends. Likewise `pkg-config --cflags opencv` gives you the compiler flags (include path). Using all libs, however, increases the link time so we are using a stripped down version.

Now, build hello_opencv by executing make and starting the generated executable.

    root@marsboard:~/hello_opencv# make
    g++ -o hello_opencv hello_opencv.cpp -L/usr/local/lib/  -lopencv_core -lopencv_highgui -lopencv_imgproc -lrt -lpthread -lm -ldl
    root@marsboard:~/hello_opencv# ./hello_opencv

This example does nothing at run-time. It just makes sure that compiling, linking and loading some opencv libraries works fine.

# Example 2: Using video output

A HDMI monitor needs to connected to the MarS Board. It should already be connected during boot because the driver will test the i2c connection to the monitor and may fail if you connect the monitor later.

If you don't succeed with a HDMI monitor you will still find the file image.png on the microSD card.
 
Add a few lines to hello_opencv.cpp:

    int main()
    {
      cv::Mat image( cv::Size(320,240), CV_8UC3, cv::Scalar(255,0,0) );
      cv::imwrite( "image.png", image );
      cv::imshow( "image", image );
      cv::waitKey(0);
      return 0;
    }

The target image contains, by default, an X server for graphical output and corresponding input (mouse, keyboard). So you have to set the DISPLAY environment variable before execution:

If you have connected a USB keyboard, you may end the demo by typing any key. Otherwise, from the console, you need to enter Ctrl+C to end the demo:

    root@marsboard:~/hello_opencv# export DISPLAY=:0
    root@marsboard:~/hello_opencv# ./hello_opencv

You should see 
* a black "terminal" window with a shell prompt before the demo starts
* a 320x240 pixel blue rectangle in another window titled "image" while the demo is running
* the black "terminal" window again, after the demo has finished
