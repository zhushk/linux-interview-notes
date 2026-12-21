# Linux 面试八股笔记

## 一、Linux 基础概念

### 1.1 操作系统与 Linux 组成

- 操作系统：系统软件的一种，充当用户与计算机硬件之间的桥梁，负责调度管理 CPU、内存、硬盘、网卡、显示器等硬件。
- 计算机 = 硬件 + 软件；常见操作系统：PC 端 Windows / Linux / macOS，移动端 Android / iOS / 鸿蒙。
- Linux 诞生：1991 年由林纳斯·托瓦兹（Linus Torvalds）创建，免费开源，官网 `https://www.kernel.org`。
- Linux 系统 = Linux 内核 + 系统级应用程序。内核提供 CPU、内存、文件系统、网络、IO 等最核心调度能力；系统级应用程序（文件管理器、播放器等）调用内核功能工作。
- 发行版 = 内核 + 系统级应用程序的完整封装（CentOS、Ubuntu 等）。基础命令通用，差异主要在软件安装等部分操作（CentOS 用 yum，Ubuntu 用 apt）。

### 1.2 环境、远程连接与虚拟机

- 虚拟机：通过虚拟化技术模拟硬件，并在虚拟硬件上安装真实操作系统；VMware WorkStation（Windows）/ VMware Fusion（macOS）。
- 命令行 vs 图形化：Linux 图形化不好用且不稳定，命令行更高效、资源占用低、更稳定，是企业与开发主流用法。
- FinalShell：通过 SSH 远程连接 Linux（依赖 `sshd` 服务、22 端口），解决跨 VMware 窗口复制粘贴、文件上传下载不便的问题；先 `ifconfig` 查 IP 再配置连接。
- WSL（Windows Subsystem for Linux）：Windows 自带 Linux 子系统，直连物理硬件、无需虚拟整套硬件，轻量省内存；但直连主机，误操作可能损坏个人文件，练习推荐用虚拟机。
- 快照：保存虚拟机某一时刻状态，系统损坏时可一键还原；建议关机状态下制作（开机也可但较慢）。
- 易错点：虚拟机默认 DHCP 动态获取 IP，重启后可能变 IP，导致 FinalShell 连接与 hosts 映射失效，需配置固定 IP。

## 二、目录结构与路径

- Linux 目录为树形结构，只有一个顶级目录 root（`/`），没有 Windows 的 C/D 盘符概念；开头的 `/` 表示根目录，其余 `/` 表示层级分隔符。
- HOME 目录：普通用户默认 `/home/用户名`，root 为 `/root`；终端启动时默认工作目录即当前用户的 HOME。
- 命令通用格式：`command [-options] [parameter]`，`[]` 表示可选；查帮助用 `命令 --help`，查详细手册用 `man 命令`（可 `man ls > ls-man.txt` 导出）。

| 路径类型 | 起点 | 示例 | 说明 |
|---|---|---|---|
| 绝对路径 | 根目录 `/` | `/home/itheima/Desktop` | 以 `/` 开头 |
| 相对路径 | 当前工作目录 | `Desktop`、`test/a.txt` | 不以 `/` 开头 |
| 特殊符 `.` | 当前目录 | `cd ./Desktop` | 等同 `cd Desktop` |
| 特殊符 `..` | 上级目录 | `cd ../..` | 回退两级 |
| 特殊符 `~` | 用户 HOME | `cd ~`、`~/test` | 等价于 `/home/用户名` |

![Linux目录结构树](images/01-tree.png)

## 三、Linux 基础命令速查

### 3.1 目录与文件操作

| 命令 | 常用语法 | 核心作用与要点 |
|---|---|---|
| ls | `ls [-a -l -h] [路径]` | 列目录内容；`-a` 显示 `.` 开头隐藏文件，`-l` 列表详情，`-h` 需配合 `-l` 显示易读大小，选项可合并 `-la` |
| pwd | `pwd` | Print Work Directory，输出当前工作目录 |
| cd | `cd [目标目录]` | Change Directory，无参数回到 HOME |
| mkdir | `mkdir [-p] 路径` | 建目录；`-p` 自动创建不存在的父目录，可一次建多层 |
| touch | `touch 文件路径` | 创建文件（无选项，参数必填） |
| cat | `cat 文件路径` | 一次性显示全部内容 |
| more | `more 文件路径` | 分页查看；空格翻页，`q` 退出 |
| cp | `cp [-r] 源 目标` | 复制；复制文件夹必须带 `-r`（递归），否则不生效 |
| mv | `mv 源 目标` | 移动或改名；目标路径不存在时执行改名 |
| rm | `rm [-r -f] 参数...` | 删除；删目录必须 `-r`，`-f` 强制不提示（root 常用）；支持多个路径与 `*` 通配符 |

### 3.2 查找、过滤与文本处理

| 命令/符号 | 常用语法 | 核心作用与要点 |
|---|---|---|
| which | `which 命令` | 查看命令的可执行程序文件路径 |
| find | `find 路径 -name 关键字` / `find 路径 -size +100M` | 按名查找（支持 `*` 通配符）；按大小查找，单位 `k`（小写）、`M`、`G`，`+` 大于、`-` 小于 |
| grep | `grep [-n] 关键字 文件路径` | 按关键字过滤行，`-n` 显示行号；含空格或特殊字符时关键字加双引号 |
| wc | `wc [-c -m -l -w] 文件路径` | `-c` 字节、`-m` 字符、`-l` 行、`-w` 单词；不带选项默认统计行/词/字节数 |
| 管道符 | 竖线符号连接左右命令 | 左侧命令输出作为右侧命令输入，可多级嵌套 |
| echo | `echo 内容` | 输出内容，含空格等特殊字符建议加双引号 |
| 反引号 | 飘号包围命令 | 被反引号包围的内容先作为命令执行，再参与外层命令；如 echo 配合反引号包围的 pwd 输出当前目录 |
| 重定向 | `>` 覆盖、`>>` 追加 | 将左侧结果写入右侧文件，如 `echo "Hi" >> log.txt` |
| head / tail | `head [-n] 文件` / `tail [-f] [-num] 文件` | 查看头/尾部内容；`tail -f` 持续跟踪日志追加，默认显示尾部 10 行 |

组合示例：`cat a.txt | grep it | wc -l`（先过滤关键字，再统计行数）。

### 3.3 基础命令易错点

- `-h` 必须搭配 `-l` 使用；隐藏文件以 `.` 开头，只有 `ls -a` 可见。
- `cp`、`rm` 操作文件夹必须加 `-r`；`mv` 目标不存在会变成改名；`rm -f` 仅抑制确认提示，root 下 `rm -rf /` 或 `rm -rf /*` 等价于格式化系统。
- `grep`、`wc` 的文件路径参数均可作为管道输入；`find -size` 的 `k` 必须小写。
- `man` 手册多为英文，可用 `>` 重定向到文件后再查阅；`--help` 更简洁。

## 四、vi / vim 编辑器

- vim 是 vi 的增强版，兼容全部 vi 指令，支持语法高亮；`vim 文件路径` 文件不存在则新建。
- 三种模式：命令模式（入口/出口，按键被解释为命令）→ 输入模式（`i` 进入，自由编辑，`Esc` 退回命令模式）→ 底线命令模式（命令模式下输入 `:` 进入，用于保存退出）。

| 命令模式按键 | 作用 | 命令模式按键 | 作用 |
|---|---|---|---|
| i | 进入输入模式 | Esc | 退回命令模式 |
| dd / ndd | 删除当前行 / 向下删 n 行 | yy / nyy | 复制当前行 / 复制 n 行 |
| p / u | 粘贴 / 撤销 | ctrl + r | 反撤销 |
| gg / G | 跳到首行 / 尾行 | dG / dgg | 向下全删 / 向上全删 |
| d$ / d0 | 删到行尾 / 行首 | 0 / $ | 跳到行首 / 行尾 |
| ↑↓←→ 或 k j h l | 移动光标 | PgUp / PgDn | 上 / 下翻页 |
| / | 进入搜索模式 | n / N | 向下 / 向上继续搜索 |

| 底线命令 | 作用 | 底线命令 | 作用 |
|---|---|---|---|
| `:wq` | 保存并退出 | `:q` | 仅退出 |
| `:q!` | 强制退出不保存 | `:w` | 仅保存 |
| `:set nu` | 显示行号 | `:set paste` | 设置粘贴模式 |

![vi命令模式快捷键1](images/05-vi-keys1.png)
![vi命令模式快捷键2](images/06-vi-keys2.png)
![vi底线命令模式](images/07-vi-lastline.png)

- 易错点：输入模式下快捷键无效，必须先按 `Esc` 回命令模式；`ctrl + d` 可退出登录但不能退出 vi；未保存修改时 `:q` 会报错，需 `:q!`。

## 五、用户与权限（高频考点）

### 5.1 root、su 与 sudo

- root 是超级管理员，拥有最大权限；普通用户在自己 HOME 目录内基本不受限，出了 HOME 大多数位置仅有只读和执行权限。
- `su [-] [用户]`：切换用户；`-` 表示切换后加载环境变量（建议带上），省略用户默认切到 root；`exit` 或 `ctrl + d` 退回上一用户；普通用户切 root 需密码，root 切其他用户免密。
- `sudo 命令`：为单条命令临时赋予 root 权限，不建议长期以 root 登录操作。
- 配置 sudo：root 执行 `visudo` 编辑 `/etc/sudoers`，末尾追加 `用户名 ALL=(ALL) NOPASSWD: ALL`，其中 `NOPASSWD` 表示免密码。

### 5.2 用户与用户组管理（均需 root 执行）

| 命令 | 用法 | 要点 |
|---|---|---|
| groupadd / groupdel | `groupadd 组名` / `groupdel 组名` | 创建 / 删除用户组 |
| useradd | `useradd [-g 组名] [-d HOME路径] 用户名` | 不指定 `-g` 会创建同名组并加入；`-d` 指定 HOME，默认 `/home/用户名` |
| userdel | `userdel [-r] 用户名` | `-r` 同时删除 HOME 目录，不加则保留 |
| id | `id [用户名]` | 查看用户所属组，省略则查自身 |
| usermod | `usermod -aG 组名 用户名` | 将用户追加到指定用户组 |
| getent | `getent passwd` / `getent group` | 查全部用户（7 段：用户名:密码x:UID:GID:描述:HOME:终端）/ 全部组（3 段：组名:组认证x:GID） |

- Linux 权限管控分用户级别与用户组级别，一个用户可加入多个组。

### 5.3 权限解读与修改

- `ls -l` 输出前三部分：权限 10 位、所属用户、所属用户组。
- 10 位权限：第 1 位表示类型（`-` 文件、`d` 文件夹、`l` 软链接）；后 9 位每 3 位一组，依次是所属用户 u、所属用户组 g、其他用户 o 的 `rwx`，`-` 表示无该权限。例：`drwxr-xr-x`。

| 权限 | 对文件的含义 | 对文件夹的含义 |
|---|---|---|
| r（读） | 可查看文件内容 | 可 `ls` 查看目录内容 |
| w（写） | 可修改文件内容 | 可在目录内创建、删除、改名 |
| x（执行） | 可作为程序执行 | 可 `cd` 进入该目录 |

- 数字法：`r=4`、`w=2`、`x=1`，累加得 0~7：0 `---`、1 `--x`、2 `-w-`、3 `-wx`、4 `r--`、5 `r-x`、6 `rw-`、7 `rwx`。例：`751` = `rwxr-x--x`，`644` = `rw-r--r--`。
- `chmod [-R] 权限 文件`：仅文件/目录所属用户或 root 可改；支持数字 `chmod 751 a.txt`、字母 `chmod u=rwx,g=rx,o=x a.txt`；`-R` 对目录内全部内容递归生效。
- `chown [-R] [用户][:用户组] 文件`：仅 root 可执行；`chown root a.txt` 改属主，`chown :root a.txt` 改属组，`chown root:itheima a.txt` 同时改，-R 递归。

![ls-l权限标注](images/02-ls-perm.png)
![权限10槽位](images/03-perm-slots.png)
> 说明：「权限数字序号」在课件中为纯文字表格，无对应图片，此处直接以文字与上述数字清单呈现即可，不需插图。

- 易错点：目录有 `r` 无 `x` 时只能 `ls` 文件名，不能 `cd` 进入或访问文件元数据；目录无 `w` 则不能新建/删除文件；`chmod` 非属主且非 root 会失败；`chown` 普通用户无权执行。

## 六、实用操作与系统管理

### 6.1 终端快捷键与历史命令

| 快捷键/命令 | 作用 |
|---|---|
| ctrl + c | 强制停止程序，或中断错误输入重新输入 |
| ctrl + d | 退出账户登录或特定程序页面（不能退出 vi） |
| history / `!命令前缀` | 查看历史命令 / 自动执行上一次匹配前缀的命令 |
| ctrl + r | 搜索历史命令，回车直接执行，左右键取出但不执行 |
| ctrl + a / ctrl + e | 光标跳到命令开头 / 结尾 |
| ctrl + ← / ctrl + → | 向左 / 向右跳一个单词 |
| ctrl + l / clear | 清空终端屏幕 |

### 6.2 软件安装与服务管理

- yum（CentOS，RPM 包管理器，自动解决依赖）/ apt（Ubuntu）：`yum [-y] install|remove|search 软件名`，需 root 权限且需联网，`-y` 自动确认。例：`yum -y install wget`。
- systemctl：`systemctl start|stop|restart|status|enable|disable 服务名`，管理启动、停止、状态、开启/关闭开机自启。内置服务：`NetworkManager`、`network`、`firewalld`、`sshd`（FinalShell 远程登录依赖）；第三方软件（如 `ntpd`、`httpd`）安装后若自动注册即可直接管理，否则需手动注册。

### 6.3 软链接、日期、时区与时间同步

- 软链接：`ln -s 被链接对象 链接路径`，类似 Windows 快捷方式，只是指向而非物理移动；源文件删除或被移动后链接失效。例：`ln -s /etc/yum.conf ~/yum.conf`。
- `date [-d] [+格式化字符串]`：格式化符 `%Y` 年、`%y` 两位年、`%m` 月、`%d` 日、`%H` 时、`%M` 分、`%S` 秒、`%s` 自 1970-01-01 UTC 起的秒数；含空格的格式串需加双引号；`-d` 配合 `year/month/day/hour/minute/second` 做日期加减。
- 改时区为东八区（root）：删除 `/etc/localtime`，执行 `ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime`。
- NTP 时间同步：`yum -y install ntp`，`systemctl start ntpd` 与 `systemctl enable ntpd` 定期自动校准；手动校准 `ntpdate -u ntp.aliyun.com`（需 root）。

### 6.4 IP、主机名、域名解析与固定 IP

- IPv4 格式 `a.b.c.d`（各段 0~255）；`ifconfig` 查看 IP（命令缺失时 `yum -y install net-tools`）。
- 特殊 IP：`127.0.0.1` 本机回环；`0.0.0.0` 可指本机、用于端口绑定表示监听所有地址、在白名单中表示允许任意 IP。
- 主机名：`hostname` 查看，`hostnamectl set-hostname 名称` 修改（需 root），重新登录 FinalShell 生效。
- 域名解析顺序：先查本机 hosts 文件（Linux `/etc/hosts`，Windows `C:\Windows\System32\drivers\etc\hosts`），查不到再请求 DNS 服务器（如 `114.114.114.114`、`8.8.8.8`）。
- 固定 IP 原因：DHCP 动态分配导致重启后 IP 变化，远程连接与主机名映射需频繁修改。做法：先在 VMware 中设定网段与网关，再编辑 `/etc/sysconfig/network-scripts/ifcfg-ens33`（`BOOTPROTO="static"`、`IPADDR`、`NETMASK`、`GATEWAY`、`DNS1`、`ONBOOT="yes"`），最后 `systemctl restart network`。

### 6.5 网络传输与端口

| 命令 | 用法 | 要点 |
|---|---|---|
| ping | `ping [-c 次数] IP或主机名` | 测试网络连通性，不加 `-c` 会无限持续 |
| wget | `wget [-b] url` | 非交互式下载；`-b` 后台下载并写日志 `wget-log`，可用 `tail -f wget-log` 观察；下载未完成会残留不可用文件需清理 |
| curl | `curl [-O] url` | 发起 HTTP 请求获取信息，`-O` 按远程文件名保存下载 |
| nmap | `nmap IP地址` | 查看目标 IP 对外暴露（开放）的端口，需安装 nmap |
| netstat | `netstat -anp` 配合 grep 过滤端口号 | 查看本机指定端口占用及进程号，需安装 net-tools；`0.0.0.0:端口` 表示允许外部访问 |

- 端口占用查询示例：`netstat -anp | grep 6000`（输出含监听地址与进程号）。
- 端口概念：IP 只能定位主机，端口定位主机上的具体程序；共 65535 个。

| 端口类别 | 范围 | 用途 |
|---|---|---|
| 公认端口 | 1~1023 | 系统内置或知名服务预留，如 SSH 22、HTTPS 443，勿随意占用 |
| 注册端口 | 1024~49151 | 松散绑定自定义程序/服务 |
| 动态端口 | 49152~65535 | 程序对外连接时临时作为出口使用 |

### 6.6 进程与主机状态监控（高频）

- 进程：程序运行后被操作系统注册为进程，并分配唯一 PID。
- `ps -ef` 查看全部进程全部信息，字段：`UID`（所属用户ID）、`PID`（进程号）、`PPID`（父进程号）、`C`（CPU占用率）、`STIME`（启动时间）、`TTY`（终端序号，`?` 表示非终端启动）、`TIME`（占用 CPU 时间）、`CMD`（进程名/启动命令）。常配合 `ps -ef | grep 关键字` 过滤。
- `kill [-9] 进程号`：关闭进程；不加 `-9` 发送关闭信号由进程自行处理，`-9` 强制杀死。
- `top`：类 Windows 任务管理器，默认每 5 秒刷新，`q` 或 `ctrl + c` 退出。首行含当前时间、运行时长、登录用户数、load average（1/5/15 分钟负载）；第二行 Tasks（running/sleeping/stopped/zombie）；第三行 `%Cpu(s)`（`us` 用户、`sy` 系统、`id` 空闲、`wa` IO 等待等）；第四五行物理内存与 Swap（total/free/used/buff/cache）。进程列：`PID`、`USER`、`PR`（越小越高）、`NI`（负高正低）、`VIRT`、`RES`、`SHR`、`S`（S 休眠/R 运行/Z 僵死）、`%CPU`、`%MEM`、`TIME+`、`COMMAND`。
- top 常用选项：`-p` 指定进程、`-d` 刷新间隔（默认 5s）、`-c` 显示完整命令、`-n` 指定刷新次数、`-b` 非交互批处理（常配合 `-n` 与重定向）、`-i` 不显示闲置/僵尸进程、`-u` 指定用户。交互按键：`h` 帮助、`M` 按 RES 排序、`P` 按 CPU 排序、`T` 按时间排序、`E`/`e` 切换内存单位、`1` 切换多核 CPU 展示、`i` 隐藏闲置进程、`c` 切换完整命令、`f` 选择展示项、`q` 退出。

![top首行负载](images/08-top-load.png)
![top选项说明](images/09-top-options.png)
![top交互式按键](images/10-top-interactive.png)

- `df [-h]`：查看磁盘空间占用，`-h` 易读单位。
- `iostat [-x] [刷新间隔] [刷新次数]`：查看 CPU 与磁盘 IO，重点 `tps`（每秒传输/IO 请求次数）、`rrqm/s`、`wrqm/s`（每秒合并读写请求）、`await`（IO 平均处理时间）、`%util`（磁盘利用率）。
- `sar -n DEV 刷新间隔 刷新次数`：查看网络接口统计，重点 `IFACE`、`rxpck/s`、`txpck/s`、`rxKB/S`、`txKB/S`（每秒收发包数与流量）。

### 6.7 环境变量

- 环境变量：操作系统运行时记录的 KeyValue 型关键信息，`env` 查看全部（如 `HOME`、`USER`、`PWD`）。
- `PATH`：以 `:` 分隔的命令搜索路径，执行命令时按顺序在各目录中查找程序本体，因此无论当前目录在哪都能执行命令。
- `$变量名` 取值，如 `echo $PATH`；与其他字符拼接时用 `${变量名}` 界定边界，如 `echo ${PATH}ABC`。
- 设置：临时 `export 变量名=变量值`；永久生效写入用户 `~/.bashrc`（当前用户）或 `/etc/profile`（所有用户），再 `source 配置文件` 立即生效或重新登录。
- 自定义命令任意目录可执行：`export PATH=$PATH:/自定义目录`（加入用户/系统配置文件可永久生效）。

### 6.8 文件上传下载与压缩解压

- FinalShell 下方文件视图支持右键下载与拖入上传；命令行方式需 `yum -y install lrzsz`，`rz` 上传、`sz 文件名` 下载（依赖终端软件支持，默认下载到桌面 `fsdownload` 文件夹）。
- tar 选项：`-c` 创建归档、`-x` 解压、`-v` 显示过程、`-f` 指定归档文件（必须在选项组合最后一位）、`-z` gzip 模式、`-C` 指定解压目录（单独使用）。`.tar` 仅归档几乎不减体积，`.tar.gz` 经 gzip 压缩显著减小体积。
- 压缩：`tar -cvf test.tar a.txt b.txt`；`tar -zcvf test.tar.gz a.txt b.txt`；`zip [-r] test.zip 源...`（含文件夹必须 `-r`）。
- 解压：`tar -xvf test.tar -C /目标目录`；`tar -zxvf test.tar.gz -C /目标目录`；`unzip [-d 目标目录] test.zip`。

## 七、面试高频问答速记

| 高频问题 | 答题要点 |
|---|---|
| Linux 与 Windows 目录结构区别 | Linux 无盘符，唯一根目录 `/`，树形结构；Windows 多盘符、用 `\` 分隔 |
| 内核与发行版的关系 | 内核负责硬件调度且开源；发行版 = 内核 + 系统级应用程序封装（CentOS/Ubuntu） |
| su 与 sudo 的区别 | su 切换用户身份（需目标用户密码，root 免密），sudo 仅临时提权执行单条命令（需 visudo 授权） |
| rwx 对文件与目录的区别 | 文件：r 读内容、w 改内容、x 执行；目录：r 可 ls、w 可增删改名、x 可 cd 进入 |
| chmod 755 与 644 含义 | 755 = `rwxr-xr-x`（属主全权，其他只读执行）；644 = `rw-r--r--`（仅属主可写） |
| chmod 与 chown 区别 | chmod 改权限（属主或 root 可执行）；chown 改所属用户/组（仅 root 可执行） |
| 软链接是什么 | `ln -s` 创建的指向，类似快捷方式，非物理复制；源文件删除后失效 |
| 管道符与重定向区别 | 管道符把左侧输出传给右侧命令作输入；`>` / `>>` 把左侧输出覆盖/追加写入文件 |
| PATH 的作用 | 记录命令搜索目录（冒号分隔），使命令无需写绝对路径即可执行 |
| 127.0.0.1 与 0.0.0.0 | 前者本机回环；后者可指本机、绑定所有网卡地址、白名单中表示任意 IP |
| 端口如何划分 | 公认 1~1023（SSH 22、HTTPS 443）、注册 1024~49151、动态 49152~65535 |
| ps -ef 与 top 区别 | ps 查看某一时刻进程快照；top 动态刷新 CPU/内存/负载与进程资源占用 |
| yum 与 apt 区别 | CentOS 用 yum（RPM），Ubuntu 用 apt；均需 root 且联网 |
| 为什么远程连接要固定 IP | DHCP 动态分配导致 IP 变化，会使 FinalShell 连接与 hosts 映射失效 |

## 
