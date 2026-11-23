# 核心概念

## Moore's Law

相同面积芯片上的晶体管数量随时间指数增长

## The Scaling rule

在进行缩放时，要保证电场强度不变，因此，对于各个尺寸参量的缩放（假设是缩放 $k$ 倍）有如下要求：

<img src="./figures/L9_Moore's_Law_and_Scaling_1.png" width="61.8%">

## ITRS

<img src="./figures/L9_Moore's_Law_and_Scaling_2.png" width="61.8%">

图片中的technology node表示现在的时间节点，并不代表晶体管实际的尺寸。

## Economy of Scaling

如何计算单个晶体管的成本？

利用晶圆面积和单个所占面积的关系得到总数量，有效数量为总数量乘良率。然后用晶圆的成本除以有效数量就能得到单个生产成本，还应该考虑到初始的研发成本，该成本除以总生产数量等于单个初始成本。总成本等于初始成本+生产成本

## Limit of Scaling

在按照比例缩小到 $nm$ 尺度时，沟道里面只有个位数的原子，掺杂很可能因为随机原因使得几个原子的分布不均匀。

与此同时，对于光刻的精细度要求也在提高：光的半波长应当小于尺寸。但是波长过小的光穿透深度很小，衍射效应显著，导致需要通过精细的反射镜才能实现。

## Scaling Effect on parasitic traits

寄生的量包含电容，电阻。

我们假设氧化层的厚度不变，那么我们计算源极的电阻、源极和沟道连接部分的电阻，以及相应源极的结电容和栅极的电阻，可以得到相应指标的关系

## Example in technology selection

相应的速度由电流除以电容主导：

$$v=\frac{I}{C_{par}+C_{ox}WL}$$

在饱和区和线性区，利用 $I$ 的公式为：

$$I_{D}=v_{sat}C_{ox}W(V_G-V_T-V_{Dsat})$$

$$I=\frac{1}{2}\mu_{eff}\frac{W}{L}C_{ox}(2(V_G-V_T)V_D-V_D^2)$$

我们可以确定出为了使得响应速度最大调整 $t_{ox}$ 的方式。