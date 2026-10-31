# 车辆年检助手 · Wiki

> Windows 桌面端机动车**检验有效期计算 + 车辆台账**工具。单文件绿色 exe，苹果风界面，数据只存本地 CSV。

[![平台](https://img.shields.io/badge/platform-Windows%2010%2F11-blue)](#) [![许可](https://img.shields.io/badge/license-MIT-green)](https://github.com/haoyougen01/vehicle-inspection-helper/blob/main/LICENSE) [![最新版本](https://img.shields.io/github/v/release/haoyougen01/vehicle-inspection-helper?label=release&color=blue)](https://github.com/haoyougen01/vehicle-inspection-helper/releases/latest)

**下载**：[Releases → VehicleInspectionHelper-v1.0.1-win64.zip](https://github.com/haoyougen01/vehicle-inspection-helper/releases/latest) ｜ **源码**：[vehicle-inspection-helper](https://github.com/haoyougen01/vehicle-inspection-helper)

---

## 它解决什么问题

车多以后，"哪台车什么时候该年检、还能不能免检、现在办是不是在窗口期内"很容易算错或漏掉。
本工具按**公安部 2022 年免检新政 + 12123 车检计算器口径**把规则固化进程序：选对 7 类车型、勾上是否发生过事故，
立即给出**下次年检截止日、剩余天数、办理窗口期**，并维护一份可批量导入导出的车辆台账，
启动时自动提醒快到期和已逾期的车。

## 两个模块，一句话说清

| 模块 | 用途 | 数据去向 |
|---|---|---|
| **临时车辆查询** | 随手算一台车的检验节点，不建档案 | 只写「查询历史.csv」留痕，**不进台账** |
| **存量车跟踪管理** | 长期管理的车辆台账：增删改、导入导出、逾期提醒 | 读写「车辆跟踪库.csv」 |

## 三十秒上手

```text
1. 下载 zip → 解压到任意文件夹（如 D:\车辆年检助手）
2. 双击 车辆年检助手.exe
3. 查询页填「产权登记日期」+ 选「车辆类型」+ 勾「是否发生事故」→ 立即出结果
4. 要长期管理 → 切到「存量车跟踪」→ 新增车辆 或「导入 Excel 入库」（车型可按表头自动判定）
```

数据全部落在 exe 同目录的两个 csv 里，**整个文件夹拷走就是完整迁移**，删掉 csv 即清空。

## Wiki 导航

| 页面 | 内容 |
|---|---|
| [[快速开始]] | 下载、首次运行、界面速览、迁移与卸载 |
| [[功能说明]] | 查询与管理两大模块的每个按钮、每个字段 |
| [[年检规则]] | 7 类车型判定、事故车剔除免检、20 年节点表、窗口期、处置条件 |
| [[数据与备份]] | CSV 列定义、导入模板、备份迁移、清空数据 |
| [[常见问题]] | 启动报错、导入失败、托盘与自启、计算结果疑问 |
| [[从源码构建]] | aardio 环境、F7 编译、图标内嵌、版本号 |
| [[更新日志]] | 版本变更记录 |

## 数据与隐私

- 仓库和安装包里带的车辆数据**全部是虚构的**：车牌形如 `京A00001`，VIN 统一以 `LTEST` 开头，没有任何姓名与联系方式。
- 程序**不联网上传任何数据**（仅在可选的情况下取一次网络时间用于校准本机时钟），台账只写本地 csv。

## 免责声明

年检规则依据公开的公安部 2022 年免检新政整理，仅供辅助参考，**不构成法律或行政依据**；
实际上线检测时间、能否领标，以上牌地车管所与检验机构的要求为准。

---

代码以 **MIT License** 发布，可自由使用、修改、商用，保留版权声明即可。
