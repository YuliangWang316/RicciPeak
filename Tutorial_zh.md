# RicciPeak 0.1.0rc2 中文教程

这个候选版适用于有匹配 Input 的双端组蛋白 ChIP-seq。当前未验证单端测序。已发表在 Zenodo 的开发版与上一候选版各有独立版本号，引用时要区分。

## 一、安装与示例

在解压后的软件源码根目录执行。建议使用 Linux 或 macOS 的 Python 3.11。安装依赖可能需要访问软件仓库。内置示例全部在本地生成，无需下载测序数据。

```bash
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install .
python -IB -m riccipeak --version
python -IB -m riccipeak verify
python -IB tutorial/demo.py --out demo
```

如用单独的 wheel，可把安装命令换成 `python -m pip install /path/to/riccipeak-0.1.0rc2-py3-none-any.whl`，实际路径请替换。示例脚本随源码和教程包提供。每次指定尚未存在的输出目录。最后应出现 `EXAMPLE_OK`。旧拆分的 demo/weak/peaks.bed 为 chrToy 的 [18400,33600)，宽 15.2 kb。随机示例使用流编号 7，demo/randomized/peaks.bed 为 [18000,31600)，宽 13.6 kb。两者用的是同一份人工数据。

## 二、先核对拆分，再做调用

```bash
python -IB -m riccipeak audit --sample-json demo/toy/weak_long.json --stream 7
python -IB -m riccipeak call --sample-json demo/toy/weak_long.json --stream 7 --out trial
head -n 3 trial/annotated_domains.tsv
```

默认按双端配对完成的顺序做独立随机分配，固定种子 17，随机流偏移默认为 0。非零偏移只适用于 iid 模式。诊断包括连续分到同一组的游程、每十个片段的分组情况和离散度。警告需要复查。改变相同坐标下记录的次序或改变随机流，都可能改变结果。请同时保存输入哈希与流编号。验证模拟有独立的片段顺序和种子规则，不能只改这个偏移量来重建验证模拟。

复核旧结果用 `--assignment legacy`，基于名称和读组的 BLAKE2b 拆分用 `--assignment stable`。这两种模式均省略非零流编号。不要按结果好坏选拆分方式。

## 三、准备自己的实验

复制 sample.example.json，填入实际绝对路径。每个 IP 一个独立 sample_id。chip_bam 填已按坐标排序并建索引的 IP，input_bams 填匹配的 Input 列表，layout 保持 PE。BAM 头、染色体长度文件和可分析区域 BED 的组装版本及染色体名称必须一致。BED 表示允许分析的区域，起点从 0 计，终点不包含在内。不能输入单端数据、原始未比对序列或 bigWig。

```bash
python -IB -m riccipeak audit --sample-json ip1.json
python -IB -m riccipeak call --sample-json ip1.json --stream 1 --out ip1
python -IB -m riccipeak call --sample-json ip2.json --stream 2 --out ip2
```

程序默认拒绝补充比对或带 SA 标签的记录。确认适合按名称整组删除后，可统一加 `--skip-chimeric`，它会去掉同名的全部记录，连同未带标签的另一端和其他读组的同名记录。此选项增加一次扫描和临时磁盘开销，应保留剔除统计。不同读组可能重用名称时，先单独预处理。

## 四、判读文件

- run.json 记录软件版本、参数、状态和拆分诊断。正常运行但未检出峰与程序失败分开记录。
- peaks.bed 给出实际报告的区间。hybrid_candidates.tsv 和 scale_candidates.tsv 用来判断是否存在核心区或跨尺度支持。
- annotated_domains.tsv 第一行是 JSON 注释，第二行才是表头。BY_adjusted_P 对应整个区间的模型调整 P 值。兼容文件 domains.tsv 保留原字段 qvalue_model。不能据此宣称跨谷正确或控制总体 FDR。
- 确认长峰前，看另一个 IP 的谷底和两侧。谷底信号不足或无法评价时标为待定。同文库拆分不增加生物学重复数。

## 五、合并独立重复

```bash
python -IB -m riccipeak consensus --bed ip1/peaks.bed ip2/peaks.bed --minimum 2 --chrom-sizes chrom.sizes --out shared
```

只使用同一组装、细胞背景、组蛋白修饰和可分析区域下的独立重复。每个文件在同一碱基最多贡献一次支持。depth.bedGraph 给出支持数，consensus.bed 给出满足最低支持数的连续区间，consensus.json 保存参数和校验值。此汇总不产生合并 P 值。同一 IP 的多次拆分或文件副本不能当作独立生物学重复。
