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
   received your registration name in an email from my store. Your registration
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
3. Copy these seven files from `tools` to your dp.kinect3 directory
   ```
   k4abt.dll
   onnxruntime.dll
   dnn_model_2_0.onnx
   cudart64_100.dll
   cublas64_100.dll
   cudnn64_7.dll
   vcomp140.dll
   ```

### Advanced GPU and Computing Setup

dp.kinect3 has three settings for compute and GPU devices

* `@skelcompute` for body tracking neural net -- default is primary GPU
* `@decodercolor` for color camera decoding -- default is CPU
* `@opencl` for all matrix processing -- default is CPU

I recommend you experiment to discover which settings meet your needs for hardware, latency, and throughput.
You can have significant performance improvements!

### Documentation

Please use the dp.kinect2 [documentation and tutorials](https://github.com/diablodale/dp.kinect2/wiki)
while I update them for dp.kinect3. Most of the technical use and data formats are the same.

Existing patches may work with only a change of the object name to (dp.kinect3).