# Chronos-3 Offline CPU Deployment Bundle (RHEL 7.5+)

本仓库用于存放 **Amazon Chronos-3 (`chronos-3-small`)** 的全独立离线 CPU 部署包（通过 [GitHub Releases](https://github.com/Kmykun1/Chronos-3/releases) 分发），专为无外网、无可用 Python 环境且底层为 `glibc 2.17` 的 **Red Hat Enterprise Linux 7.5+**（Linux `x86_64`）环境构建。

## 下载与使用

1. 前往 **[Releases](https://github.com/Kmykun1/Chronos-3/releases)** 页面下载 `chronos-3-small-rhel7-cpu.zip`（以及可选的 `.sha256` 校验文件）。
2. 将 zip 包传入内网 RHEL 7.5 机器后解压即用（无需 root 权限、无需 Docker、无需安装 Python）：

```bash
# （可选）校验文件完整性
sha256sum -c chronos-3-small-rhel7-cpu.zip.sha256

# 解压并运行离线自检与推理示例
unzip chronos-3-small-rhel7-cpu.zip
cd chronos-3-small-rhel7-cpu
./run_demo.sh

# 运行你自己的推理脚本
./bin/python3 /path/to/your_script.py
```

## 环境规格

- **Python**：3.12.16（独立便携运行时）
- **兼容层**：内置 AlmaLinux 8 私有 `glibc 2.28` + `libstdc++` 运行库（通过 `--inhibit-cache` 仅作用于 Python 进程，不污染宿主机系统库）
- **核心库**：`torch 2.16.0+cpu`、`chronos-forecasting 3.0.0`、`transformers 5.27.1`、`accelerate 1.16.0`、`pandas 3.1.2`、`numpy 2.6.0`、`pyarrow 27.0.0`
- **内置模型**：`amazon/chronos-3-small`（156M 参数，Apache 2.0）
