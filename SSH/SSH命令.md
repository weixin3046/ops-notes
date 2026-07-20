# SSH 命令

## 连接与登录

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `ssh` | 远程登录 | `ssh user@192.168.1.10`；`ssh -p 2222 user@host` 指定端口 |
| `ssh -i` | 指定私钥登录 | `ssh -i ~/.ssh/id_rsa user@host` |
| `ssh -N -L` | 本地端口转发 | `ssh -N -L 8080:localhost:80 user@host` |
| `ssh -N -R` | 远程端口转发 | `ssh -N -R 9000:localhost:3000 user@host` |
| `exit` | 断开连接 | `exit` 或 `Ctrl+D` |

## 密钥管理

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `ssh-keygen` | 生成密钥对 | `ssh-keygen -t ed25519 -C "备注"`；`ssh-keygen -t rsa -b 4096` |
| `ssh-copy-id` | 上传公钥到服务器（免密登录） | `ssh-copy-id user@host`；`ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 2222 user@host` |
| `ssh-add` | 添加私钥到 agent | `ssh-add ~/.ssh/id_ed25519` |
| `ssh-agent` | 启动密钥代理 | `eval $(ssh-agent)` |

公钥默认位置：`~/.ssh/id_ed25519.pub`（服务器端写入 `~/.ssh/authorized_keys`）

## 文件传输

| 命令 | 说明 | 常用示例 |
| --- | --- | --- |
| `scp` | 基于 SSH 复制 | `scp file user@host:/path/` 上传；`scp user@host:/path/file .` 下载；`scp -r dir user@host:/path/` 递归 |
| `scp -P` | 指定端口（大写 P） | `scp -P 2222 file user@host:/path/` |
| `sftp` | 交互式文件传输 | `sftp user@host`，然后 `put file` / `get file` / `ls` / `cd` |
| `rsync` | 增量同步（高效） | `rsync -avz dir/ user@host:/path/`；`rsync -avz -e "ssh -p 2222" file user@host:/path/` |

## 配置文件 `~/.ssh/config`

为常用主机设置别名，免输地址和端口：

```
Host myserver
    HostName 192.168.1.10
    Port 2222
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

之后直接 `ssh myserver` 即可登录。

## 服务端常用操作

| 操作 | 命令 |
| --- | --- |
| 重启 SSH 服务 | `sudo systemctl restart sshd`（部分系统为 `ssh`） |
| 查看 SSH 服务状态 | `sudo systemctl status sshd` |
| 服务端配置文件 | `/etc/ssh/sshd_config` |
| 禁用密码登录（仅密钥） | `sshd_config` 中设置 `PasswordAuthentication no` |
| 修改默认端口 | `sshd_config` 中修改 `Port 22` |

## 常见问题排查

| 问题 | 排查命令 |
| --- | --- |
| 连接过程调试 | `ssh -vvv user@host` 输出详细日志 |
| 端口是否通 | `telnet host 22` 或 `nc -zv host 22` |
| 权限问题 | `chmod 700 ~/.ssh`；`chmod 600 ~/.ssh/authorized_keys`；`chmod 600 ~/.ssh/id_ed25519` |
| 查看已建立连接 | `who` / `w` / `last` |
