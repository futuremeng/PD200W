# PD200W 音效预设

PD200W 音效处理器的 EQ 预设合集，共 35 个中文风格预设（低沉、磁性、贴耳、对讲机、电话音、留声机等），均为可直接导入设备的 `.cfg` 文件。

## 文件说明

- `<名字>-PD200W.cfg`（仓库根目录）：导入用，固定 5 个 map_points（第 5 段是高频架），UTF-8 + CRLF + 4 空格，字段与 PD200W 自己导出的文件逐项一致。
- `full/<名字>-PD200W-full.cfg`：源文件是 10 段时留的原样档，**不要导入**（PD200W 只有 5 个槽）。

## 生成方法

由本地转换脚本从 `.equ` / `.cfg` / `.DM40` / `.bin` 源文件批量转出：

```bash
python3 to_pd200w.py --hand *.equ *.cfg *.DM40
```

## 预设清单

### 一、从文件解码/直转的 28 个

| 预设 | 来源 | 曲线 |
|---|---|---|
| 人声增强 | 人声增强.equ | HPF 20(旁通) · LPF 14870(通) · 62.5Hz +0 dB Q1 peaking / 268Hz +6 dB Q1 peaking / 2530Hz +6 dB Q1 peaking / 9060Hz +3.5 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 人声贴耳 | 人声贴耳.cfg | HPF 20(通) · LPF 10732.6(通) · 125Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 550Hz +1.5 dB Q0.5 peaking / 1500Hz +3 dB Q0.5 peaking / 5000Hz +0 dB Q0.5 高架 |
| 低沉-1 | 低沉-1.DM40 | HPF 35.169(通) · LPF 16200(通) · 128Hz +8 dB Q0.5 peaking / 526Hz -5 dB Q3 peaking / 1006Hz +0 dB Q5 peaking / 5000Hz +0 dB Q3 peaking / 11000Hz +0 dB Q0.5 高架 |
| 低沉-2 | 低沉-2.DM40 | HPF 48.9927(通) · LPF 17612.4(通) · 180Hz +7.88571 dB Q0.5 peaking / 699Hz -3 dB Q3 peaking / 1620Hz +0 dB Q0.5 peaking / 2920Hz +0 dB Q5 peaking / 11000Hz -3 dB Q0.5 高架 |
| 低沉-3 | 低沉-3.DM40 | HPF 48.9927(通) · LPF 17612.4(通) · 110Hz +7.88571 dB Q0.5 peaking / 589Hz -3 dB Q1.5 peaking / 1620Hz +0 dB Q0.5 peaking / 2920Hz +0 dB Q5 peaking / 11000Hz -1 dB Q0.5 高架 |
| 低沉 | 低沉.equ | HPF 39.6(旁通) · LPF 20000(旁通) · 100Hz +3 dB Q0.75 peaking / 200Hz -2 dB Q1.5 peaking / 411.679Hz -3.5 dB Q1.5 peaking / 1696.46Hz +2 dB Q0.5 peaking / 10000Hz -3 dB Q0.75 高架 |
| 共鸣增强 | 共鸣增强.cfg | HPF 62.3793(通) · LPF 20000(通) · 120Hz -4.5 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 624Hz +6 dB Q0.7 peaking / 1000Hz +0 dB Q1 peaking / 2000Hz +0 dB Q1 peaking |
| 原声 | 原声.equ | HPF 70(通) · LPF 12957.5(通) · 62.5Hz +0 dB Q1 peaking / 297.098Hz -2.77241 dB Q1.5 peaking / 4987.55Hz -3.76552 dB Q1 peaking / 9566.15Hz -3.51724 dB Q5 peaking / 12000Hz +0 dB Q0.7 高架 |
| 圆润 | 圆润.equ | HPF 60(通) · LPF 22000(旁通) · 62.5Hz +0 dB Q1 peaking / 250Hz +2.5 dB Q0.75 peaking / 1010Hz -3.02069 dB Q1.5 peaking / 4000Hz +0 dB Q1 peaking / 10000Hz +3.7875 dB Q0.75 高架 |
| 对讲机 | 对讲机.equ | HPF 863.974(通) · LPF 13540(旁通) · 62.5Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 800Hz -11.2138 dB Q1 低架 / 1729.96Hz +4.89632 dB Q1 peaking / 8000Hz -7.73793 dB Q1 高架 |
| 明亮 | 明亮.equ | HPF 115(通) · LPF 13350(通) · 62.5Hz +0 dB Q1 peaking / 500Hz -3 dB Q1 peaking / 1600Hz +5 dB Q1 peaking / 10000Hz +6.3 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 棉被隔音 | 棉被隔音.equ | HPF 20(旁通) · LPF 1000(通) · 62.5Hz +0 dB Q1 peaking / 228.849Hz +3 dB Q1 peaking / 500Hz +0 dB Q1 peaking / 2000Hz +0 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 水下-cfg | 水下.cfg | HPF 20(通) · LPF 2902.07(通) · 125Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 500Hz +0 dB Q1 peaking / 1000Hz +0 dB Q1 peaking / 2000Hz +0 dB Q1 peaking |
| 水下-equ | 水下.equ | HPF 536.802(通) · LPF 2222.72(通) · 62.5Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 1300Hz +5 dB Q0.5 peaking / 4000Hz +0 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 沉闷 | 沉闷.equ | HPF 17.3354(通) · LPF 10870(旁通) · 124.198Hz +5.1375 dB Q0.7 peaking / 280Hz -5 dB Q1.5 peaking / 4905.72Hz -2.5125 dB Q1.5 peaking / 7355.56Hz -3.26897 dB Q3 peaking / 13327.5Hz +1.5 dB Q1.6 高架 |
| 游戏对讲机 | 游戏对讲机.equ | HPF 656.651(通) · LPF 5362.88(通) · 62.5Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 906.294Hz +8.4 dB Q1 peaking / 1673.22Hz +6.2625 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 游戏炸麦 | 游戏炸麦.equ | HPF 128.8(通) · LPF 9358.95(通) · 62.5Hz +0 dB Q1 peaking / 362.332Hz +9.075 dB Q1 peaking / 559.817Hz +12 dB Q1 peaking / 2000Hz +0 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 电话音-cfg | 电话音.cfg | HPF 559.402(通) · LPF 6280.52(通) · 125Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 500Hz +0 dB Q1 peaking / 1200Hz +5 dB Q1 peaking / 2000Hz +0 dB Q1 peaking |
| 电话音-equ | 电话音.equ | HPF 656.651(通) · LPF 3100(通) · 62.5Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 895.777Hz +12 dB Q1 peaking / 1673.22Hz +6.2625 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 盒子音 | 盒子音.equ | HPF 59.2(旁通) · LPF 20000(旁通) · 62.5Hz +0 dB Q1 peaking / 166.451Hz -5 dB Q0.75 peaking / 1200Hz +1.5 dB Q0.5 peaking / 4000Hz +0 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 磁性-1 | 磁性-1.DM40 | HPF 48.9927(通) · LPF 20000(旁通) · 126Hz +4.18286 dB Q0.5 peaking / 380Hz -4.3 dB Q1.5 peaking / 1290Hz +0 dB Q0.5 peaking / 3030Hz +0 dB Q3 peaking / 11000Hz +3 dB Q0.5 高架 |
| 磁性-2 | 磁性-2.DM40 | HPF 53.5288(通) · LPF 20000(旁通) · 110Hz +3 dB Q0.5 peaking / 380Hz -5 dB Q3 peaking / 830Hz -1 dB Q0.5 peaking / 5000Hz +0 dB Q1 peaking / 12000Hz +3 dB Q0.5 高架 |
| 磁性 | 磁性.equ | HPF 39.6(旁通) · LPF 20000(旁通) · 80Hz -6 dB Q0.7 低架 / 380Hz -6 dB Q3 peaking / 650Hz -2.975 dB Q0.5 peaking / 5050.08Hz -1.9 dB Q1.5 peaking / 8000Hz +1.5 dB Q0.75 高架 |
| 磁性1 | 磁性1.equ | HPF 39.6(旁通) · LPF 20000(旁通) · 110Hz +3 dB Q1 peaking / 380Hz -5 dB Q3 peaking / 650Hz -2.975 dB Q0.5 peaking / 5050.08Hz -1.5 dB Q1.5 peaking / 8000Hz +1.5 dB Q0.75 高架 |
| 磨砂感 | 磨砂感.equ | HPF 180(通) · LPF 20000(旁通) · 62.5Hz +0 dB Q1 peaking / 215.6Hz -2 dB Q1.5 peaking / 448.526Hz -2 dB Q1.5 peaking / 6800Hz +3 dB Q1 peaking / 12000Hz +0 dB Q0.7 高架 |
| 自然 | 自然.cfg | HPF 60.2597(通) · LPF 20000(通) · 130Hz -3.77143 dB Q0.7 peaking / 460Hz +0 dB Q0.8 peaking / 1200Hz +2.12571 dB Q0.5 peaking / 5000Hz +0 dB Q1 peaking / 10000Hz +0 dB Q1 peaking |
| 贴耳 | 贴耳.equ | HPF 20(旁通) · LPF 20000(旁通) · 62.5Hz +0 dB Q1 peaking / 369.148Hz -2.52414 dB Q1.5 peaking / 694.708Hz -3 dB Q1.5 peaking / 2675.19Hz +3 dB Q0.5 peaking / 12000Hz +0 dB Q0.7 高架 |
| 轻薄 | 轻薄.cfg | HPF 212.221(通) · LPF 20000(通) · 125Hz +0 dB Q1 peaking / 250Hz +0 dB Q1 peaking / 500Hz -3 dB Q0.7 peaking / 1000Hz +0 dB Q1 peaking / 2000Hz +0 dB Q0.5 peaking |

### 二、手工近似的 7 个（只有 .bin 来源，**不是原值**）

.bin 是整机参数块：159 个位置化数值、无键名，段型/单位/哪几段是 EQ 判断不出来，所以这 7 条按名字含义设计。
写法参照设备自己的窄带类预设：电话音 HPF657/LPF3100 + 900Hz +12dB；游戏对讲机 HPF657/LPF5363 + 906Hz +8.4dB；
对讲机 HPF864 + 800Hz −11dB 低架 + 1730Hz +4.9dB + 8000Hz −7.7dB 高架；棉被隔音 LPF1000；磁性1 110+3 / 380−5 / 650−3 / 8000+1.5。

| 预设 | 设计 | 依据 |
|---|---|---|
| 广播 | HPF 120(通) · LPF 5000(通) · 200Hz +2 dB Q1 peaking / 900Hz +6 dB Q1 peaking / 1700Hz +4 dB Q1 peaking / 3000Hz +3 dB Q1.5 peaking / 8000Hz -6 dB Q1 高架 | 调幅广播/喇叭：有效带宽约 120–5000Hz，900/1700Hz 抬 +6/+4dB 让喇叭上字清楚，8k −6dB 压掉嘶声 |
| 广播1 | HPF 200(通) · LPF 4200(通) · 300Hz +3 dB Q1 peaking / 900Hz +8 dB Q1 peaking / 1700Hz +6 dB Q1 peaking / 2800Hz +2 dB Q2 peaking / 8000Hz -8 dB Q1 高架 | 比 广播 更窄更冲：HPF200/LPF4200，900Hz 抬 +8dB（设备自己的 电话音/游戏对讲机 就是这么写的） |
| 广播2 | HPF 100(通) · LPF 6000(通) · 150Hz +3 dB Q0.7 低架 / 700Hz +4 dB Q1 peaking / 1600Hz +4 dB Q1 peaking / 3000Hz +2 dB Q1.5 peaking / 8000Hz -5 dB Q1 高架 | 大喇叭/车间广播：带宽留得宽一点、低频留点厚度，整体比 广播 平 |
| 温暖 | HPF 50(通) · LPF 16000(通) · 120Hz +4 dB Q0.7 低架 / 350Hz -3 dB Q2 peaking / 700Hz -2 dB Q1 peaking / 4000Hz -3 dB Q1.5 peaking / 10000Hz -4 dB Q0.7 高架 | 低架 +4dB 加厚，350/700Hz 切掉浑浊（设备自己的 磁性1 也用这对频率），4k/10k 收亮度和齿音，LPF 16000 |
| 温暖1 | HPF 70(通) · LPF 12000(通) · 150Hz +5 dB Q0.7 低架 / 400Hz -4 dB Q2 peaking / 800Hz -3 dB Q1 peaking / 2500Hz -3 dB Q1 peaking / 8000Hz -6 dB Q0.7 高架 | 比 温暖 更浓更暗：低架 +5dB、中低频切得更多、LPF 降到 12000 |
| 留声机 | HPF 320(通) · LPF 3600(通) · 500Hz +3 dB Q1 peaking / 900Hz +7 dB Q1 peaking / 1700Hz +5 dB Q1 peaking / 2800Hz +2 dB Q2 peaking / 8000Hz -7 dB Q1 高架 | 78 转针唱的窄带感：320–3600Hz，中频 +7/+5dB，8k −7dB；带宽比设备自己的 电话音 略宽 |
| 老式收音机 | HPF 200(通) · LPF 4200(通) · 250Hz +3 dB Q1 peaking / 900Hz +7 dB Q1 peaking / 1700Hz +4 dB Q1 peaking / 3000Hz +2 dB Q1.5 peaking / 8000Hz -8 dB Q1 高架 | 电子管收音机：200–4200Hz，900Hz 抬 +7dB，8k −8dB，比 留声机 略宽略平 |

## 已知限制

- 5 个来自 PD100XW 的 .cfg（共鸣增强/水下/电话音/自然/轻薄）第 5 段原本是 peaking(type0)，按原样保留；PD200W 自己导出的文件第 5 段总是高频架。若导入后第 5 段显示成“高频架”，手动切回 peaking 即可。
- 源里超出 ±12 dB 的架子已等价改写到滤波器：原声 26Hz −15.45dB 低架→HPF70、13924Hz −24dB 高架→由 LPF12957 承担；圆润 60Hz −24dB 低架→HPF60。
- 11 个 .bin 中只有没有同名 .equ 的这 7 个需要手工近似；低沉/对讲机/明亮/明亮1 已由 .equ/.DM40 转出真实曲线。
- 转换后与源曲线的 peaking 段幅度偏差：21 个为 0 dB，其余 ≤2.0 dB（磁性/磁性1 丢了一个与 380Hz −6dB 几乎重叠的 250Hz −2dB 点）。

## 许可

本项目采用 [MIT](LICENSE) 协议。
