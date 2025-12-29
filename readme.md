# Hướng dẫn Cài đặt OpenCV với GStreamer và CUDA trên Conda

## 1. Cài đặt GStreamer

Chạy lệnh sau để cài đặt các thư viện GStreamer cần thiết:

```bash
sudo apt install -y \
  gstreamer1.0-tools \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav \
  libgstreamer1.0-dev \
  libgstreamer-plugins-base1.0-dev
```

**Kiểm tra cài đặt:**

```bash
gst-inspect-1.0 nvcodec
```

* **Thành công:** Nếu thấy các element `nvh264dec`, `nvh265dec`. -> **Tiếp tục bước 2.**
* **Thất bại:** Nếu báo lỗi hoặc không thấy element, vui lòng kiểm tra lại driver GPU.

---

## 2. Cài đặt Dependencies

Cài đặt các gói phụ trợ để build OpenCV:

```bash
sudo apt update
sudo apt install -y \
  build-essential cmake git pkg-config \
  libgtk-3-dev libavcodec-dev libavformat-dev libswscale-dev \
  libtbb-dev libjpeg-dev libpng-dev libtiff-dev \
  libv4l-dev libxvidcore-dev libx264-dev \
  libdc1394-dev \
  libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```

---

## 3. Tải Source Code (OpenCV & Contrib)

```bash
mkdir -p ~/opencv_gst && cd ~/opencv_gst

# Clone repository
git clone [https://github.com/opencv/opencv.git](https://github.com/opencv/opencv.git)
git clone [https://github.com/opencv/opencv_contrib.git](https://github.com/opencv/opencv_contrib.git)

# Checkout version 4.10.0
cd opencv
git checkout 4.10.0
cd ../opencv_contrib
git checkout 4.10.0
```

---

## 4. Cấu hình CMake

**Lưu ý:** Đảm bảo bạn đã kích hoạt môi trường Conda (`conda activate yolo`) trước khi chạy.

```bash
conda activate yolo
cd ~/opencv_gst/opencv
rm -rf build
mkdir build && cd build

cmake -D CMAKE_BUILD_TYPE=RELEASE \
  -D CMAKE_INSTALL_PREFIX="$CONDA_PREFIX" \
  -D OPENCV_EXTRA_MODULES_PATH=~/opencv_gst/opencv_contrib/modules \
  -D WITH_GSTREAMER=ON \
  -D WITH_FFMPEG=ON \
  -D WITH_CUDA=ON \
  -D CUDA_ARCH_BIN="8.6" \
  -D OPENCV_DNN_CUDA=ON \
  -D BUILD_opencv_python3=ON \
  -D PYTHON3_EXECUTABLE="$CONDA_PREFIX/bin/python" \
  -D OPENCV_PYTHON3_INSTALL_PATH="$CONDA_PREFIX/lib/python3.10/site-packages" \
  -D WITH_NVCUVID=OFF \
  -D WITH_NVCUVENC=OFF \
  -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D BUILD_EXAMPLES=OFF \
  ..
```

---

## 5. Build và Install

Quá trình này có thể mất thời gian tùy thuộc vào cấu hình máy.

```bash
cmake --build . -j"$(nproc)"
cmake --install .
```

---

## 6. Kiểm tra (Test)

Chạy đoạn script Python sau để xác nhận OpenCV đã nhận đúng version và build info:

```python
import cv2

print("cv2 file:", cv2.__file__)
print("OpenCV Version:", cv2.__version__)

# In thông tin build để kiểm tra GStreamer và CUDA
info = cv2.getBuildInformation()
print(info)
```