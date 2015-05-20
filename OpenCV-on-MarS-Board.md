Prerequsites:

* a working bitbake environment on the build host
* a MarS Board
* basic knowledge of [OpenCV](opencv.org)

The latest commit contains a recipe `image-multimedia-full-with-opencv`, bitbake that, install and boot it on the target (MarS Board).

Notice that the image is quite large. In the rootfs you find the following new folders and files:

* include files in `/usr/include/opencv2`
* libraries in `/usr/lib/libopencv*`

# Example 1: build and link on the target

On the target, create two files in a new folder:

hello_opencv.cpp:
<pre>
#include <opencv2/core/core.hpp>

int main()
{
  cv::Mat image;

  return 0;
}
</pre>

Makefile:
<pre>
# the include path /usr/include should already be set
OPENCV_LIBS = -lopencv_core -lopencv_highgui -lopencv_imgproc
# check /usr/lib/libopencv*.so in case you need more

hello_opencv: hello_opencv.cpp
        gcc -o $@ $< -L/usr/local/lib/  $(OPENCV_LIBS)
</pre>