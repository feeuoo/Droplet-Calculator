# Droplet Chip Calculator · 液滴芯片计算器

A bilingual, offline calculator for droplet generation, picoinjection and fluorescence-activated droplet sorting (FADS).

Download the project using **Code → Download ZIP**, extract the files, then open **[index.html](index.html)** for English or **[zh.html](zh.html)** for Chinese in a browser. Use the language link in the header to switch versions. Each page runs locally with JavaScript and has no external dependencies.

通过 **Code → Download ZIP** 下载并解压项目，用浏览器打开 **[zh.html](zh.html)** 即可使用中文版，或打开 **[index.html](index.html)** 使用英文版。两个页面均支持离线计算。切换语言会恢复该语言页面的默认输入。

## What you can calculate

- Generation throughput, aqueous volume, droplet count and occupancy with separate cell-suspension and buffer inlets. The defaults are 400 µL/h per inlet and 1600 µL/h for oil.
- Optional shrinkage during thermal lysis, injected volume per droplet, reagent dilution and oil/water fractions for a close-packed emulsion.
- Axial length in the injector and sorter channels, with editable channel dimensions and inline schematics.
- Poisson singlet and multiplet probabilities, multiplets among occupied droplets, target loading, FADS collection purity and false discoveries for rare targets.
- Digital PCR copies per partition, total copies in accepted partitions and copies per µL from positive counts or a positive fraction.

## 默认条件与结果

| 项目 / Parameter | 默认值 / Default |
| --- | --- |
| 液滴生成 / Generation | 35 × 35 µm 通道，40 µm 初始等效球径 |
| 细胞悬液 + 缓冲液 / Sample + buffer | 400 + 400 µL/h |
| 生成油相 / Generation oil | 1600 µL/h，随总水相按 2 倍联动 |
| 乳液重注入 / Packed-emulsion reinjection | 150 µL/h，理想等径球密堆积约 74.05% 水相 |
| 皮升注射 / Picoinjection | 75 µL/h 试剂，240 µL/h 间隔油，35 × 35 µm 重注入通道 |
| 分选 / Sorting | 50 µm 宽 × 40 µm 深重注入通道 |

With heating off, these settings give **56.1 pL**, an equivalent spherical diameter of **47.5 µm**, and a **2.48-fold** dilution of the injected reagent. Channel lengths and phase fractions are model estimates. Equations, assumptions and references are available within both pages.

关闭加热时，默认条件下的注射后体积为 **56.1 pL**，等效球径为 **47.5 µm**，注入试剂稀释 **2.48 倍**。页面中可查看各模型的公式、几何假设和参考资料。
