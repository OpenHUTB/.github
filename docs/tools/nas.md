# 神经架构搜索（NAS）是怎么工作的？

设计一个视频分类网络时，卷积核用多大？哪些层需要池化？相隔几层的特征能否直接相加？这些选择会改变网络处理信息的方式，也会影响准确率和推理速度。神经架构搜索（Neural Architecture Search，简称 NAS）把这些设计选项交给程序，在给定的计算预算内生成、评估和比较候选架构。

## 搜索空间里有哪些选择？

**搜索空间**规定程序可以修改哪些结构。以一个简化的视频网络为例，假设某一层的空间卷积核可选 3、5 或 7，池化可选最大池化或平均池化，两层之间的跳连可选开启或关闭。每组各取一个选项，就得到一份候选架构配置。

如果各组选择可以独立组合，设第 \(j\) 组有 \(|\mathcal{O}_j|\) 个选项，共有 \(d\) 组，原始组合数就是

$$
|\mathcal{A}_{\mathrm{raw}}|
=\prod_{j=1}^{d}|\mathcal{O}_j|.
$$

这个例子里一共有 \(3\times 2\times 2=12\) 种原始组合。实际搜索还要考虑结构约束。例如，跳连两端的张量要能对齐才能相加。程序可以在生成配置时限制选项，也可以在构建网络时检查配置。增加可搜索的层数和算子会快速扩大组合数，这也是逐个训练所有候选往往代价很高的原因。

## 一套架构怎样得到分数？

架构 \(a\) 决定各层如何组织，权重 \(\theta\) 是网络中的可学习参数。一种常见的评估方法是固定候选架构，用训练集学习权重。理想的训练目标可以写成

$$
\theta^*(a)=\underset{\theta}{\arg\min}\;
\mathcal{L}_{\mathrm{train}}(a,\theta).
$$

其中 \(\mathcal{L}_{\mathrm{train}}\) 是训练损失，实际运行时通常用固定的训练轮数近似求解。权重训练完后，把验证集交给网络预测。以验证准确率作为架构评分 \(S(a)\) 为例，计算方式是

$$
S(a)=\frac{1}{n_{\mathrm{val}}}
\sum_{i=1}^{n_{\mathrm{val}}}
\mathbf{1}\{\hat y_i(a)=y_i\}.
$$

这里 \(n_{\mathrm{val}}\) 是验证样本数，\(\hat y_i(a)\) 和 \(y_i\) 分别是第 \(i\) 个样本的预测标签和真实标签。每次预测正确记 1，求平均后得到预测正确的比例。训练集用来学习候选网络的权重，验证集用来比较架构。希望估计最终模型在新数据上的表现时，可以在确定架构后再使用独立测试集。

## 搜索器怎样决定下一步？

每评估完一个候选，程序就把架构和评分记入历史。完成 \(k\) 次试验后，搜索记录可以表示为

$$
\mathcal{H}_k=\{(a_i,S(a_i))\}_{i=1}^{k}.
$$

随机搜索按设定的分布抽取候选，可以作为比较搜索效率的基线。基于模型的搜索会利用这些历史记录，估计尚未尝试的架构可能得到多少分，再决定下一步评估谁。

例如，一种贝叶斯优化策略会计算**期望改进**。设 \(S_{\mathrm{best}}\) 为当前评估过的最高分，模型根据历史记录给出新架构评分的预测分布。新的候选超过当前最高分时，改进量为两者之差。其期望可写成

$$
\operatorname{EI}(a)=\mathbb{E}\!\left[
\max\{0,\,S(a)-S_{\mathrm{best}}\}
\mid\mathcal{H}_k\right].
$$

搜索器可以优先评估期望改进较大的候选。这个量兼顾了预测能否超过当前最高分，以及超过时可能高出多少。得到真实评分后，再用新的记录更新预测。

## 搜索预算和部署要求怎样纳入流程？

**搜索预算**决定能评估多少架构。它可以是试验次数，也可以用总计算时长表示。若第 \(i\) 个候选的评估成本为 \(C_i\)，总预算为 \(B\)，那么 \(N\) 次试验应满足

$$
\sum_{i=1}^{N} C_i\le B.
$$

每个候选都完整训练一遍时，评估往往最耗时。可以先用短轮次训练做初筛，或用零训练评估，通过初始化后的网络计算低成本的代理指标。初筛结束后，再用统一的训练和评估流程复查靠前的候选。采用这种流程，是因为代理指标衡量的特征与完整训练后的效果可能只部分相关。

**部署要求**约束最终选出的架构。例如，希望视频模型在指定设备上的推理延迟 \(T(a)\) 不超过 \(T_{\max}\)，就可以在已经评估过的候选集合 \(\mathcal{A}_{\mathrm{eval}}\) 中，选择满足时延上限且准确率最高的架构。

$$
a^*=\underset{\substack{a\in\mathcal{A}_{\mathrm{eval}}\\T(a)\le T_{\max}}}
{\arg\max}\;S(a).
$$

下面用一组假设数据说明选择过程。三个候选在同一设备、输入尺寸和批量下测量延迟，部署上限设为 20 毫秒。

| 候选架构 | 验证集准确率 | 推理延迟 |
| --- | ---: | ---: |
| A | 90.1% | 18 毫秒 |
| B | 91.0% | 24 毫秒 |
| C | 89.2% | 14 毫秒 |

B 超过了时延上限。A 和 C 都符合部署要求，A 的验证集准确率更高，因此选 A。实际使用中，换一台设备或调整时延上限，候选架构的排序和最终选择也可能随之变化。  
  
## Microsoft NNI 运行示例  
如果你想自己动手快速实现的话，可以直接使用[我们的代码](https://github.com/OpenHUTB/bias/tree/hutb/NAS%20demo)


数据集至少需要两个类别，每个类别至少有两张图片，目录示例：

```text
image_data/
└── train/
    ├── orange/
    │   ├── 001.jpg
    │   └── 002.jpg
    └── cat/
        ├── 001.jpg
        └── 002.jpg
```

传入 `image_data` 或其 `train` 目录均可；如果没有 `train` 层，也可以直接传入包含类别子目录的目录。图片须是 Pillow 支持的格式。  
  


## 1. 安装环境

以下命令以 Windows PowerShell、Conda 为例，先进入**复制后的**文件夹：

```powershell
cd "C:\你的路径\NAS demo"
conda create -n nas_demo python=3.9 -y
conda activate nas_demo
python -m pip install -r requirements.txt
python -c "import nni, torch, torchvision; print('NNI:', nni.__version__); print('PyTorch:', torch.__version__); print('CUDA:', torch.cuda.is_available())"
```

默认依赖可用于 CPU。需要 GPU 时，请按实验机 CUDA 环境安装与 `torch==2.0.1`、`torchvision==0.15.2` 匹配的 PyTorch 版本。CPU 下计算可能较慢。

## 2. 开始搜索

运行命令示例：

```powershell
python .\nas_demo.py `
  --dataset "C:\NAS_microsoft_nni\Project_Face_Origin\data3\image_data" `
  --target-class orange
```

`orange` 必须是数据集内真实存在、大小写完全一致的类别文件夹名。默认串行搜索 5 个结构，每类最多抽取 5 张图片，所有结构使用相同的样本和初始化种子。程序启动后，在**运行程序的机器**上打开终端显示的 `http://127.0.0.1:8080`，即可查看 NNI Manager 和各 trial。界面在搜索结束后保持打开；按 Enter 关闭。

端口被占用时可通过 `--port 8081` 指定其他端口。无人值守运行可加 `--no-wait`，搜索结束后自动关闭 Manager。
  
**NNI Manager细节**  
![NNI Manager 细节](../img/nas/nasfig1.png)

你可以在此处查看NNI在NAS搜索时每个网络构造的具体情况。  
## 3. 查看结果

默认结果位于 `NAS demo` 文件夹的**同级目录** `nas_demo_results`：

```text
nas_demo_results/
├── best_<实验ID>.json
└── nni_experiments/
```

JSON 中包含最高有效评分、网络结构参数、目标类别、类别顺序、数据路径和随机种子。它不包含训练后的权重。NNI 日志保存在 `nni_experiments`。若所有结构的评分均无效，程序会报错而不写入最佳结构；可检查 Manager 的 trial 日志或增加搜索次数。
  
**NNI Manager总览**

![NNI Manager 总览](../img/nas/nasfig2.png)

你可以在此处查看NNI在NAS搜索时的整体评分以及成功率等情况。  

**常用选项：**

| 参数 | 默认值 | 作用 |
|---|---:|---|
| `--trials` | 5 | 搜索结构数量 |
| `--samples-per-class` | 5 | 每类最多抽取的图片数，至少为 2 |
| `--batch-size` | 8 | 评估批大小；显存不足时可降低 |
| `--seed` | 0 | 抽样及网络初始化种子 |
| `--port` | 8080 | NNI Manager 端口 |
| `--output` | 同级 `nas_demo_results` | 自定义结果目录 |

示例使用的小样本只用于演示流程。若用于实际研究，需要扩大样本并在独立数据上验证。


## 简单的运行方法  
[我们的代码](https://github.com/OpenHUTB/bias/tree/hutb/NAS%20demo)可以供你直接使用。
    
## 推荐的学习路径
**课程**：https://www.bilibili.com/video/BV1gP4y1H7Rd/?spm_id_from=333.1387.favlist.content.click&vd_source=27ed035e66fd7e19c2872d6f44fe5cef  
**书籍**：Automated machine learning in action （manning publications）  
**相关工作仓库**：https://github.com/microsoft/nni

