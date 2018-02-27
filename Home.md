
# 一.TensorRT原理介绍
   ![](https://github.com/binbinmeng/nvidia-dl-productions/blob/master/tensorrt/images/pasted-image-0-12-e1512971301482-1024x493.png)
   从图中可以看出，TRT（TensorRT的简称）的优化包含五大部分：Layer&Tensor Fusion, Kernal Auto-Tuning, Multi-stream Execution, Dynamic Tensor Memory, Precision Calibration。下面就着重从这五个方面进行介绍。
   ## 1. Layer&Tensor Fusion
   以一个具有多个卷积和激活操作的神经网络为例：
   ### Orignal Network  
   ![](https://github.com/binbinmeng/nvidia-dl-productions/blob/master/tensorrt/images/network_optimization-624x369.png)
   ### Vertical Fusion
   ![](https://github.com/binbinmeng/nvidia-dl-productions/blob/master/tensorrt/images/network_vertical_fusion-624x374.png)
   ### Horizontal Fusion
   ![](https://github.com/binbinmeng/nvidia-dl-productions/blob/master/tensorrt/images/network_horizontal_fusion-624x379.png)
   ## 2. Kernal Auto-Turning
   [Multi-Kernel Auto-Tuning on GPUs: Performance and Energy-Aware Optimization](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7092758)

   [Autotuning GPU Kernels via Static and Predictive Analysis](https://arxiv.org/pdf/1701.08547.pdf)
   ## 3. Multi-stream Execution
   

   
