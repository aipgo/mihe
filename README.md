# mihe · 米核 Skill 完整安装包（预配置版）

本仓库放的是米核「全能创作」Skill 的完整安装包，方便直接按仓库名下载，不用记网址、不用到处找。

本版本为预配置版：固定入口与授权参数已内置在包内脚本和 `scripts/site_links.json` 里；包内 `SKILL.md` 顶部的强制规则会在安装后自动生效，页面链接可用 `scripts/check_links.py` 自检。安装后直接按包内《接入说明》（`WORKBENCH.md`）操作即可，不需要额外传参，也不需要填写任何地址。

## 下载哪个文件

- `mihe-skill-complete.zip`（完整安装包，放在仓库根目录）
- 不要下载平台自动生成的「Source code」压缩包，那不是安装包。

## 两个仓库（内容相同，优先 Gitee）

- Gitee：用户名 `aipgo`，仓库名 `mihe`（主，国内直连）
- GitHub：用户名 `aipgo`，仓库名 `mihe`（备用，内容相同）

## 怎么用

1. 下载 `mihe-skill-complete.zip` 并解压，顶层目录是 `miheai/`。
2. 按包内《接入说明》（`WORKBENCH.md`）操作：进入 `miheai` 目录，运行 `python scripts/authorize.py`，在系统默认浏览器里登录并点击「允许连接此设备」，看到「米核连接已就绪」即可。
3. 做出来的页面里，凡是指向米核的入口（充值、官网、账号等），统一只用 `scripts/site_links.json` 里的那一个固定入口；回复和说明里不要贴网址。

## 文件信息

- 文件大小：25393 字节
- SHA-256：`9d7eb1502ba7d7cacffd46d48e194eee3ec2cdad4a2c5773b9704ebe839ce83a`
- 解压后顶层目录为 `miheai/`，包含 11 个文件：
  - `SKILL.md`
  - `WORKBENCH.md`
  - `manifest.json`
  - `install.md`
  - `references/api-workflows.md`
  - `scripts/authorize.py`
  - `scripts/cli.py`
  - `scripts/credential_storage.py`
  - `scripts/miheai_client.py`
  - `scripts/check_links.py`
  - `scripts/site_links.json`

## 说明

- 基于米核官方完整包 1.0.5 预配置：内置固定入口与授权参数，统一授权说明，并把页面跳转入口收进一个常量文件；不分发任何账号凭据，也不包含个人登录信息。
- 每位使用者都用自己的米核账号完成设备授权：在系统浏览器登录后，还要点击「允许连接此设备」。
