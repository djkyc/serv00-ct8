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

- 主机：只支持 Serv00 / CT8（加密核心 `s5.enc` + `get.py` 解密运行，依赖 `devil` 命令管理域名和端口）
- 系统 / 架构：Serv00 / CT8 的 FreeBSD x64 环境，Python 3.11，依赖 `python-dotenv`、`pycryptodome`、`setproctitle`
- 协议：SOCKS5（账号密码认证），仅 IPv4 监听
