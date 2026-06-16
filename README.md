# Sound Absorption Test Long 64bit

基于 LabVIEW 64-bit 的阻抗管声学测试系统工程，用于吸声系数、反射系数、表面阻抗、隔声量及长时间稳定性数据的采集与分析。项目以 `Imptest.lvproj` 为入口，核心 VI 位于 `VIs/`，WaveIO 声卡接口组件位于 `waveio_108/`。

![吸声测试界面](吸声.png)

## 功能概览

- 吸声测试：支持双传声器法，计算传递函数、反射系数、吸声系数和表面阻抗。
- 隔声测试：支持四传声器法，计算透射系数、传递损失、等效声学参数等结果。
- 长时间测试：包含长信号采集、分段处理和时间序列结果输出流程。
- 校准流程：提供吸声与隔声测试所需的传声器校准、采集与参数设置 VI。
- 结果导出：可保存采集数据、FFT 数据、CSV 结果和日志，便于复核与二次分析。
- Python 辅助分析：本地开发目录中包含吸声与隔声的 Python 后处理脚本，可用于复现实验计算流程。

## 项目结构

```text
.
├── Imptest.lvproj          # LabVIEW 工程入口
├── VIs/                    # 主程序、采集、校准、参数设置和计算子 VI
├── waveio_108/             # WaveIO 动态库、LLB 和接口文档
├── 吸声.png / 隔声.png       # 测试界面或结果示意图
├── *.dat / *.rtm           # 程序参数和运行状态数据
└── README.md               # 项目说明文档
```

本地完整开发目录可能还包含以下辅助内容：

```text
python_script/              # Python 计算脚本和依赖清单
Log/                        # 测试运行日志
FFT_data/                   # FFT 中间数据
！吸声测试采集/              # 吸声测试采集数据
！吸声测试校准/              # 吸声校准数据
！隔声测试采集/              # 隔声测试采集数据
！隔声测试校准/              # 隔声校准数据
校准备份/                    # 不同频率点的校准备份
```

> 大体积原始采集数据、日志、虚拟环境、压缩包和缓存文件建议仅本地保存，不建议直接提交到 GitHub。

## 运行环境

- Windows 64-bit
- LabVIEW 2021 或兼容版本，建议使用 64-bit 环境打开工程
- NI Sound and Vibration 相关库
- WaveIO 1.08 组件，仓库中保留 `WaveIO.dll`、`WaveIO_x64.dll`、`WaveIO.llb`
- 支持 ASIO 输入输出的声卡或采集设备
- 如需运行 Python 后处理脚本，建议使用 Python 3.7，并安装 `python_script/requirements.txt` 中的依赖

## 快速开始

1. 使用 LabVIEW 打开 `Imptest.lvproj`。
2. 打开并运行 `VIs/main.vi`。
3. 在系统中确认声卡、通道和采样率设置正确，可通过 `VIs/查看设备.vi` 检查设备。
4. 根据测试类型完成参数设置：
   - 吸声测试：检查管径、传声器间距、样品到传声器距离、温度、气压、目标频率和采样率。
   - 隔声测试：检查四传声器位置、样品厚度、前后管段距离和目标频率。
5. 先执行校准流程，再执行正式采集。
6. 查看或导出 CSV、FFT 数据、日志和结果图。

## 核心 VI

- `VIs/main.vi`：主界面与测试流程入口。
- `VIs/calibration1.vi`、`VIs/calibration2.vi`：吸声/隔声相关校准流程。
- `VIs/asio_out_in.vi`、`VIs/asio_out_in_long.vi`：ASIO 声卡输入输出采集。
- `VIs/tfH12.vi`、`VIs/tfH12_long.vi`：传递函数计算。
- `VIs/计算反射系数r.vi`：反射系数计算。
- `VIs/计算表面阻抗Zs.vi`：表面阻抗计算。
- `VIs/计算隔声传递函数.vi`、`VIs/计算隔声传递函数长信号.vi`：隔声相关传递函数计算。
- `VIs/transfer matrix.vi`：传递矩阵与隔声参数计算。
- `VIs/WriteLog.vi`：日志写入。

## Python 后处理

本地目录中的 `python_script/absorption_test.py` 和 `python_script/transmission_test.py` 提供了与 LabVIEW 流程对应的计算函数：

- `absorption_test(...)`：读取吸声校准与测试文本数据，按目标频率分段计算吸声系数、表面阻抗和 FFT。
- `transmission_test(...)`：读取四通道隔声校准与测试数据，计算透射系数、传递损失、吸声系数、等效波数和特性阻抗。

安装依赖示例：

```powershell
cd python_script
python -m pip install -r requirements.txt
```

## 数据与输出

常见输出包括：

- `吸声测试结果.csv`：吸声测试结果。
- `gp隔声测试结果.csv`：隔声测试结果。
- `FFT_data/absorption_fft.txt`：吸声测试 FFT 数据。
- `Log/*.txt`：运行日志。
- `*.dat`：测试参数和运行状态文件。

## 维护建议

- 修改 VI 后同步更新 `Imptest.lvproj`，确保工程路径不丢失。
- 更新 WaveIO 或声卡驱动后，先使用设备检查 VI 验证通道映射。
- 大文件、缓存、虚拟环境和原始长时间采集数据建议通过外部存储或 Release 附件管理。
- 提交到 GitHub 前优先检查 README、工程文件、核心 VI 和必要 DLL 是否完整。
