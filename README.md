# ipmem

OpenXiRang `L4` 存储象限控制器域工作区，收敛 9 个独立可寻址逻辑包：

- `sram`：片上 SRAM 控制器（含 ECC 与同步端口选项）
- `rom`：片上只读存储器控制器
- `ddrc`：DDR SDRAM 控制器（含 ECC 选项）
- `sdram`：SDR SDRAM 控制器
- `qmem`：SPI Flash 与 PSRAM 统一控制器
- `hyperbus`：HyperBus 存储器控制器
- `pflash`：并行 NOR Flash 控制器
- `nand`：NAND Flash 控制器（含 BCH/Hamming ECC）
- `efuse`：一次性可编程 eFuse 控制器
