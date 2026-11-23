# 核心概念

## Short Channel MOSFET design

制造MOSFET时，我们最期望的是其作为开关控制电流通断的能力。对于比较短的MOSFET它很容易被 $V_D$ 影响导致如下图情况发生：

<img src="./figures/L10_Short_Channel_MOSFET_1.png" width="61.8%">

所以人们要让栅极电压尽可能多地作用在体端。因此，需要满足：

1. $C_{ox}$ 尽可能地大

2. 与栅极电容串联的耗尽区电容尽可能大

3. 漏极和体端的接触电容尽可能小

对应减少氧化层厚度，增加耗尽区掺杂，减少沟道深度。

## Threshold Voltage Scaling

<img src="./figures/L10_Short_Channel_MOSFET_2.png" width="61.8%">

减小或者增大阈值电压 $V_T$ 可以使得 $I-V_G$ 特性曲线向左/向右平移。

然而，如果只是减小 $V_T$ 那么在电压等于0时的电流比较大，漏电较严重（原来的 1000倍）。所以利用亚阈值区电流的表达式：

$\log I=\frac{qV}{nkT}+\log I_0$ 我们希望通过减小 $n$ 的方式增大斜率，即让 $I$ 随之电压减小减小的更快。利用 $n=\frac{C_D}{C_{ox}}+1$

由于 $C_D$ 因为上面一节的原因不能做太小，所以主要是通过增加 $C_{ox}$

## Source or drain charge sharing

$V_T$ 本身会随着沟道长度的减小逐渐变小，原因是沟道两端会和 n+ 型硅形成耗尽区，即原本就有耗尽区。当沟道长度很小时，这个耗尽区对于体端的边缘的拉低效果不可忽略。所以表达式改为：

$$V_T=2\phi_B+V_{FB}+\frac{Q_B}{C_{ox}}(1-\frac{\Delta L}{L})$$

## Drain induced barrier lowering

当施加的 $V_D$ 比较高时，会使得体端的高电位长度更短，由于沟道长度减小, $V_T$ 也减小，导致 $I-V_G$ 曲线向左平移。漏电现象严重。

为了避免 $V_D$ 产生的沟道有效长度变化，应当减小 n+ 和体端水平方向的接触电容，同时增加栅极方向的电容。

## Punch Through

如果施加 $V_D$ 太大以至于超过使得体和漏极的耗尽区延申达到源极和体时，体端就会失去对于电流的控制。

<img src="./figures/L10_Short_Channel_MOSFET_3.png" width="61.8%">