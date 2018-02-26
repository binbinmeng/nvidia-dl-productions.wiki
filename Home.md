
# 一.TensorRT原理介绍
   ![](https://github.com/binbinmeng/nvidia-dl-productions/blob/master/tensorrt/images/pasted-image-0-12-e1512971301482-1024x493.png)
   从图中可以看出，TRT（TensorRT的简称）的优化包含五大部分：Layer&Tensor Fusion, Kernal Auto-Tuning, Multi-stream Execution, Dynamic Tensor Memory, Precision Calibration。下面就着重从这五个方面进行介绍。
   ## Layer&Tensor Fusion