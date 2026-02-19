# PICO 开发者文档合集

本仓库包含 PICO VR 平台的完整开发者 API 文档，方便离线查阅和构建 Agent 上下文。

## 文档来源

- **PICO Enterprise API (安卓原生)**: https://business.picoxr.com/cn/doc/EnterpriseAPI-Intro
- **PICO Unity Integration SDK**: https://developer.picoxr.com/zh/reference/unity/client-api/

## 目录结构

```
pico-docs/
├── README.md              # 本文档
├── android-api/           # 安卓原生 API 文档
│   ├── 00-intro.txt       # 入门概览
│   ├── DeviceInfo.txt     # 设备信息类接口
│   ├── DeviceControl.txt  # 设备控制类接口
│   ├── DeviceProperty.txt # 设备属性类接口
│   ├── DeviceSwitch.txt   # 设备开关类接口
│   ├── App.txt            # 应用类接口
│   ├── Cast.txt           # 投屏功能类接口
│   ├── LargeSpace.txt     # 大空间功能接口
│   ├── Record.txt         # 录音录屏功能接口
│   ├── Bluetooth.txt      # 蓝牙相关接口
│   ├── DataType.txt       # 数据类/枚举/回调
│   └── ErrorCode.txt      # 错误码
│
└── unity-api/             # Unity SDK API 文档
    ├── 00-main.txt        # SDK 概览
    ├── PXR_Boundary.txt   # 安全边界模块
    ├── PXR_Enterprise.txt # 企业功能模块
    ├── PXR_FoveationRendering.txt  # 注视点渲染
    ├── PXR_HandTracking.txt        # 手势追踪
    ├── PXR_Input.txt      # 输入控制模块
    ├── PXR_MixedReality.txt        # 混合现实
    ├── PXR_MotionTracking.txt      # 运动追踪
    └── PXR_System.txt     # 系统功能模块
```

## 适用设备

- PICO Neo3 Pro/eye
- PICO Neo3 企业版
- PICO 4 Enterprise (PICO4E)
- PICO 4 Ultra Enterprise (PICO4UE)
- PICO G3

## 快速导航

### 安卓原生 API

| 分类 | 文件 | 说明 |
|------|------|------|
| 入门 | `00-intro.txt` | API 概览、系统版本、适用设备 |
| 设备信息 | `DeviceInfo.txt` | 获取设备属性、使用状态 |
| 设备控制 | `DeviceControl.txt` | 关机重启、静默安装、WiFi 设置 |
| 设备属性 | `DeviceProperty.txt` | 系统配置、亮度音量、语言时区 |
| 设备开关 | `DeviceSwitch.txt` | 系统功能开关控制 |
| 应用管理 | `App.txt` | 应用保活、开机自启动、Launcher |
| 投屏功能 | `Cast.txt` | Miracast 和 PICO 自研投屏 |
| 大空间 | `LargeSpace.txt` | VIO 追踪、Marker 设置 |
| 录音录屏 | `Record.txt` | 屏幕录制和音频录制 |
| 蓝牙 | `Bluetooth.txt` | 蓝牙设备管理 |
| 数据类型 | `DataType.txt` | 枚举、回调、结构体定义 |
| 错误码 | `ErrorCode.txt` | 完整错误码列表 |

### Unity SDK API

| 模块 | 文件 | 说明 |
|------|------|------|
| 概览 | `00-main.txt` | SDK 介绍、平台服务 |
| PXR_Boundary | `PXR_Boundary.txt` | 安全边界、防护系统 |
| PXR_Enterprise | `PXR_Enterprise.txt` | 企业级功能接口 |
| PXR_FoveationRendering | `PXR_FoveationRendering.txt` | 注视点渲染优化 |
| PXR_HandTracking | `PXR_HandTracking.txt` | 手势追踪、手势识别 |
| PXR_Input | `PXR_Input.txt` | 手柄输入、按键事件 |
| PXR_MixedReality | `PXR_MixedReality.txt` | MR 功能、透视模式 |
| PXR_MotionTracking | `PXR_MotionTracking.txt` | 运动追踪、定位 |
| PXR_System | `PXR_System.txt` | 系统功能、设备信息 |

## 使用建议

1. **快速查找**: 使用文件搜索功能在 `.txt` 文件中查找关键词
2. **构建上下文**: 将相关 API 文档内容复制到 Agent 上下文中使用
3. **离线查阅**: 所有文档已本地化，无需联网即可访问

## 系统版本说明

### 安卓 API (TobService)

| TobService 版本 | 设备系统版本 |
|----------------|-------------|
| v4.3.24 | PICO 4 Ultra E PUI 5.14.4 |
| v4.3.22 | PICO 4 Ultra E PUI 5.13.3 |
| v4.3.20 | PICO 4 Ultra E PUI 5.13.3 |
| v4.3.18 | PUI 5.12.0 |
| v4.3.16 | PUI 5.11.0 |
| v4.3.12 | PUI 5.9.8 |
| v4.3.10 | PUI 5.9.0 |
| v4.3.6 | PUI 5.8.0 |
| v4.3.4 | PUI 5.7.0 |

### Unity SDK

- 版本: Unity Integration SDK 3.x
- 支持 Unity: 2020.3 LTS 及以上

## 注意事项

1. 部分接口需要特殊权限或 Device Owner 权限
2. 不同设备型号支持的接口可能有差异
3. 建议在实际开发前查阅官方最新文档

## 免责声明

本文档内容由 PICO 官方提供，本仓库仅做整理和备份。如有更新，请以官方文档为准。

---

**最后更新**: 2025-02-19
