# C4851

VPS 一键重装系统脚本（公开上游脚本原版，未修改）。

## reinstall.sh（推荐，支持 Ubuntu 24.04）

```bash
bash <(wget --no-check-certificate -qO- 'https://raw.githubusercontent.com/so1-19/C4851/main/reinstall.sh') ubuntu 24.04 --password '你的密码'
```

- 支持 Ubuntu 18.04 / 20.04 / 22.04 / **24.04** / 26.04，以及 Debian、Alpine 等
- `--password` 传 root 密码（请替换为你自己的密码，不要写进任何文件）

## InstallNET.sh（经典版，最高 Ubuntu 20.04）

```bash
bash <(wget --no-check-certificate -qO- 'https://raw.githubusercontent.com/so1-19/C4851/main/InstallNET.sh') -u 20.04 -v 64 -p <你的密码>
```

- `-u 20.04`：安装 Ubuntu 20.04
- `-v 64`：64 位
- `-p <你的密码>`：设置 root 密码

注意：此脚本 Ubuntu 版本映射最高只到 20.04，要装 24.04 请用上面的 reinstall.sh。

## 全自控版说明

`reinstall/` 目录里放着 reinstall.sh 运行时要拉的全部配套文件（trans.sh、ttys.sh、fix-eth-name、debian.cfg 等，共 34 个），除 windows-frpc.xml 外都是上游原版（那个文件上游是 UTF-16，GitHub 快照只收 UTF-8，已转 UTF-8 并改声明，解析后内容一致）。上游是 GPL-3.0，LICENSE 一并放在 `reinstall/` 里。

reinstall.sh 与 reinstall.bat 里的配套文件地址已改成本仓（`https://raw.githubusercontent.com/so1-19/C4851/main/reinstall`），不再从上游拉。系统镜像仍走各发行版官方源。
