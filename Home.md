https://mp.weixin.qq.com/s?__biz=MzI5MTM1MTQwMw==&mid=2247527838&idx=1&sn=f828a824975ac0ac6a8c7383401b8314&chksm=ec13d39adb645a8cef85e69c216b65ec080f021c0000365cfe1df891e42ec6ac9ad6cb2dd51e&mpshare=1&scene=1&srcid=1112rsFn1owi0zLoD180Ucge&sharer_sharetime=1636680896215&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.18.6007&platform=win#rd

背景：SLAM系统⼤都使⽤BA来进⾏优化，它⽐传统的滤波⽅法具有更⾼的精度和实⽤性。它还有⼀个
优点是，使得SLAM系统易于修改以利⽤不同的传感器。例如，ORB-SLAM3⽀持单⽬、双⽬、RGB-D
和IMU传感器。但是，这些经典⼏何⽅法SLAM系统仍然缺乏许多实际应⽤所需的鲁棒性。例如特征轨
迹丢失、优化算法发散和漂移累积等。对于这些问题，深度学习已经成为⼀种重要的解决⽅案。
DROID-SLAM通过密集BA层反复迭代更新相机姿态和像素深度。⼤量的实验表明，该SLAM系统具有⾼
精度、⾼鲁棒性、强通⽤性等优点。在具有挑战性的基准数据集上，该SLAM系统⼤⼤超越了现有的经
典或基于学习的SLAM系统。
DROID-SLAM的强⼤性能和通⽤性是由其“可微的循环优化启发设计”（DifferentiableRecurrent
Optimization-InspiredDesign,DROID）实现的。DROID是⼀种端到端可微架构，结合了经典⽅法和
深度⽹络的优点。它建⽴在RAFT光流的基础之上，引⼊了两项关键创新：
1. RAFT迭代更新光流，DROID-SLAM迭代更新相机姿态和深度。RAFT在两个帧上运⾏，DROIDSLAM的更新可以应⽤于任意数量的帧上，从⽽实现所有相机姿态和深度图的联合全局优化，这对
于最⼩化⻓轨迹和回环的漂移⾄关重要。
2. DROID-SLAM中相机姿态和深度图的每次更新都由可微稠密BA层⽣成，该层计算相机姿态和逐像素
深度的⾼斯-⽜顿更新，以最⼤限度地提⾼其与当前光流估计的兼容性。该DBA层利⽤⼏何约束，提
⾼精度和鲁棒性，并使单⽬系统能够处理双⽬或RGB-D输⼊⽽⽆需再次进⾏训练。

本文提出了DROID-SLAM, 一个全新的基于深度学习的SLAM系统. DROID-SLAM通过一个深度BA层来循环迭代的更新相机位姿和像素深度值. 实验证明, DROID-SLAM比传统SLAM取得了更高的精度和鲁棒性, 在实验场景中几乎不会失败. 尽管我们只在单目视频上训练了我们的网络, 但是在测试阶段，这个网络仍然可以在双目和RGB-D视频上取得很好的表现

主要贡献
1, High Accuracy: 在TartanAir、ETH-3D、EuRoc、TUM-RGBD数据集上处于领先地位, 并且极大地超越原先方法;

2, High Robustness: 非常稳定的跟踪能力, 除了ETH-3D, 其他数据集上没有出现fail情况;

3, Strong Generalization: 虽然本文只使用单目视频训练, 但是在测试阶段直接使用双目视频和RGB-D作为输入, 仍然得到了很好的预测结果;