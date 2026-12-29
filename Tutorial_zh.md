# RicciPeak 0.1.0rc1 使用教程

本教程从安装开始，用一条 60,000 bp 的人工染色体演示如何识别宽域、核对统计量，再说明怎样换成自己的配对末端 ChIP-seq 数据。示例无需研究样本或集群。初次创建环境需要访问 Conda 渠道或具备本地依赖缓存。

## 1　安装并确认版本

在 Linux 或 macOS 的源码根目录中按顺序运行。请使用新的 Conda 环境，命令报错时先停止。

```bash
conda env create -f environment.yml
conda activate riccipeak-rc1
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

查看 `scale_candidates.tsv` 的六行记录。第六行 [24200, 27800) 仅覆盖 3,600 bp，低于候选区间一半长度 7,600 bp。前五行覆盖均达标，但第一行对应零时刻，因此只有第二至五行的四个正尺度计入持续性。该候选没有达到 1.5 倍的连续 1 kb 核心，只由持续性分支保留。检验只用评分子集内的 456 个 IP 和 304 个 Input 片段。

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

**逐一核查 IP 和 Input 中的嵌合比对。** 默认情况下，只要读到一条补充比对（标志位 `0x800`），或一条带 `SA` 标签的主比对，RicciPeak 就会中止。若报错提及 `Stage1 validated template BED/BAM`，其中的 BED 选项仅适用于内部流程。公开命令拒绝 `chip_templates_bed` 和 `input_templates_beds`。`analysis_bed` 只限定分析区域，不能替代 BAM。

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

独立脚本 audit_assignment.py 读取已安装 0.1.0rc1 的计数模块，不改动样本或峰文件。输入与调用器相同，清单内使用绝对路径。完成教程的演示后，在 tutorial 下执行下列命令。

    python -IB audit_assignment.py --sample-json example/toy/weak_long.json

人工示例中两个文库各有一半片段用于发现。2 kb 和 10 kb 的完整窗口分别为 30 和 6 个，两种尺度的 ratio 都是 0。两半的 IP 减 Input 计数曲线完全相同。这个专门构造的例子不属于评测数据，说明全库各半不足以证明独立。

脚本计算两半曲线之差在窗口间的方差，再除以每个片段独立等概率分配时的期望值，同时给出 Pearson 相关。使用从染色体起点划分、互不重叠、完整且可用的窗口，计数不做深度归一化。未定义值以 null 表示。检查自己的文库时，替换为样本 JSON 路径，大文件请在有足够内存的计算节点上运行。比值远低于 1 时要检查读名和排序方式。接近 1 也不能证明统计独立或保证控制假发现率。脚本不会重新分配片段、选择阈值或调用峰。

qvalue_model 是探索性评分。片段分配方式会影响弱信号恢复。判断峰间是否连续时，请检查局部覆盖并寻找独立证据。
## 7. 在解读峰之前先看拆分

内置 audit 使用相同的样本清单，只做诊断。以下示例在 tutorial 目录运行，目标目录需未使用。

```bash
python -IB -m riccipeak audit --sample-json example/toy/weak_long.json
python -IB -m riccipeak call --sample-json example/toy/weak_long.json --assignment stable --out example/stable
python -IB -m riccipeak call --sample-json example/toy/weak_long.json --assignment iid --stream 1 --out example/iid1
```

默认 legacy 沿用研究中的 CRC32 分配。stable 对同一份种子、读名和读组信息计算 8 字节 BLAKE2b 摘要，按首字节分组。iid 每个文库用一个 PCG64 随机流，初始化序列为 [17, 文库序号, 流编号]。IP 序号为 0，Input 按清单顺序排列。流编号默认 0。改变文库或片段处理顺序可能改变分配。两个备选模式只做敏感性检查。模拟验证单独指定流，相同编号不能逐片段复现模拟抽样。请在看输出前记录模式。

在 run.json 中读取 assignment_diagnostics。按通过筛选的片段计数顺序，每 10 个片段组成一组，记录进入发现集的片段数，直方图按 0 至 10 排列。各片段独立且等概率时，落在 4 或 6 的合计概率为 420/1024。对 N 个完整、无屏蔽窗口，用发现与评分计数之差的总体方差，除以 (1 − 1/N) 乘窗口总片段数的平均值。当计算 IP 减合并 Input 的信号差时，分母仍将 IP 和 Input 的原始片段数相加。窗口过少、无片段或序列恒定时，无法计算的字段写为 null。

有至少 100 组且 90% 以上落在 4 或 6，或一个文库至少有 100 个窗口及 1,000 个片段，方差比在 0.5–1.5 以外时，程序会提醒。子集为空也会提醒。这些是排查线索。没有提醒或比值接近 1，均不能证明拆分独立或错误率受控。

## 8. 显式处理嵌合记录

默认模式遇到补充比对或带 SA 的主比对会停止。核对原因后，可在 audit 或 call 中显式加入 `--skip-chimeric`。程序逐个 BAM 扫描带 SA 或补充比对的记录，移除该文件内同名的全部记录，包括另一条无标签的配对读段和其他读组内的同名记录。必要时在临时目录重建 BAM 与索引，并报告排除的读名数和记录数。跨读组重名可能导致保守的额外排除。标记读名超过 200 万时停止。临时目录需要能容纳一份过滤后的 BAM 与索引。保留原始数据，对两份 IP 和对应 Input 采用相同规则，核对剩余深度。

## 9. 如何用另一份 IP 复查间隙

1. 在查看第二份信号前，固定第一份 IP 上两相邻峰的坐标、间隙及各峰内侧与间隙等宽的片段。固定组装、可分析区域和片段中点规则。任一侧长度不足时标记无法评估。
2. 取另一份 IP 及其匹配 Input，在同一线性纵轴上展示深度归一化信号。记录原始计数、可用文库总量和三段长度，单列屏蔽区和分母为零的情形。共享 Input 会限制独立性。
3. 同时看间隙是否达到 1.5 倍富集、是否低于两侧。前一项达标仍可出现局部低谷。低计数或无法判定的情况要保留。
4. 交换两份 IP，两个方向分开报告，不能当作两个独立重复，也不能据此确定生物学边界真值。
