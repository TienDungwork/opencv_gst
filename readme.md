# Building OpenCV with GStreamer Support on Windows

## Prerequisites

### 1. Visual Studio 2022 Community Edition

Download from: https://visualstudio.microsoft.com/downloads/

**Critical:** During installation, make sure to select:
- Desktop development with C++ workload
- CMake tools for Visual Studio
- Windows 10/11 SDK (latest version)
- MSVC v143 — VS 2022 C++ x64/x86 build tools

### 2. CMake (Latest version)

Download from: https://cmake.org/download/

**Important:** Check "Add CMake to system PATH" during installation.

### 3. Git for Windows

Download from: https://git-scm.com/download/win

### 4. Python 3.9+

Download from: https://www.python.org/downloads/

**Important:** Check "Add Python to PATH" during installation.

Install required Python packages:

```bash
pip install wheel setuptools numpy
```

## GStreamer Installation: First Big Challenge

### Download GStreamer

Download from: https://gstreamer.freedesktop.org/download/

**My First Mistake:** I only downloaded the runtime package. Download both packages:

- `gstreamer-1.0-msvc-x86_64-1.24.8.msi` (Runtime)
- `gstreamer-1.0-devel-msvc-x86_64-1.24.8.msi` (Development) - This is critical!

### Installation

Run as Administrator in PowerShell:

```powershell
.\gstreamer-1.0-msvc-x86_64-1.24.8.msi
.\gstreamer-1.0-devel-msvc-x86_64-1.24.8.msi
```

**Tip:** Install both to the same directory: `C:\gstreamer\1.0\msvc_x86_64`

### Environment Variables (Critical!)

System Properties > Environment Variables:

Add to System Variables:

```
GSTREAMER_1_0_ROOT_MSVC_X86_64 = C:\gstreamer\1.0\msvc_x86_64
GSTREAMER_ROOT_X86_64 = C:\gstreamer\1.0\msvc_x86_64
```

Add to PATH:

```
C:\gstreamer\1.0\msvc_x86_64\bin
C:\gstreamer\1.0\msvc_x86_64\lib
```

### Test GStreamer

```bash
gst-inspect-1.0 --version
gst-launch-1.0 videotestsrc ! autovideosink
```

## Preparing OpenCV Source Code

### Working Directory

```bash
mkdir C:\opencv_build
cd C:\opencv_build
```

### Download OpenCV and Contrib

```bash
# OpenCV main code
git clone https://github.com/opencv/opencv.git
cd opencv
git checkout 4.9.0  # 4.10.0 has issues, use 4.9.0!
cd ..

# OpenCV Contrib
git clone https://github.com/opencv/opencv_contrib.git
cd opencv_contrib
git checkout 4.9.0  # Same version!
cd ..

mkdir build
```

**My Second Mistake:** I initially used OpenCV 4.10.0, which had compatibility issues with Visual Studio 2022. 4.9.0 is much more stable!

## CMake Configuration: Most Critical Step

### Start CMake GUI

```bash
cd C:\opencv_build\build
cmake-gui .
```

Set paths:
- Source: `C:/opencv_build/opencv`
- Build: `C:/opencv_build/build`

### First Configure Attempt and First Big Error

When I clicked Configure, I got this error:

```
Video I/O:
    GStreamer: NO
```

**Solution:** I had to manually add GStreamer paths.

### Find Python Paths

Run in PowerShell:

```powershell
python -c "import sys; print('EXECUTABLE:', sys.executable.replace('\\', '/'))"
python -c "import sys; import os; print('LIBRARY:', os.path.join(sys.prefix, 'libs', f'python{sys.version_info.major}{sys.version_info.minor}.lib').replace('\\', '/'))"
python -c "import sysconfig; print('INCLUDE:', sysconfig.get_path('include').replace('\\', '/'))"
python -c "import site; print('PACKAGES:', site.getsitepackages()[0].replace('\\', '/'))"
```

### CMake Settings

Python Settings:

```
PYTHON3_EXECUTABLE = C:/Users/[username]/AppData/Local/Programs/Python/Python312/python.exe
PYTHON3_LIBRARY = C:/Users/[username]/AppData/Local/Programs/Python/Python312/libs/python312.lib
PYTHON3_INCLUDE_DIR = C:/Users/[username]/AppData/Local/Programs/Python/Python312/include
PYTHON3_PACKAGES_PATH = C:/Users/[username]/AppData/Local/Programs/Python/Python312/Lib/site-packages
```

OpenCV Contrib:

```
OPENCV_EXTRA_MODULES_PATH = C:/opencv_build/opencv_contrib/modules
```

MOST IMPORTANT SETTINGS:

```
BUILD_SHARED_LIBS = ON           # Critical for DLLs!
BUILD_opencv_world = ON          # One big DLL
WITH_GSTREAMER = ON              # Our main goal
BUILD_opencv_gapi = OFF          # Problematic, turn off!
```

For performance:

```
BUILD_TESTS = OFF
BUILD_PERF_TESTS = OFF
BUILD_EXAMPLES = OFF
CMAKE_BUILD_TYPE = Release
```

### Manual GStreamer Settings (with Add Entry)

When CMake can't find GStreamer, add manually with Add Entry button:

```
GSTREAMER_DIR = C:/gstreamer/1.0/msvc_x86_64
GSTREAMER_INCLUDE_DIR = C:/gstreamer/1.0/msvc_x86_64/include/gstreamer-1.0
GSTREAMER_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/gstreamer-1.0.lib
GSTREAMER_APP_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/gstapp-1.0.lib
GSTREAMER_BASE_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/gstbase-1.0.lib
GSTREAMER_VIDEO_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/gstvideo-1.0.lib
GLIB2_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/glib-2.0.lib
GOBJECT2_LIBRARY = C:/gstreamer/1.0/msvc_x86_64/lib/gobject-2.0.lib
```

### Successful Configure Result

After the second configure, you should see:

```
Video I/O:
    GStreamer:                   YES (1.24.8) - SUCCESS!
      base:                      YES
      video:                     YES
      app:                       YES
```

## Build Process and Errors I Faced

### First Build Error: BUILD_SHARED_LIBS=OFF

**Error:** When I built as static library, Python wrapper couldn't find DLLs.

```bash
cmake --build . --config Release --target opencv_python3
```

**Result:**

```
ImportError: DLL load failed while importing cv2: The specified module could not be found.
```

**Solution:** Reopened CMake and set `BUILD_SHARED_LIBS = ON`.

### Second Build Error: GAPI Chrono Issue

With OpenCV 4.10.0, I got this error:

```
gstreamersource.cpp(234,39): error C2039: 'system_clock': is not a member of 'std::chrono'
```

**Solution:**
- `BUILD_opencv_gapi = OFF`
- Switch to OpenCV 4.9.0

### Successful Build

```bash
# Clean build
Remove-Item "C:\opencv_build\build\lib\Release\*.lib" -Force -ErrorAction SilentlyContinue

# Python module
cmake --build . --config Release --target opencv_python3

# Full build  
cmake --build . --config Release --target ALL_BUILD
```

Success indicators:

```
opencv_world.vcxproj -> C:\opencv_build\build\bin\Release\opencv_world490.dll
opencv_python3.vcxproj -> C:\opencv_build\build\lib\python3\Release\cv2.cp312-win_amd64.pyd
```

## Testing and Validation

### Basic OpenCV Test

```python
import os
# Add DLL directories to PATH
os.add_dll_directory('C:/opencv_build/build/bin/Release')
os.add_dll_directory('C:/gstreamer/1.0/msvc_x86_64/bin')

import sys
sys.path.insert(0, 'C:/opencv_build/build/lib/python3/Release')

import cv2
print('OpenCV Version:', cv2.__version__)

# Check GStreamer
build_info = cv2.getBuildInformation()
if 'GStreamer:' in build_info and 'YES' in build_info:
    print('GStreamer: SUCCESS!')
else:
    print('GStreamer: NOT FOUND!')
```

Expected Output:

```
OpenCV Version: 4.9.0
GStreamer: SUCCESS!
```

### GStreamer Pipeline Test

```python
# Test pipeline
cap = cv2.VideoCapture('videotestsrc num-buffers=5 ! videoconvert ! appsink', cv2.CAP_GSTREAMER)
if cap.isOpened():
    print('GStreamer Pipeline WORKING!')
    ret, frame = cap.read()
    if ret:
        print('Frame read:', frame.shape)
    cap.release()
```

### RTSP Test

```python
# Real RTSP stream test
rtsp_url = "rtsp://your-camera-ip:554/stream"
pipeline = f"rtspsrc location={rtsp_url} latency=200 ! rtph264depay ! h264parse ! avdec_h264 ! videoconvert ! appsink"
cap = cv2.VideoCapture(pipeline, cv2.CAP_GSTREAMER)
if cap.isOpened():
    print('RTSP WORKING!')
```
