# 清晏 · Halcyon 签名更新制品

本仓库是 macOS 应用「清晏 · Halcyon」的 Sparkle 更新源，只放更新索引和安装包的校验值，不包含源码。

源码、下载说明和问题反馈都在 [Serein-Zhang/Halcyon](https://github.com/Serein-Zhang/Halcyon)。请不要在本仓库提 issue。

## 文件

- `appcast.xml`：Sparkle 更新索引，应用从 https://raw.githubusercontent.com/Serein-Zhang/Halcyon-Updates/main/appcast.xml 读取。每个条目指向 [Releases](https://github.com/Serein-Zhang/Halcyon-Updates/releases) 中的更新 ZIP，并附带 EdDSA 签名。
- `Halcyon-<版本>-build<构建号>.zip.sha256`：对应更新 ZIP 的 SHA-256 校验值，格式为 `shasum` 的 `<哈希>  <ZIP 文件名>`。

## 校验安装包

1. 下载 ZIP，文件名保持与 `.sha256` 文件里记录的一致，例如 `Halcyon-0.3.1.zip`，不要带 ` (1)` 之类的后缀。
2. 把 ZIP 和对应的 `.sha256` 放在同一目录，运行：

```sh
shasum -a 256 -c Halcyon-0.3.1-build5.zip.sha256
```

校验通过时输出 `Halcyon-0.3.1.zip: OK`。`shasum` 是 macOS 自带命令。校验值只能说明下载完整；应用更新时还会用内嵌公钥验证 EdDSA 签名。

## English

This repository hosts the Sparkle update feed for the macOS app 清晏 · Halcyon. It contains only the update index and the SHA-256 checksums of the update archives. The source code is not here.

Source code, downloads and issue tracking are at [Serein-Zhang/Halcyon](https://github.com/Serein-Zhang/Halcyon). Please do not open issues in this repository.

### Files

- `appcast.xml`: the Sparkle update index, which the app reads from https://raw.githubusercontent.com/Serein-Zhang/Halcyon-Updates/main/appcast.xml. Each item points to an update ZIP in [Releases](https://github.com/Serein-Zhang/Halcyon-Updates/releases) and carries an EdDSA signature.
- `Halcyon-<version>-build<build>.zip.sha256`: the SHA-256 checksum of the matching update ZIP, in `shasum` format: `<hash>  <ZIP file name>`.

### Verifying an archive

1. Download the ZIP and keep the file name recorded in the `.sha256` file, for example `Halcyon-0.3.1.zip`. Do not keep a suffix such as ` (1)`.
2. Put the ZIP and its `.sha256` file in the same directory, then run:

```sh
shasum -a 256 -c Halcyon-0.3.1-build5.zip.sha256
```

A successful check prints `Halcyon-0.3.1.zip: OK`. `shasum` ships with macOS. The checksum only confirms the download is complete; when the app updates, it also verifies the EdDSA signature with the public key built into the app.
