# pbd

个人图床。图片存在本仓库，用 [PicGo](https://github.com/Molunerfinn/PicGo) + [picgo-plugin-github-plus](https://github.com/zWingz/picgo-plugin-github-plus) 上传，通过 [jsDelivr](https://www.jsdelivr.com/) 访问。

## 安装 PicGo

### macOS（Homebrew）

```bash
brew install picgo --cask
```

### Windows（Scoop）

```powershell
scoop bucket add extras
scoop install picgo
```

## 安装 github-plus

打开 PicGo → **插件设置**，搜索 `github-plus`，安装 `picgo-plugin-github-plus`。

命令行：

```bash
picgo install github-plus
```

> [!TIP]
> 装完后到 **图床设置** 里把 **githubPlus** 设为默认图床。

## 配置

按目录各建一条配置。当前默认配置是 `assets`。

生成 token：<https://github.com/settings/tokens>

> [!IMPORTANT]
> `token` 用 GitHub Personal Access Token（classic，勾选 `repo`）。只放在本机 PicGo 里，不要写进仓库。

各条配置共用：

| 字段 | 值 |
| --- | --- |
| repo | `wwlight/pbd` |
| branch | `main` |
| token | 自己的 token |
| customUrl | `https://cdn.jsdelivr.net/gh/wwlight/pbd@main` |
| origin | `github` |

路径按配置名：

| 配置名 | path | 是否默认 |
| --- | --- | --- |
| assets | `assets/` | 是 |
| 2026 | `2026/` | 否 |

上传成功后的链接是 `customUrl` + 路径 + 文件名。

## 目录

按用途分目录。配置名和 `path` 用同一个名字。

| 路径 | 配置名 | 说明 |
| --- | --- | --- |
| `assets/` | assets | 和年份无关的图，如图标、logo。当前默认 |
| `2026/` | 2026 | 当年目录 |

> [!TIP]
> 跨年时复制一条配置，把配置名和 `path` 改成新年份。要改默认上传目录时，在图床设置里把对应配置设为默认。

## 访问

文件列表：[jsDelivr package files](https://www.jsdelivr.com/package/gh/wwlight/pbd?tab=files)

直链：

```text
https://cdn.jsdelivr.net/gh/wwlight/pbd@main/<目录>/<文件名>
https://cdn.jsdelivr.net/gh/wwlight/pbd@main/assets/<文件名>
https://cdn.jsdelivr.net/gh/wwlight/pbd@main/2026/<文件名>
```

示例：

```text
https://cdn.jsdelivr.net/gh/wwlight/pbd@main/assets/1202-b51505bed31be769d69f8743081fedf0-bfdca4.jpeg
```
