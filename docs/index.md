# 电路手记

**立方体Cube · 电子硬件笔记**

从一张原理图开始，讲清电路怎么接、参数怎么算，以及上板时最容易踩的坑。

![深蓝 PCB 走线装饰图](assets/board.svg)

## 从这三篇开始

- **经典电路**：[GPIO 上拉电阻，为什么常用 10 kΩ？](blog/posts/gpio-pull-up.md)    
  从按键输入悬空，讲到上拉电流和阻值取舍。
- **PCB 实战**：[去耦电容，为什么要靠近电源脚？](blog/posts/decoupling.md)    
  看瞬态电流走哪条回路，再决定电容放在哪里。
- **EDA 工具**：[复刻原理图以后，怎么核对网表？](blog/posts/netlist-review.md)    
  把图面和电气连接分开检查，不用 ERC 代替网表对照。

[查看全部文章](blog/index.md)


## 《每天看懂一个经典电路》精选

- [第 034 集｜SEPIC：6–24 V 怎么稳成 12 V？](blog/posts/episode-034-sepic.md)
- [第 063 集｜双向电流采样：为什么 50 A 会读成 60 A？](blog/posts/episode-063-current-sense.md)
- [第 066 集｜电池预充：为什么充到 95% 还有浪涌？](blog/posts/episode-066-precharge.md)

