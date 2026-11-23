# 核心概念

## Effect of Gate voltage on $\mu$

当施加了正栅压时，其产生的纵向方向的电场会使得电子在反型区上下来回碰撞导致迁移率下降。

## Effective vertical $\vec E$

纵向有效电场包含两个部分：下面的耗尽区产生的电场以及一半的反型区电子产生的电场（之所以是一半是因为电子的位置近似取平均值于中央）

$$E_{eff}=\frac{Q_{inv}}{2\varepsilon_{Si}}+\frac{Q_{depl}}{\varepsilon_{Si}}$$

利用近似等式： $Q_{inv}=C_{ox}(V_G-V_T); V_T=V_{FB}+2\phi_B+\frac{Q_{depl}}{C_{ox}}$

我们就可以建立 $E_{eff}$ 关于 $V_G$ 的等式关系。

## Calculating Effective $\mu$

<img src="./figures/L7_Practical_mobility_and_velocity_1.png" width="61.8%">

经过实验测量得知，$\mu_{eff}$ 和 $E_{eff}$ 存在一定的函数关系：

$$\mu_{eff}=\frac{\mu_0}{1+(\frac{E_{eff}}{E_0})^{\nu}}$$

所以 $\mu$ 可以视作是 $V_G$ 的函数，$V_G$ 越大其越小，所以实际的饱和曲线位置会比理想的更低。

## Calculating Current

<img src="./figures/L7_Practical_mobility_and_velocity_2.png" width="61.8%">

事实上，$v=\mu E$ 也只是一个近似的关系，因为电子在晶格中的运动存在速度上限 $V_{sat}$. 所以，电子的运动速度随水平电场的函数关系为

$$\begin{cases} v=\frac{\mu_{eff}E_y}{1+\frac{E_y}{E_{sat}}} & E_y<E_{sat}\\ v_{sat} & E_y>E_{sat} \end{cases}$$

特别地，在饱和电场时，$v=v_{sat}\to \frac{1}{2}\mu_{eff}E_{sat}=v_{sat}$

计算电流时我们使用

$$I_D=v(y)Q(y) \  E_y=-\frac{dV}{dy}
$$ 

就可以得到新的电流表达式了

特别地，在处于饱和区的临界状态时，要满足靠近漏极的电子速度为 $v_{sat}$，所以此时的电流表达式为：

$$I_{D}=v_{sat}C_{ox}W(V_G-V_T-V_{Dsat})$$

这时联立和上方的电流表达式，就可以得到：

$$V_{Dsat}=\frac{(V_{G}-V_{T})E_{sat}L}{(V_G-V_T)+E_{sat}L}$$

明显看到考虑了电子运动的限速之后，饱和电压有所减小。

<img src="./figures/L7_Practical_mobility_and_velocity_3.png" width="61.8%">

## Actual Pictures for V-Q distribution

考虑了限速之后，分析在进入饱和区之后的情况，由于速度一定，所以用电流相等推出反型电荷量一定。真实的图像如下

<img src="./figures/L7_Practical_mobility_and_velocity_4.png" width="61.8%">

如果考虑到体效应关于 $L$ 上分布的变化，那么只需要进行如图的修正

