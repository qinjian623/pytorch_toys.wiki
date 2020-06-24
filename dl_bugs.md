# 深度学习中一些不容易察觉的 Bugs


由于DL本身的性质，这些问题不会造成程序崩溃/报错等等，所以很难察觉，基本都是靠感觉，排查方法也只能靠人工一步步。一般做第一次小数据量封闭测试的时候，这些就是 check list。

这些错误也都是本人自己都经历过的，所以就是一部血泪史。后面有补充链接，可以看看更多别人的血泪史。


Nil $\approx$​ 难以觉察/准确率低下/Loss曲线不合经验

|问题|现象|检查项目|备注|
| :-------------- | -------- | ---- | ---- |
| 数据增强造成 GT数据出现错误 / label 被破坏 | Nil | 边缘情况的检查/人工可视化 ||
| 网络未初始化 | Nil          | 代码检查 |一般都是准确率很低，或者 loss 比经验值降低的慢。|
| 网络结构实现不正确 | Nil          | 代码检查/网络结构可视化 |caffe 使用 netscope / PyTorch 使用 pytorchviz；一般都是FPN/Resnet/U-Net 这些的 shortcut 连接实现错误，或者是 forward 方法里面顺序弄错了|
| Softmax 和 Loss 的交互 | 学习缓慢 | 代码检查 |注意是优化Softmax输出，还是logits输出|
| BatchNorm |评测结果抖动|代码检查|没事不要单独设置BN参数。|
| Shuffle Data |Nil|数据检查/代码检查||
| 输入范围未 norm |Nil|可视化检查||
| zero_grad, backward, step 三步缺失/顺序错误|Nil|代码检查|应该是 PyTorch 专属错误。|
| ﬁ后处理 bug |Nil|可视化检查||
| 忘记优化/弄错 一些 branch | 评测结果不对 | 代码检查 | 尤其是多任务/分支多的模型，很容易漏了一些分支或者弄混分支。 |
|训练/测试数据集污染|评测太好|代码检查/数据检查|警惕 too good to be true，轻轻松松就有个好结果，大概率是测试数据被训练了。|



## 补充资料

+ https://twitter.com/karpathy/status/1013244313327681536

这是 [Andrej Karpathy](https://twitter.com/karpathy) 的一个 twitter thread，里面也有很多人提到了各种可能的坑，但是我大概浏览了一遍，有一些应该归入调参阶段，有一些不常见。


