# EplStudio Scoop Bucket

由 EplStudio 发布方维护的 Scoop 软件源（非 Scoop Extras 官方收录）。  
Publisher-maintained Scoop bucket for EplStudio, independent of the community Extras bucket.  
Bucket Scoop resmi dari penerbit EplStudio, terpisah dari bucket komunitas Extras.

[官方网站 / Website / Situs resmi](https://ssbi.cn/) · [EplStudio Releases](https://github.com/sfgzs/EplStudio/releases)

## 安装 / Install / Instalasi

需要 Windows x64、[Scoop](https://scoop.sh/) 和 Git。已安装 Scoop 的用户可执行：

```powershell
scoop bucket add eplstudio https://github.com/sfgzs/scoop-bucket
scoop install eplstudio/eplstudio
```

Requires Windows x64, Scoop and Git. The commands above install the official portable ZIP and create a Start Menu shortcut.

Memerlukan Windows x64, Scoop, dan Git. Perintah di atas memasang versi portabel resmi dan membuat pintasan menu Start.

## 更新与卸载 / Update and uninstall / Pembaruan dan hapus

```powershell
scoop update
scoop update eplstudio
scoop uninstall eplstudio
```

将项目文件保存在软件安装目录之外，并通过 Scoop 管理此次安装的版本更新。  
Save your project files outside Scoop's app directory; use Scoop to update this installation.  
Simpan proyek di luar direktori aplikasi Scoop dan gunakan Scoop untuk memperbarui instalasi ini.

## 当前版本 / Current package / Versi saat ini

- Version: **0.5.0**
- Architecture: Windows x64
- Download: [Official EplStudio release ZIP](https://github.com/sfgzs/EplStudio/releases/download/v0.5.0/EplStudio-0.5.0-win-x64.zip)
- SHA-256: `c42524a13a354c5fdb8a33b64f9b663da33d29c08ca7040c24d5db450bd469a8`
- Package: [bucket/eplstudio.json](bucket/eplstudio.json)

The package manifest references the author's unchanged official release. EplStudio is proprietary freeware for personal and commercial use under its included license. The package is currently unsigned. Keep Windows security protections enabled, and verify the official release and hash before installing.

[Windows Scoop installation, startup and uninstall test](https://github.com/sfgzs/EplStudio/actions/runs/51862825595) · [Independent ClamAV scan of original EXE and ZIP](https://github.com/sfgzs/EplStudio/actions/runs/51863534064). These tests are not a guarantee of safety or full application functionality.

## Support / 技术支持 / Dukungan

- [EplStudio support and troubleshooting](https://ssbi.cn/support.html)
- [EplStudio product issues](https://github.com/sfgzs/EplStudio/issues)
- [Bucket installation issues](https://github.com/sfgzs/scoop-bucket/issues)
