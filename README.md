# Android 14 虚拟相机HAL

这是一个修改后的Android V4L2相机HAL，支持从FIFO管道读取视频数据作为虚拟相机源。

## 功能特性

- 支持从FIFO读取预处理的视频帧
- 兼容标准的V4L2相机HAL接口
- 支持NV12格式，1920x1080分辨率，15fps
- 可以与真实的V4L2相机设备共存

## 系统要求

- Android 14
- 支持Camera HAL 3.4
- SELinux配置允许访问FIFO路径

## 编译

### 1. 配置设备

在设备的 `device.mk` 或 `BoardConfig.mk` 中添加：

```makefile
USE_CAMERA_V4L2_HAL := true
```

### 2. 复制代码

将此代码放置在Android源码树中：

```bash
# 例如放在以下路径
hardware/libhardware/modules/camera/
```

### 3. 编译HAL模块

```bash
cd $ANDROID_BUILD_TOP
source build/envsetup.sh
lunch <your_device>
mmm hardware/libhardware/modules/camera/3_4
```

编译完成后会生成 `camera.v4l2.so`

## 使用方法

### 1. 准备视频文件

将视频文件放到设备上：

```bash
adb shell mkdir -p /sdcard/cam
adb push your_video.mp4 /sdcard/cam/1.mp4
```

### 2. 推送ffmpeg

将ffmpeg推送到设备：

```bash
adb push ffmpeg /data/local/tmp/
adb shell chmod +x /data/local/tmp/ffmpeg
```

### 3. 创建视频注入脚本

创建脚本 `/data/local/tmp/cm/cpie.sh`：

```bash
#!/system/bin/sh

FIFO="/data/misc/camera/ff"
VIDEO="/sdcard/cam/1.mp4"
FFMPEG="/data/local/tmp/ffmpeg"

# 创建目录
mkdir -p /data/misc/camera
restorecon -R /data/misc/camera

# 创建FIFO
if [ ! -p "$FIFO" ]; then
    rm -f "$FIFO" 2>/dev/null
    mkfifo "$FIFO"
    chown cameraserver:cameraserver "$FIFO"
    chmod 666 "$FIFO"
    restorecon "$FIFO"
fi

# 使用ffmpeg处理视频并输出到FIFO
"$FFMPEG" -stream_loop -1 -re -y \
  -i "$VIDEO" \
  -filter_complex "
    [0:v]fps=15,setsar=1,transpose=1, \
    scale=w=1920:h=1080:force_original_aspect_ratio=decrease:flags=bilinear, \
    scale=w='trunc(iw*1.0/2)*2':h='trunc(ih*1.0/2)*2':flags=bilinear[vid]; \
    color=s=1920x1080:c=black[bg]; \
    [bg][vid]overlay=x='(W-w)/2':y='(H-h)/2':shortest=1[out]
  " \
  -map "[out]" -r 15 -pix_fmt nv12 -f rawvideo "$FIFO"
```

### 4. 配置SELinux (如果需要)

如果遇到权限问题，可能需要配置SELinux策略：

```bash
# 临时关闭SELinux (仅用于测试)
adb shell setenforce 0

# 或者添加适当的SELinux策略
```

### 5. 启动虚拟相机

```bash
# 1. 确保相机服务已停止
adb shell stop cameraserver

# 2. 启动视频注入脚本 (后台运行)
adb shell "su -c 'sh /data/local/tmp/cm/cpie.sh' &"

# 3. 等待几秒让FIFO准备好

# 4. 启动相机服务
adb shell start cameraserver

# 5. 查看日志
adb logcat | grep -E "V4L2|Camera"
```

### 6. 测试相机

使用Android相机应用或测试工具测试虚拟相机：

```bash
# 查看可用相机数量
adb shell dumpsys media.camera | grep "Number of cameras"

# 使用系统相机应用测试
# 虚拟相机通常是ID 0
```

## 配置说明

虚拟相机配置在 `camera/3_4/v4l2_wrapper.cpp` 中：

```cpp
#define VIRTUAL_CAMERA_FIFO "/data/misc/camera/ff"
#define VIRTUAL_CAMERA_WIDTH 1920
#define VIRTUAL_CAMERA_HEIGHT 1080
#define VIRTUAL_CAMERA_FPS 15
#define VIRTUAL_CAMERA_FORMAT V4L2_PIX_FMT_NV12
```

如需修改分辨率、帧率或格式，请修改这些宏定义并重新编译。

## 工作原理

1. **初始化**: HAL启动时检查FIFO `/data/misc/camera/ff` 是否存在
2. **连接**: 如果FIFO存在，创建虚拟相机设备（通常是camera ID 0）
3. **读取**: 当应用请求帧时，从FIFO读取1920x1080 NV12格式的原始数据
4. **处理**: 将读取的数据复制到相机缓冲区，支持格式转换
5. **输出**: 将帧数据返回给应用

## 故障排查

### 相机服务无法启动

检查日志：
```bash
adb logcat -s V4L2Wrapper:V V4L2CameraHAL:V
```

### FIFO权限问题

```bash
adb shell su -c "ls -lZ /data/misc/camera/ff"
# 应该显示：prw-rw-rw- cameraserver cameraserver
```

### 视频卡顿或无画面

1. 确保ffmpeg正在运行：
```bash
adb shell ps | grep ffmpeg
```

2. 检查FIFO是否有数据：
```bash
adb shell "su -c 'ls -l /data/misc/camera/ff'"
```

3. 验证视频格式正确（必须是NV12, 1920x1080）

### SELinux拒绝访问

```bash
# 查看SELinux拒绝日志
adb shell dmesg | grep avc

# 临时禁用SELinux测试
adb shell setenforce 0
```

## 注意事项

1. **FIFO路径**: 必须使用 `/data/misc/camera/ff`，或修改代码中的路径
2. **权限**: FIFO必须允许cameraserver读取
3. **格式匹配**: ffmpeg输出格式必须与HAL配置一致（NV12, 1920x1080）
4. **帧率**: 建议使用15fps以减少处理负担
5. **启动顺序**: 必须先启动ffmpeg，再启动cameraserver

## 技术细节

### 修改的文件

- `camera/3_4/v4l2_wrapper.h`: 添加虚拟相机标志
- `camera/3_4/v4l2_wrapper.cpp`: 实现FIFO读取逻辑
- `camera/3_4/v4l2_camera_hal.cpp`: 在启动时检测并添加虚拟相机

### 关键修改点

1. **Connect()**: 使用O_RDONLY打开FIFO而不是O_RDWR打开设备
2. **StreamOn/Off()**: 虚拟相机跳过ioctl调用
3. **EnqueueRequest()**: 简化缓冲区管理
4. **DequeueRequest()**: 从FIFO读取完整帧数据（1920x1080x1.5字节）
5. **RequestBuffers()**: 直接分配内存而不是请求驱动

## 许可证

基于Android Open Source Project (AOSP) Camera HAL
Apache License 2.0
