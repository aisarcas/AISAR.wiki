# Welcome to the AISAR wiki!

AISAR is a Python package for InSAR (Interferometric Synthetic Aperture Radar) time series analysis. It reads stack of orginal SLC data, and produces three dimensional (2D in space and 1D in time) ground displacement.

前期的所有代码都基于gamma来构建，从原始的SLC到时间序列
后期将提供isce stripmapstack 和topstack的支持

## isce stack支持的方式包括两种：

### 第一种是利用isce stack直接生成配准好的rslc和rslc.par，后续的数据处理采用我们已经开发好的软件

### 第二种是 stripmapstack+mintpy和topstack+mintpy，其中topstack+mintpy就是rsmas_insar，而stripmapstack+mintpy这部分可以通过组合:
https://github.com/insarlab/MintPy/blob/master/mintpy/process_isce_stack.py负责干涉数据的批处理
https://github.com/insarlab/MintPy/blob/master/mintpy/split_jobs.py负责并行运算，job的提交，只要结合服务器的并行运算条件改写就行