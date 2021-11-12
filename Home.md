https://mp.weixin.qq.com/s?__biz=MzI5MTM1MTQwMw==&mid=2247527838&idx=1&sn=f828a824975ac0ac6a8c7383401b8314&chksm=ec13d39adb645a8cef85e69c216b65ec080f021c0000365cfe1df891e42ec6ac9ad6cb2dd51e&mpshare=1&scene=1&srcid=1112rsFn1owi0zLoD180Ucge&sharer_sharetime=1636680896215&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.18.6007&platform=win#rd

本文提出了DROID-SLAM, 一个全新的基于深度学习的SLAM系统. DROID-SLAM通过一个深度BA层来循环迭代的更新相机位姿和像素深度值. 实验证明, DROID-SLAM比传统SLAM取得了更高的精度和鲁棒性, 在实验场景中几乎不会失败. 尽管我们只在单目视频上训练了我们的网络, 但是在测试阶段，这个网络仍然可以在双目和RGB-D视频上取得很好的表现

主要贡献
1, High Accuracy: 在TartanAir、ETH-3D、EuRoc、TUM-RGBD数据集上处于领先地位, 并且极大地超越原先方法;

2, High Robustness: 非常稳定的跟踪能力, 除了ETH-3D, 其他数据集上没有出现fail情况;

3, Strong Generalization: 虽然本文只使用单目视频训练, 但是在测试阶段直接使用双目视频和RGB-D作为输入, 仍然得到了很好的预测结果;