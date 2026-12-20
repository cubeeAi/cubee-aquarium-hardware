# 赛博鱼缸制作资料

[官网组装教程](https://www.cubee.chat/site/docs/aquarium/hardware/) · [烧录与配网](https://www.cubee.chat/site/docs/aquarium/quick-start/)

适用于 ESP32-S3 SuperMini 插拔版、1.54 英寸 ST7789V 屏和 25.4 mm 分光棱镜。请从下表下载所需附件。GitHub 自动生成的 Source code 压缩包只包含仓库说明。

| 用途 | 直接下载 | 使用方法 |
| --- | --- | --- |
| 单台采购 | [BOM 表格（CSV）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-BOM.csv) | 分列数量、位号、封装、嘉立创料号与选配件 |
| PCB 下单 | [Gerber 和钻孔（ZIP）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Gerber.zip) | 原包上传，双层板，50 × 35 mm，板厚 1.6 mm |
| 编辑电路 | [嘉立创 EDA 专业版工程（ZIP）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-EDA-Pro.zip) | 整包解压。打开 Editable 目录的 .eprj3 文件，保留同级 pcb、sch、panel 目录。附接线及贴片定位图 |
| 查线 | [原理图（PDF）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Schematic.pdf) | 断电核对 J3 针序，1 脚为 GND |
| 贴片辅助 | [可选钢网（ZIP）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Stencil.zip) | 仅开顶层 GTP 的 24 个孔，按 1∶1 正向制作。GKO 仅供定位 |
| 打印主机 | [白色外壳（3MF）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-WhitePLA.3mf) | 用 Bambu Studio 打开，核对机型、喷嘴和耗材后自行切片 |
| 通用打印与改模 | [外壳全套（ZIP）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Case.zip) | 含底壳、托架、上盖的 STL、OpenSCAD 源文件、拓竹工程和装配说明 |
| 辨认零件 | [八芯线标注爆炸图（4K PNG）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Exploded-4K.png) | 查看屏幕、托架、线束与载板的相对位置 |
| 桌面收纳 | [可选 15° 托盘（ZIP）](https://github.com/cubeeAi/cubee-aquarium-hardware/releases/download/lc3-v1.0/LC3-Desk-15.zip) | 包含 3MF、STL、STEP、Fusion 工程和摆放说明。主机可独立使用 |

如果嘉立创报价较高，可以到淘宝、拼多多、1688 搜型号比价。把起订量和运费也算进去，尤其要核对主控针序、屏幕孔距、插座方向、芯片封装和螺钉头部尺寸。

制板文件用于生产裸板。采购表用于手工备料，贴装前仍需核对封装和方向。固件及设备身份由 Cubee 官网单独提供，不包含在硬件包中。
