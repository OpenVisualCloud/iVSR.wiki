## Welcome to the iVSR wiki!

iVSR aims to facilitate AI media processing with exceptional quality and performance on Intel's hardware.

iVSR offers a patch-based, heterogeneous, multi-GPU, and multi-algorithm solution, harnessing the full capabilities of Intel's CPUs and GPUs. And iVSR is adaptable for deployment on a single device, a distributed system, cloud infrastructure, edge cloud, or K8S environment.

## Visual Comparison of VSR output

The figure below presents a comparative visual analysis of the outputs from the selected models. The images chosen are from various clips, each representing unique and distinctive characteristics that are crucial for evaluating the models. The Lanczos algorithm is included as a baseline for reference, serving as a minimum threshold for these models. Overall, the outputs of Lanczos algorithm generates blurred output with compression artifacts, making it unappealing.

<div align=center>
<img src="./imgs/wind_and_nature.png" width = 100% height = 100% />
<img src="./imgs/BarScene1.png" width = 100% height = 100% />
<img src="./imgs/RitualDance_1.png" width = 100% height = 100% />
<img src="./imgs/CosmosLaundromat_crf31.png" width = 100% height = 100% />
<img src="./imgs/Meridian-1.png" width = 100% height = 100% />
</div>
&nbsp;&nbsp;&nbsp;&nbsp;(a) Lanczos&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(b) Enhanced RAISR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(c) EDSR&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(d) Real-ESRGAN&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(e) TSENet

## How to Contribute
We welcome community contributions to the Open Visual Cloud iVSR repository. If you have an idea how to improve the product, please share it with us doing the following steps:

Make sure you can build the product and run tests according to the readme guide on your system. 

If you have any questions or comments, please provide the information at https://github.com/OpenVisualCloud/iVSR/issues. 

In case of any feature, provide a relevant unit test and Submit a pull request at https://github.com/OpenVisualCloud/iVSR/pulls We will review your contribution and, if any additional fixes or modifications are necessary, may give some feedback to guide you. When accepted, your pull request will be merged into GitHub* repositories.
