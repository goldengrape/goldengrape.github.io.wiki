* [全文](https://arxiv.org/pdf/1805.04272.pdf)
* 技巧关键:

>In order to do that, we choose N0 numbers out of sequence S randomly, which is called the training sequence A, $ A = {a_1, a_2, · · · , a_{N0}} $ . This training sequence A should share a similar probability distribution to the distribution of the whole sequence S. A is sorted using the conventional comparison sorting algorithm to get a fully sorted sequence A', consequently 
a'_i >= a'_{i+1} for any a'_i , a'_{i+1} ∈ A'. Take a'_i as the input that ranks i in A', i/N0 as the output, the correspondence between i/N0 and a'_i can then be considered as a cumulative distribution function F(x; N0) of sequence A. In fact, F(x; N0) is an approximate function of the distribution function F(x; N) of the whole sequence S. Now, the sorting problem has been transformed into a fitting problem of distribution function

也就是说用一个子序列A', 来拟合累计概率分布函数. 这样把排序问题变成了一个拟合问题.

使用了GVM,  General Vector Machine (GVM), which is a 3-layer neural network and has only 1 hidden layer.

$$ 
y _ { i } = \sum _ { j = 1 } ^ { M } w _ { 2 j } \exp \left( - \left( \beta _ { j } \left( w _ { 1 j } x _ { i } - b _ { j } \right) \right) ^ { 2 } \right)
$$

可以训练出一个3层单隐藏层的神经网络, 输入X_i, 得到实数Y_i, 代表排序位置.

如果强令具有单调性, 加入f0这个nonlinear activation function, 并且加入约束条件.
$$
y _ { i } = \sum _ { j = 1 } ^ { M } w _ { 2 j } \cdot f _ { 0 } \left( \beta _ { j } \left( w _ { 1 j } x _ { i } - b _ { j } \right) \right)
$$
$$
\begin{aligned} d y _ { i } = & \sum _ { j = 1 } ^ { m } w _ { 1 j } w _ { 2 j } \beta _ { j } \cdot d f _ { 0 } \left( \beta _ { j } \left( w _ { 1 j } x _ { i } - b _ { j } \right) \right) \leq 0 \\ & \forall x _ { i } \in [ - \infty , + \infty ] \end{aligned}
$$

reddit上评价很糟糕啊:)
https://www.reddit.com/r/MachineLearning/comments/8jjnup/r_an_on_sorting_algorithm_machine_learning_sorting/
