# actionlint for TerraMaster TOS

在终端使用 actionlint 检查 GitHub Actions 工作流文件。上游开发者为 rhysd and the actionlint contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-actionlint/releases)

进入含有 GitHub Actions 工作流的仓库，检查其中一个 YAML 文件。将 `ci.yml` 替换为项目中的文件名。

```sh
actionlint .github/workflows/ci.yml
```

## 隐私与来源

命令在 TNAS 本地静态分析工作流。输出可能包含工作流文件路径和有关片段。环境中可用的 ShellCheck 或 Pyflakes 能扩展对内联脚本的检查。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://rhysd.github.io/actionlint) · [对应版本源码](https://github.com/rhysd/actionlint/tree/v1.7.12) · [上游源码与用法](https://github.com/rhysd/actionlint)
