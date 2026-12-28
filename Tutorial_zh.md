# RicciPeak 0.1.dev1 使用教程

本教程从安装开始，用一条 60,000 bp 的人工染色体演示如何识别宽域、核对统计量，再说明怎样换成自己的配对末端 ChIP-seq 数据。示例无需研究样本或集群。初次创建环境需要访问 Conda 渠道或具备本地依赖缓存。

## 1　安装并确认版本

在 Linux 或 macOS 的源码根目录中按顺序运行。请使用新的 Conda 环境，命令报错时先停止。

```bash
conda env create -f environment.yml
conda activate riccipeak-dev1
unset PERL5LIB PYTHONPATH PYTHONHOME
python -m pip install --no-deps .
python -m pip check
python -IB -m riccipeak verify
```

最后应显示 `PACKAGE_MEMBERS_MATCH`。本版参考环境为 Python 3.11.13、NumPy 2.3.3、SciPy 1.16.0 和 pysam 0.23.3。若已安装此版本，激活对应环境并执行最后两条检查即可。若已有同名环境且用途不明，在创建命令末尾加 `-n riccipeak-review2`，随后激活这个新名称。不要覆盖已有环境。

## 2　运行内置示例

示例新建 example 目录，请确保该目录尚不存在。

```bash
cd tutorial
python -IB demo.py --out example
```

看到 `ALL_FOUR_H01_CASES_MATCH` 后，程序会单独重跑弱宽域示例并核对 BED 摘要。最后应有 `EXAMPLE_OK` 和输出路径。

| 示例 | 应看到的结果 |
|---|---|
| strong_short | chrToy 上的 [11400, 20600) |
| weak_long | chrToy 上的 [18400, 33600) |
| identical_null | 状态为 valid_empty，峰数为零 |
| strong_repeat | 与 strong_short 的 BED 逐字节相同 |

## 3　沿着一个弱宽域读结果

```bash
cat example/weak/peaks.bed
head -n 2 example/weak/hybrid_candidates.tsv
head -n 2 example/weak/domains.tsv
python -m json.tool example/weak/run.json
```

人工信号的真值区间为 [18000, 34000)，长度 16,000 bp。检出区间为 [18400, 33600)，长度 15,200 bp。BED 坐标从零开始，右端不计入区间。该例的检出区间全部位于真值内，交并比为 15,200 / 16,000 = 0.95，两端各少 400 bp。整段富集显著仍可能伴随边界偏差。

| 文件 | 检查要点 |
|---|---|
| run.json | 先确认退出码为零。核对 sample_id、status、n_candidates 和 n_peaks。本例为 toy_weak、nonempty、1 和 1。 |
| hybrid_candidates.tsv | 这是检验前的筛选记录。该例 branch 为 broad，retain 为 True。四个正平滑尺度提供支持，加上尺度 0 共五个尺度。core 表示连续富集核心，both 表示两条筛选规则均满足。 |
| domains.tsv | 本例的 heldout_chip 和 heldout_input 分别为 456、304。全库描述性计数为 912、608。检验使用留出片段。本例只有一个候选参加检验，所以 P 值与 qvalue_model 均约为 3.425 × 10⁻⁶。 |
| peaks.bed | 通过模型阈值的最终区间。需要原始和校正显著性时，请读取 domains.tsv 的 pvalue_model 和 qvalue_model。 |

**如何解释 q ≤ 0.05。** 程序对同一样本所有染色体上通过筛选的候选做单侧富集检验，并统一进行 Benjamini–Yekutieli 校正。0.05 是模型选峰阈值。它不能证明实测错误发现率低于 5%，也不能解释成某个峰有 95% 的概率为真，或背景文库出现任一峰的概率只有 5%。发现集与检验集来自同一文库，分组本身不能保证统计独立，仍需独立生物学重复。

## 4　换成已有的真实样本

在教程目录中将 `sample.example.json` 复制到独立的分析目录，保留原模板。以下步骤只用于你自行选择的已有样本。

```bash
mkdir ../my_analysis
cp sample.example.json ../my_analysis/sample.json
cd ../my_analysis
```

打开 `sample.json`，将所有示例值改成真实信息。每个 IP 重复使用单独的样本清单和全新的输出目录。

- `chip_bam` 填写一份 IP 的绝对路径。`input_bams` 是一个列表，至少包含一份匹配的独立 Input。不要重复列出同一文件，或让 IP 充当自己的对照。
- `layout` 设为 `PE`。各 BAM 应按坐标排序且索引可用。不能直接提供单端 BAM 或以片段 BED 代替 BAM。
- `assembly`、两列的 `chrom_sizes` 文件和 BAM 头中的染色体名称、长度须一致。`analysis_bed` 指定允许纳入分析的区间。比较工具时保持分析区域与前处理一致。
- `sample_id` 使用可辨认的样本编号。保存后检查 JSON 语法，再运行识别。

**逐一核查 IP 和 Input 中的嵌合比对。** 只要读到一条补充比对（标志位 `0x800`），或一条带 `SA` 标签的主比对，RicciPeak 就会中止。若报错提及 `Stage1 validated template BED/BAM`，其中的 BED 选项仅适用于内部流程。公开命令拒绝 `chip_templates_bed` 和 `input_templates_beds`。`analysis_bed` 只限定分析区域，不能替代 BAM。

保留原文件，在副本中按模板整体排除涉及嵌合比对的片段，包括双端及相关比对记录。只删标签或补充记录可能让嵌合片段留在分析中。IP 和 Input 应用同一排除规则，记录排除的模板数，将新 BAM 按坐标排序并重建索引，再更新清单中的文件路径。

```bash
python -m json.tool sample.json
python -IB -m riccipeak call --sample-json sample.json --out result_01
```

成功后依次读 `result_01/run.json`、候选表、检验表和 BED。运行失败时保留标准错误和可能生成的 `failure.json`。只有成功退出且报告明确给出 `valid_empty` 和零峰时，才记录有效零峰。空文件或缺文件不能当作零峰。修复原因后改用新目录，如 `result_02`。

## 5　留存复现信息

保存运行环境、输入摘要、命令和结果。内部标识见上级目录中的 IDENTITY.md。分享分析结果前请检查本地路径和样本标识。

## 在本地能复现哪些结果

该示例利用人工数据检查安装是否正确。若要从另行提供的研究补充材料复核结果和重建图件，请参阅上级目录的 reproduction/README.md。

## 查看分配情况后再解释富集分数

独立脚本 audit_assignment.py 读取已安装 0.1.dev1 的计数模块，不改动样本或峰文件。输入与调用器相同，清单内使用绝对路径。完成教程的演示后，在 tutorial 下执行下列命令。

    python -IB audit_assignment.py --sample-json example/toy/weak_long.json

人工示例中两个文库各有一半片段用于发现。2 kb 和 10 kb 的完整窗口分别为 30 和 6 个，两种尺度的 ratio 都是 0。两半的 IP 减 Input 计数曲线完全相同。这个专门构造的例子不属于评测数据，说明全库各半不足以证明独立。

脚本计算两半曲线之差在窗口间的方差，再除以每个片段独立等概率分配时的期望值，同时给出 Pearson 相关。使用从染色体起点划分、互不重叠、完整且可用的窗口，计数不做深度归一化。未定义值以 null 表示。检查自己的文库时，替换为样本 JSON 路径，大文件请在有足够内存的计算节点上运行。比值远低于 1 时要检查读名和排序方式。接近 1 也不能证明统计独立或保证控制假发现率。脚本不会重新分配片段、选择阈值或调用峰。

qvalue_model 是探索性评分。片段分配方式会影响弱信号恢复。判断峰间是否连续时，请检查局部覆盖并寻找独立证据。
