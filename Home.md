<img align="right" src="https://user-images.githubusercontent.com/679350/92308029-f2755800-ef9a-11ea-9e80-d133662376d1.jpg" alt="Kinect 3"/>

dp.kinect3 is a plugin for the [Cycling '74 Max](https://cycling74.com/) development environment to use your [Microsoft Azure Kinect](https://azure.microsoft.com/en-us/services/kinect-dk/) sensor (the 3rd generation Kinect) on your Windows PC.

### Hardware and Download Requirements 

* [Cycling74 Max requirements](https://cycling74.com/products/max)
* [Microsoft's Kinect requirements](https://docs.microsoft.com/en-us/azure/kinect-dk/system-requirements)
* Windows 10 April 2018 (Version 1803, OS Build 17134) release (64-bit) or newer

The Azure Kinect sensor does not have a shared driver from Microsoft that all applications use.
This new approach by Microsoft requires all applications to install their own files. I split
the downloads into two groups:

* dp.kinect3 files that I create and test. All features
  of dp.kinect3 _except body tracking_ will work with
  only these files. Usually, new features and bugfixes need
  only these files. This download is ~11 MB
* Microsoft body tracking neural net files that Microsoft
  creates and tests. These will change less often.
  This download is ~430 MB. I defer to Microsoft to
  distribute its own files.

### Setup

1. Install [Cycling'74 Max](https://cycling74.com/downloads/) version 6.1.9 or newer (64-bit)
2. Download dp.kinect3 from <https://hidale.com/shop/dp-kinect3/>
3. [Decompress](https://support.microsoft.com/en-us/help/14200/windows-compress-uncompress-zip-files)
   all the files in this download into an empty directory for dp.kinect3
4. Next, you must register dp.kinect3

### Register

1. You can evaluate dp.kinect3 with my usual two week free trial. If you want to use it after trying it,
   please visit <https://hidale.com/shop/dp-kinect3/> to purchase a license.
2. Open the example patch or help file included within the dp.kinect3 download.
3. Click the top-left `Register` tab.
4. Type your registration name in the field beside the register button. You
   received your registration name in an email from my store. Hint: your registration
   name is usually not your email address.
5. Click the register button and use the dialog box that appears to select
   your dp.kinect3 registration key (.dpreg file)
6. You will see a successful registration in the Max console window

### Body Tracking Setup

Follow these three steps if you want the body tracking feature.

1. Download and install Microsoft's
   [Body Tracking SDK 1.1.0](https://docs.microsoft.com/en-us/azure/kinect-dk/body-sdk-download).
   Note the install directory; often `"C:\Program Files\Azure Kinect Body Tracking SDK"`
2. Navigate into the SDK install directory, then the `tools` subdirectory,
   e.g. `"C:\Program Files\Azure Kinect Body Tracking SDK\tools"`
3. Copy these seven required files from `tools` to your dp.kinect3 directory
   ```
   k4abt.dll
   cudart64_110.dll
   cufft64_10.dll
   cublas64_11.dll
   cublasLt64_11.dll
   cudnn64_8.dll
   onnxruntime.dll
   onnxruntime_providers_shared.dll
   directml.dll
   dnn_model_2_0_lite_op11.onnx
   ```
4. Optional. Copy the slightly more accurate `dnn_model_2_0_op11.onnx` model file
   from `tools` to the dp.kinect3 directory
5. Optional. Copy these CUDA files from `tools` to the dp.kinect3 directory
   ```
   cudnn_cnn_infer64_8.dll
   cudnn_ops_infer64_8.dll
   ```
6. Optional. Copy these Tensor Runtime files from `tools` to the dp.kinect3 directory.
   Microsoft acknowledges a memory leak in these <https://github.com/microsoft/Azure-Kinect-Sensor-SDK/issues/1576>
   ```
   cudnn_cnn_infer64_8.dll
   cudnn_ops_infer64_8.dll
   onnxruntime_providers_tensorrt.dll
   nvrtc64_111_0.dll
   nvrtc-builtins64_111.dll
   nvinfer.dll
   nvinfer_plugin.dll
   myelin64_1.dll
   ```

### Advanced GPU and Computing Setup

dp.kinect3 has three settings for compute and GPU devices

* `@skelcompute` for body tracking neural net -- default is primary GPU
* `@decodercolor` for color camera decoding -- default is CPU
* `@opencl` for all matrix processing -- default is CPU

I recommend you experiment to discover which settings meet your needs for hardware, latency, and throughput.
You can have significant performance improvements!

##### OpenCL computation

Some image processing may be done on your GPU or accelerator if your device and drivers
support OpenCL v1.2. Your peformance may be better or worse; depends on specific
hardware and image processing you choose.

The default is off; do not use OpenCL. You can enable `@opencl 1` or disable `@opencl 0`.
dp.kinect3 will use your default OpenCL device when you enable OpenCL.

* View your default OpenCL device at the `@opencl` attribute; e..g with an (attrui) or
  the Max Inspector and look at the description at index 1. All compatible OpenCL devices
  are listed.
* You can change the `@opencl 1` default by setting the `OPENCV_OPENCL_DEVICE`
  environment variable in Windows
  <https://github.com/opencv/opencv/wiki/OpenCL-optimizations#opencv-opencl-configuration-options>
  ```
  <Platform>:<CPU|GPU|ACCELERATOR|nothing=GPU/CPU>:<DeviceName or ID>

  Examples:
      Intel:GPU:
      :GPU:1
      AMD::Tahiti
      Intel:CPU:
      NVIDIA:GPU:0
  ```

##### NVIDIA color decoder

The ZIP download contains four files for the NVIDIA color decoder. When you do
not have an NVIDIA gpu or do not use the NVIDIA color decoder `@decodercolor nvidia`
then you can remove these files. It is your choice.

```
nppc64_10.dll
nppicc64_10.dll
nppidei64_10.dll
nvjpeg64_10.dll
```

### Documentation

Please use the dp.kinect2 [documentation and tutorials](https://github.com/diablodale/dp.kinect2/wiki)
while I update them for dp.kinect3. Most of the technical use and data formats are the same.

Existing patches may work with only a change of the object name to (dp.kinect3).