<img align="right" src="https://user-images.githubusercontent.com/679350/92308029-f2755800-ef9a-11ea-9e80-d133662376d1.jpg" alt="Kinect 3"/>

dp.kinect3 is a plugin for the [Cycling '74 Max](https://cycling74.com/) development environment to use your [Microsoft Azure Kinect](https://azure.microsoft.com/en-us/services/kinect-dk/) sensor (the 3rd generation Kinect) on your Windows PC.

Microsoft has failed to provide reliable and consistent updates to their drivers and software.
You may encounter minor faults in dp.kinect3. Our attempts to improve are hindered by
Microsoft's lack of progress and communication.
<https://github.com/microsoft/Azure-Kinect-Sensor-SDK/issues/1824>

Luxonis is an better sensor alternative...

[Luxonis](https://shop.luxonis.com/) has a wide variety of depth and AI sensors.
They demonstrate the ability to deliver, iterate and improve, and partner with the community.
I have a plugin that works with these sensors. You can learn more at <https://hidale.com/shop/dp.oak>.

### Hardware and Download Requirements 

* [Cycling74 Max requirements](https://cycling74.com/products/max)
* [Microsoft's Kinect requirements](https://docs.microsoft.com/en-us/azure/kinect-dk/system-requirements)
* Windows 10 April 2018 (Version 1803, OS Build 17134) release (64-bit) or newer

The Azure Kinect sensor does not have a shared driver from Microsoft that all applications use.
This approach by Microsoft requires customers to install their own files. There are three main groups:

* dp.kinect3 files that I create and test. Most features _except body tracking_  work
  with only these files. ~19 MB download
* Microsoft body tracking files that Microsoft creates and tests. ~430 MB download
* NVidia drivers and files to run body tracking with CUDA and cnDNN apis. ~4 GB download

### Setup

1. Install [Cycling'74 Max](https://cycling74.com/downloads/) version 6.1.9 or newer (64-bit)
2. Download dp.kinect3 from <https://hidale.com/shop/dp-kinect3/>
3. [Decompress](https://support.microsoft.com/en-us/help/14200/windows-compress-uncompress-zip-files)
   all the files in this download into an empty directory for dp.kinect3
4. Next, you must register dp.kinect3

### Register

1. You can evaluate dp.kinect3 with a two week free trial. If you want to use
   it after trying it, please visit <https://hidale.com/shop/dp-kinect3/> to purchase a license.
2. Open the example patch or help file included within the dp.kinect3 download.
3. Click the top-left `Register` tab.
4. Type your registration name in the field beside the register button. You
   received your registration name in an email from my store. Hint: your registration
   name is usually _not your email address_.
5. Click the register button and use the dialog box that appears to select
   your dp.kinect3 registration key (.dpreg file)
6. You will see a successful registration in the Max console window

### Body Tracking Setup

1. Download and install Microsoft's
   [Body Tracking SDK 1.1.2](https://docs.microsoft.com/en-us/azure/kinect-dk/body-sdk-download).
   Note the install directory; often `"C:\Program Files\Azure Kinect Body Tracking SDK"`
2. Navigate into the SDK install directory, then the `tools` subdirectory,
   e.g. `"C:\Program Files\Azure Kinect Body Tracking SDK\tools"`
3. Copy these files from `sdk\windows-desktop\amd64\release\bin` to your dp.kinect3 directory
   ```
   k4abt.dll
   dnn_model_2_0_lite_op11.onnx
   dnn_model_2_0_op11.onnx      <- slightly more accurate
   ```

### Optional NVIDIA-only Body Tracking with CUDA and TensorRT

This is optional and for unusual situations. Your NVIDIA GPU already
works with the DirectML support built into dp.kinect3.
During body tracking testing, these optional CUDA and TensorRT providers
performed the same or _worse_ than DirectML. Please note, the total
download size for these is ~4 GB.

For CUDA or TensorRT follow these steps

1. Download the optional-nvidia-addons.zip from <https://hidale.com/shop/dp-kinect3/#download>
2. Copy these files within the ZIP download to the dp.kinect3 directory
   ```
   onnxruntime_providers_shared.dll
   onnxruntime_providers_cuda.dll
   zlibwapi.dll
   ```
3. Download NVIDIA CUDA v11.4.4 for Windows x64. Typical filename `cuda_11.4.4_472.50_windows`
4. Copy these CUDA files from `bin` folder to the dp.kinect3 directory
   ```
   cudart64_110.dll
   cufft64_10.dll
   cublas64_11.dll
   cublasLt64_11.dll
   ```
5. Download NVIDIA cuDnn v8.4.1.50 for CUDA 11.4-11.6 for Windows x64. Typical filename `cudnn-windows-x86_64-8.4.1.50_cuda11.6`
6. Copy these cuDNN files from `bin` to the dp.kinect3 directory
   ```
   cudnn64_8.dll
   cudnn_cnn_infer64_8.dll
   cudnn_ops_infer64_8.dll
   ```

For TensorRT, first follow the CUDA steps above. Then follow these steps

1. Copy these additional files within the optional-nvidia-addons.zip download
   to the dp.kinect3 directory
   ```
   onnxruntime_providers_tensorrt.dll
   ```
2. Copy these additional CUDA files from `bin` folder to the dp.kinect3 directory
   ```
   nvrtc64_112_0.dll
   nvrtc-builtins64_114.dll
   ```
3. Download NVIDIA TensorRT v8.4.1.5 for CUDA 11.4-11.6 and cuDNN 8.4 for Windows x64.
   Typical filename `TensorRT-8.4.1.5.Windows10.x86_64.cuda-11.6.cudnn8.4`
4. Copy these Tensor Runtime files from `lib` to the dp.kinect3 directory
   ```
   nvinfer.dll
   nvinfer_plugin.dll
   nvinfer_builder_resource.dll
   ```

### Advanced Computing Setup

The plugin has settings for compute and GPU devices

* `@opencl` for all matrix processing -- default is CPU
* `@skelcompute` for body tracking neural net -- default is primary GPU
* `@mlcompute` for general ml neural nets -- default is DirectML
* `@decodercolor` for color camera decoding -- default is CPU

I recommend you experiment to discover which settings meet your needs for hardware,
latency, and throughput. You can have significant performance improvements! 🙂

##### OpenCL computation

Some image processing may be done on your GPU or accelerator if your device and drivers
support OpenCL v1.2. Your peformance may be better or worse; depends on specific
hardware and image processing you choose. In my experience, integrated GPUs often perform well.

OpenCL is disabled by default. You can enable `@opencl 1` or disable `@opencl 0`.
The plugin will use your default OpenCL device when you enable OpenCL.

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

##### Body Tracking

`@skelcompute` supports two arguments: compute type and device index.
The default is `directml` and device index `0`.

```
@skelcompute directml       <-- DirectML with the first gpu that is DirectML capable
@skelcompute directml 0     <-- DirectML with the first gpu that is DirectML capable
@skelcompute directml 1     <-- DirectML with the second gpu that is DirectML capable
@skelcompute cuda           <-- CUDA with the first NVIDIA gpu
@skelcompute tensor         <-- TensorRT with the first NVIDIA gpu
@skelcompute tensor_fp16    <-- TensorRT with the first NVIDIA gpu, 16-bit floating point
```

I recommend DirectML. DirectML works on all modern GPUs and performs the same or better
during testing than other options.

NVIDIA gpus often perform better with TensorRT when compared to CUDA. Please
note the following

* TensorRT body tracking with `tensor` and `tensor_fp16` may still have a slow memory leak due
  to Microsoft bug <https://github.com/microsoft/Azure-Kinect-Sensor-SDK/issues/1576>.
  Every 45 minutes: approximately 1GB is consumed, 1-2 fps slower, and a matching lag.
  The other body tracking `@skelcompute` choices `cpu`, `cuda`, and `directml`
  do not have this memory leak.
* `@skelcompute tensor_fp16` will use the Tensor Runtime and optimize the chosen body tracking model
  with 16-bit floating point calculations. It is slightly less accurate and uses less resources.
* TensorRT choices will have a **very long** first-time startup. For example, it is almost 5 minutes on
  my laptop with a RTX2070-Super gpu when I choose `tensor_fp16`. Later startups are only a few seconds.
* TensorRT caches the first-time startup optimizations at `%TEMP%\dp.kinect3\tensor.cache`.
  You or Windows can delete these cache folders. TensorRT will re-create a cache
  on the next startup.
* Each TensorRT cache folder is dependent on your Body Tracking DLLs, the body tracking model,
  the gpu, and fp16 optimization. If you change any of those, a new cache folder will be created and
  new optimizations cached. These cache folders can grow to be hundreds of megabytes.

##### Machine Learning Neural Net Computation

This is an experimental feature and is not well tested or performance optimized.
It may crash at any time!

You can now run many ONNX models using the machine learning "ml" engine that is now
integrated. Ml inference is output on the 5th outlet as a max dictionary.
(route) or (routepass) can be used to send it to other dict objects for post-processing.
Models are restricted to ONNX models that have a single input that accepts RGB or BGR, and
that output numeric data (not strings).

The color image from the sensor is the source of RGB and is always scaled to the model input's
size requirements *without* preserving aspect ratio; see `@mlcrop` and `@mlswapch` below.
SqueezeNet <https://github.com/onnx/models/tree/main/vision/classification/squeezenet> is a
model I use often during development and unit testing.

* `@mlmodel` load an ONNX model file and enable the ml feature
* `@mlcompute` is your choice of directml or cpu device; supports symbolic names
  like `@mlcompute directml intel` or `@mlcompute directml rtx`. Numbers as names need to
  be quoted like `@mlcompute directml "2070"`
* `@mlcrop` center crop input color image and keep aspect ratio
* `@mlmean` values in channel 0,1,2 (RGB) order are *subtracted* from every pixel `(pixel - mean) * scale`
* `@mlscale` is multiplied to every pixel `(pixel - mean) * scale`; often used for std deviation
* `@mlswapch` applies `@mlmean` to channels 2,1,0 *and* swaps data channels 0 and 2
  before sending to the model as input; use when your model requires BGR input

Most models require post-processing of the output. Use Max's `dict` features to access the output and
then apply your post-processing.

##### Optional NVIDIA color decoder

You can optionally enable an additional color decoder for your NVIDIA GPU.
In testing, this decoder did not show significant benefits. To enable it, follow
these steps:

1. Download the optional-nvidia-addons.zip from <https://hidale.com/shop/dp-kinect3/#download>
2. The ZIP download contains four files for this decoder. Copy them to your dp.kinect3 folder.
```
   nppc64_11.dll
   nppicc64_11.dll
   nppidei64_11.dll
   nvjpeg64_11.dll
```
3. Enable the feature with the attribute `@decodercolor nvidia`

### Documentation

<https://docs.hidale.com> has the new features. Some features are still being migrated from the good [dp.kinect2 documentation](https://github.com/diablodale/dp.kinect2/wiki#reference-documentation). Please use both until the migration is complete.

Existing patches may work with only a change of the object name to (dp.kinect3).
