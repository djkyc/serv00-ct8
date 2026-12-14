# s5

Serv00 / CT8 的 SOCKS5 一键安装脚本（菜单式：安装、端口管理、配置修改、查看、卸载、重启、创建 `s5` 快捷方式）。

## 运行

```bash
bash <(curl -Ls https://raw.githubusercontent.com/djkyc/serv00-ct8/main/s5/os.sh)
```

或下载后运行：

```bash
curl -Ls https://raw.githubusercontent.com/djkyc/serv00-ct8/main/s5/os.sh -o ~/s5.sh && bash ~/s5.sh
```

## 支持

- 主机：Serv00 / CT8（依赖 `devil` 命令管理域名和端口，普通 VPS / NAS / OpenWrt 不能用一键安装）
- 系统：FreeBSD（Serv00 / CT8 环境），Python 3.11
- 架构：核心 `get.py` + `s5.enc` 是纯 Python，与 CPU 架构无关（x86_64 / ARM64 等均可），前提是能装上 `python-dotenv`、`pycryptodome`、`setproctitle` 三个依赖
- 协议：SOCKS5（账号密码认证），仅 IPv4 监听
