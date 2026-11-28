---
theme: default
title: Debian Linux 基础操作
colorSchema: light
aspectRatio: 16/9
routerMode: hash
transition: fade
fonts:
  provider: none
  sans: "'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei UI', 'Microsoft YaHei', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif"
  mono: "'JetBrains Mono', 'Cascadia Code', Consolas, 'Liberation Mono', Menlo, monospace"
layout: cover
---

<p class="kicker">技术小例会 · Debian / Linux</p>

# Debian Linux 基础操作

命令行日常与排障入门

<div class="cover-rule"></div>

<p class="cover-meta">Debian 12 / 13 &nbsp;·&nbsp; 方向键翻页 &nbsp;·&nbsp; O 键概览 &nbsp;·&nbsp; F 键全屏</p>

---
layout: two-cols
---

<p class="kicker">01 / 背景</p>

# 为什么用 Debian

- **稳定，不乱滚版本**
  <br /><span class="muted">发版后只合入安全补丁和严重 bug 修复，不会某天升级完把线上依赖搞崩。</span>

- **装完足够干净**
  <br /><span class="muted">默认没有多余预装服务，服务器和 Docker 官方基础镜像大多基于它。</span>

- **学一次通吃一片**
  <br /><span class="muted">Ubuntu、树莓派、Kali、PVE 的目录结构和包管理几乎一致。</span>

::right::

<div style="padding-top: 1.8rem;">
<svg class="diagram-svg" viewBox="0 0 430 330" role="img" aria-label="Debian 发行版关系与对照图">
  <!-- Main Debian lineage hairline tree -->
  <line x1="94" y1="96" x2="132" y2="96" stroke="#71717A" stroke-width="1.4" />
  <line x1="132" y1="30" x2="132" y2="164" stroke="#71717A" stroke-width="1.4" />
  <line x1="132" y1="30" x2="162" y2="30" stroke="#71717A" stroke-width="1.4" />
  <line x1="132" y1="74" x2="162" y2="74" stroke="#71717A" stroke-width="1.4" />
  <line x1="132" y1="119" x2="162" y2="119" stroke="#71717A" stroke-width="1.4" />
  <line x1="132" y1="164" x2="162" y2="164" stroke="#71717A" stroke-width="1.4" />

  <!-- Ubuntu sub-branch -->
  <line x1="234" y1="30" x2="280" y2="30" stroke="#A1A1AA" stroke-width="1.2" />
  <line x1="280" y1="16" x2="280" y2="44" stroke="#A1A1AA" stroke-width="1.2" />
  <line x1="280" y1="16" x2="304" y2="16" stroke="#A1A1AA" stroke-width="1.2" />
  <line x1="280" y1="44" x2="304" y2="44" stroke="#A1A1AA" stroke-width="1.2" />

  <!-- Root: Debian -->
  <rect x="6" y="72" width="88" height="48" fill="#FFFFFF" stroke="#A81D33" stroke-width="1.6" />
  <text x="50" y="94" text-anchor="middle" fill="#A81D33" style="font-size: 15px; font-weight: 700;">Debian</text>
  <text x="50" y="111" text-anchor="middle" class="mono" fill="#52525B" style="font-size: 10.5px;">.deb / apt</text>

  <!-- Derivatives -->
  <text x="170" y="35" fill="#18181B" style="font-size: 14px; font-weight: 700;">Ubuntu</text>
  <text x="170" y="79" fill="#18181B" style="font-size: 13.5px; font-weight: 600;">Raspberry Pi OS</text>
  <text x="170" y="124" fill="#18181B" style="font-size: 13.5px; font-weight: 600;">Kali Linux</text>
  <text x="170" y="169" fill="#18181B" style="font-size: 13.5px; font-weight: 600;">Proxmox VE</text>

  <text x="312" y="21" fill="#52525B" style="font-size: 12.5px;">Linux Mint</text>
  <text x="312" y="49" fill="#52525B" style="font-size: 12.5px;">Pop!_OS</text>

  <!-- Divider -->
  <line x1="6" y1="205" x2="420" y2="205" stroke="#E4E4E7" stroke-width="1.2" />
  <text x="6" y="230" fill="#71717A" style="font-size: 11.5px; font-weight: 700;">其它常见分支对照</text>

  <text x="6" y="258" fill="#18181B" style="font-size: 13px; font-weight: 600;">RHEL / Fedora</text>
  <text x="148" y="258" class="mono" fill="#52525B" style="font-size: 12px;">.rpm · dnf / yum</text>

  <text x="6" y="286" fill="#18181B" style="font-size: 13px; font-weight: 600;">Arch Linux</text>
  <text x="148" y="286" class="mono" fill="#52525B" style="font-size: 12px;">滚动更新 · pacman</text>

  <text x="6" y="314" fill="#18181B" style="font-size: 13px; font-weight: 600;">Alpine Linux</text>
  <text x="148" y="314" class="mono" fill="#52525B" style="font-size: 12px;">极简容器 · musl / apk</text>
</svg>
</div>

---
layout: two-cols-header
---

<p class="kicker">02 / 文件系统</p>

# 一切皆文件 & 目录结构

<p class="lead">Linux 没有 C 盘 / D 盘，硬盘、配置文件和进程状态都挂在根目录 / 下。</p>

::left::

<div style="padding-top: 0.3rem;">
<svg class="diagram-svg" viewBox="0 0 360 292" role="img" aria-label="Linux 根目录结构线条树">
  <!-- Spine -->
  <line x1="26" y1="30" x2="26" y2="268" stroke="#A1A1AA" stroke-width="1.3" />
  <!-- Branches -->
  <line x1="26" y1="62" x2="60" y2="62" stroke="#A1A1AA" stroke-width="1.3" />
  <line x1="26" y1="103" x2="60" y2="103" stroke="#A1A1AA" stroke-width="1.3" />
  <line x1="26" y1="144" x2="60" y2="144" stroke="#A1A1AA" stroke-width="1.3" />
  <line x1="26" y1="185" x2="60" y2="185" stroke="#A1A1AA" stroke-width="1.3" />
  <line x1="26" y1="226" x2="60" y2="226" stroke="#A1A1AA" stroke-width="1.3" />
  <line x1="26" y1="268" x2="60" y2="268" stroke="#D4D4D8" stroke-width="1.2" stroke-dasharray="3 3" />

  <!-- Root -->
  <text x="18" y="23" class="mono" fill="#A81D33" style="font-size: 18px; font-weight: 700;">/</text>
  <text x="40" y="22" fill="#52525B" style="font-size: 12.5px;">根目录起点</text>

  <!-- Directories -->
  <text x="70" y="67" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">/etc</text>
  <text x="140" y="67" class="mono" fill="#71717A" style="font-size: 11.5px;">/etc/nginx/nginx.conf</text>

  <text x="70" y="108" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">/var</text>
  <text x="140" y="108" class="mono" fill="#71717A" style="font-size: 11.5px;">/var/log/dpkg.log</text>

  <text x="70" y="149" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">/home</text>
  <text x="140" y="149" class="mono" fill="#71717A" style="font-size: 11.5px;">/home/alice (~)</text>

  <text x="70" y="190" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">/usr</text>
  <text x="140" y="190" class="mono" fill="#71717A" style="font-size: 11.5px;">/usr/bin/python3</text>

  <text x="70" y="231" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">/tmp</text>
  <text x="140" y="231" class="mono" fill="#71717A" style="font-size: 11.5px;">/tmp/test.tar.gz</text>

  <text x="70" y="273" class="mono" fill="#71717A" style="font-size: 12.5px;">/dev  /proc</text>
  <text x="174" y="273" fill="#71717A" style="font-size: 11.5px;">硬件与内核伪文件</text>
</svg>
</div>

::right::

<ul class="dir-list">
  <li><span class="dir-key">/</span><span>整台机器的唯一顶层起点，所有绝对路径都从它开始。</span></li>
  <li><span class="dir-key">/etc</span><span>系统和服务的纯文本配置，改完行为基本都在这里找。</span></li>
  <li><span class="dir-key">/var</span><span>运行中会不断变大的数据，应用日志放 <code>/var/log</code>（系统日志改用 <code>journalctl</code>）。</span></li>
  <li><span class="dir-key">/home</span><span>普通用户个人目录，日常写代码放这里，简写为 <code>~</code>。</span></li>
  <li><span class="dir-key">/usr</span><span>系统装好的程序和命令，Debian 里 <code>/bin</code> 也指向它。</span></li>
  <li><span class="dir-key">/tmp</span><span>临时中转目录，所有人可写，重启可能被清空。</span></li>
</ul>

---
layout: default
---

<p class="kicker">03 / 文件操作</p>

# 日常导航与文件操作

```bash
pwd                                  # 看自己现在在哪个目录
ls -la                               # 列出详细权限、大小和隐藏文件
cd /var/log && cd -                  # 进目录，再用 cd - 一键切回刚才的位置
mkdir -p app/config/prod             # 顺带把中间不存在的父目录一起建出来
cp -r ./src ./src.bak                # 复制整个目录必须加 -r
mv old.conf nginx.conf               # 同目录叫重命名，跨目录就是移动
rm -i draft.txt                      # 删文件前问一句（命令行没有回收站）
```

| 命令 | 平时怎么用 | 注意点 |
| --- | --- | --- |
| `ls -la` | 进目录第一件事先看一眼 | `-a` 显示 `.env` 等隐藏文件，加 `-h` 文件大小更易读 |
| `cd -` / `cd ~` | 在两个目录间来回切 / 回家 | 按 `Tab` 补全路径，少手动拼写 |
| `mkdir -p` | 一次性建多级目录 | 目录已存在也不会报错，写脚本很省心 |
| `cp -r` / `mv` | 备份目录、移动或重命名 | 改配置前随手 `cp a.conf a.conf.bak` |
| `rm` / `rm -r` | 删除文件或目录 | 删除不可撤销，删目录前确认路径别带错空格 |

---
layout: two-cols-header
---

<p class="kicker">04 / 阅读与检索</p>

# 查看文件与检索

::left::

### 读文件别只会 `cat`

- **短配置**：`cat` 一次全打出来
- **大日志**：`less` 分页看（`/` 搜词、`n` 下一个、`q` 退出）
- **看头尾 / 盯实时日志**：`head` 和 `tail -f`

```bash
cat /etc/os-release
less /var/log/dpkg.log
head -n 20 /etc/nginx/nginx.conf
tail -f /var/log/nginx/access.log
```

::right::

### 一句话分清 `grep` 和 `find`

<div class="note-line">
  <code>grep</code> 翻<strong>文件内容</strong>找关键词；<code>find</code> 按<strong>文件名、大小、时间</strong>找文件在哪。
</div>

```bash
# 按内容查：递归查报错，带上行号
grep -rn "ERROR" /var/log/nginx/

# 按属性找：查配置文件，或近 7 天大于 100M 的日志
find /etc -name "*.conf" -type f
find /var/log -size +100M -mtime -7
```

---
layout: default
---

<p class="kicker">05 / 组合命令</p>

# 管道与重定向

<svg class="diagram-svg" viewBox="0 0 860 124" style="margin: 0.1rem 0 0.55rem;" role="img" aria-label="管道与重定向数据流图">
  <defs>
    <marker id="arr-dark" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0 1.5 L8.5 5 L0 8.5 Z" fill="#18181B" />
    </marker>
    <marker id="arr-red" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0 1.5 L8.5 5 L0 8.5 Z" fill="#A81D33" />
    </marker>
  </defs>

  <!-- stdin -->
  <text x="12" y="41" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">stdin (0)</text>
  <text x="12" y="60" fill="#71717A" style="font-size: 11.5px;">文件 / 键盘输入</text>

  <line x1="112" y1="43" x2="176" y2="43" stroke="#18181B" stroke-width="1.5" marker-end="url(#arr-dark)" />

  <!-- cmd1 -->
  <line x1="188" y1="58" x2="316" y2="58" stroke="#18181B" stroke-width="1.6" />
  <text x="252" y="45" text-anchor="middle" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">cmd1 (cut)</text>

  <!-- Pipe -->
  <line x1="328" y1="43" x2="428" y2="43" stroke="#A81D33" stroke-width="1.7" marker-end="url(#arr-red)" />
  <text x="378" y="33" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 15px; font-weight: 700;">|</text>
  <text x="378" y="61" text-anchor="middle" fill="#71717A" style="font-size: 11px;">stdout 传给下条</text>

  <!-- cmd2 -->
  <line x1="440" y1="58" x2="594" y2="58" stroke="#18181B" stroke-width="1.6" />
  <text x="517" y="45" text-anchor="middle" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">cmd2 (sort/uniq)</text>

  <!-- Redirect -->
  <line x1="606" y1="43" x2="724" y2="43" stroke="#A81D33" stroke-width="1.7" marker-end="url(#arr-red)" />
  <text x="664" y="33" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 14px; font-weight: 700;">&gt; / &gt;&gt;</text>
  <text x="648" y="61" text-anchor="middle" fill="#71717A" style="font-size: 11px;">写入文件</text>

  <!-- target file -->
  <text x="738" y="41" class="mono" fill="#18181B" style="font-size: 14px; font-weight: 700;">file.log</text>
  <text x="738" y="60" fill="#71717A" style="font-size: 11.5px;">覆盖 (&gt;) / 追加 (&gt;&gt;)</text>

  <!-- stderr 2>&1 dashed merge -->
  <path d="M517 64 V102 H698 V52" fill="none" stroke="#A81D33" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#arr-red)" />
  <text x="502" y="106" text-anchor="end" fill="#52525B" style="font-size: 11.5px;">stderr (2) 错误输出合并进 stdout (1)</text>
  <text x="608" y="94" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 12.5px; font-weight: 700;">2&gt;&amp;1</text>
</svg>

- `|` 把前一条输出交给下一条处理；`>` 清空重写文件，`>>` 末尾追加；`2>&1` 把报错一并写进日志。

```bash
# 1. 统计 Nginx 访问日志里请求最多的前 5 个 IP
cut -d' ' -f1 /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -n 5

# 2. Debian 12+ 查 SSH 失败登录：journalctl 直接接管道
journalctl -u ssh --no-pager | grep "Failed" | tail -n 10

# 3. 跑脚本时把正常输出和报错一起追加到日志（屏蔽报错用 2>/dev/null）
bash backup.sh >> /var/log/backup.log 2>&1
```

---
layout: default
---

<p class="kicker">06 / 权限</p>

# 用户与权限模型

<svg class="diagram-svg" viewBox="0 0 860 124" style="margin: 0.1rem 0 0.65rem;" role="img" aria-label="-rwxr-xr-- 权限位拆解">
  <!-- Characters -->
  <text x="38" y="40" text-anchor="middle" class="mono" fill="#71717A" style="font-size: 28px; font-weight: 700;">-</text>

  <text x="116" y="40" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 28px; font-weight: 700;">r</text>
  <text x="162" y="40" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 28px; font-weight: 700;">w</text>
  <text x="208" y="40" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 28px; font-weight: 700;">x</text>

  <text x="288" y="40" text-anchor="middle" class="mono" fill="#18181B" style="font-size: 28px; font-weight: 700;">r</text>
  <text x="334" y="40" text-anchor="middle" class="mono" fill="#A1A1AA" style="font-size: 28px; font-weight: 700;">-</text>
  <text x="380" y="40" text-anchor="middle" class="mono" fill="#18181B" style="font-size: 28px; font-weight: 700;">x</text>

  <text x="460" y="40" text-anchor="middle" class="mono" fill="#52525B" style="font-size: 28px; font-weight: 700;">r</text>
  <text x="506" y="40" text-anchor="middle" class="mono" fill="#A1A1AA" style="font-size: 28px; font-weight: 700;">-</text>
  <text x="552" y="40" text-anchor="middle" class="mono" fill="#A1A1AA" style="font-size: 28px; font-weight: 700;">-</text>

  <!-- Brackets -->
  <line x1="38" y1="52" x2="38" y2="68" stroke="#A1A1AA" stroke-width="1.3" />
  <text x="38" y="86" text-anchor="middle" fill="#52525B" style="font-size: 12px; font-weight: 600;">类型</text>
  <text x="38" y="105" text-anchor="middle" fill="#71717A" style="font-size: 11px;">-文件 / d目录</text>

  <path d="M100 52 V60 H224 V52 M162 60 V68" fill="none" stroke="#A81D33" stroke-width="1.4" />
  <text x="162" y="86" text-anchor="middle" fill="#A81D33" style="font-size: 12.5px; font-weight: 700;">所有者 u</text>
  <text x="162" y="106" text-anchor="middle" class="mono" fill="#A81D33" style="font-size: 12px; font-weight: 700;">4+2+1 = 7</text>

  <path d="M272 52 V60 H396 V52 M334 60 V68" fill="none" stroke="#18181B" stroke-width="1.4" />
  <text x="334" y="86" text-anchor="middle" fill="#18181B" style="font-size: 12.5px; font-weight: 700;">所属组 g</text>
  <text x="334" y="106" text-anchor="middle" class="mono" fill="#18181B" style="font-size: 12px; font-weight: 600;">4+0+1 = 5</text>

  <path d="M444 52 V60 H568 V52 M506 60 V68" fill="none" stroke="#71717A" stroke-width="1.4" />
  <text x="506" y="86" text-anchor="middle" fill="#52525B" style="font-size: 12.5px; font-weight: 700;">其他人 o</text>
  <text x="506" y="106" text-anchor="middle" class="mono" fill="#52525B" style="font-size: 12px; font-weight: 600;">4+0+0 = 4</text>

  <!-- Right numeric legend -->
  <line x1="606" y1="14" x2="606" y2="110" stroke="#E4E4E7" stroke-width="1.2" />
  <text x="628" y="32" class="mono" fill="#18181B" style="font-size: 12.5px; font-weight: 700;">r = 4</text>
  <text x="688" y="32" fill="#52525B" style="font-size: 12.5px;">读文件 / 列目录</text>
  <text x="628" y="58" class="mono" fill="#18181B" style="font-size: 12.5px; font-weight: 700;">w = 2</text>
  <text x="688" y="58" fill="#52525B" style="font-size: 12.5px;">写内容 / 增删文件</text>
  <text x="628" y="84" class="mono" fill="#18181B" style="font-size: 12.5px; font-weight: 700;">x = 1</text>
  <text x="688" y="84" fill="#52525B" style="font-size: 12.5px;">执行脚本 / 进入目录</text>
  <text x="628" y="108" class="mono" fill="#A81D33" style="font-size: 12px; font-weight: 700;">合计：chmod 754</text>
</svg>

```bash
chmod +x deploy.sh                         # 给脚本加执行权限（符号法）
chmod 755 deploy.sh && chmod 644 app.conf  # 脚本 755、普通配置 644、私钥 600
sudo chown -R www-data:www-data /var/www   # 改目录归属（所有者:所属组）
sudo !!                                    # 刚才忘加 sudo，直接提权重跑上一条
```

<p class="muted">平时用普通用户登录，需要改系统文件时再加 <code>sudo</code>；遇到权限报错先查归属，不要动不动 <code>chmod 777</code>。</p>

---
layout: default
---

<p class="kicker">07 / 软件包</p>

# Debian 包管理 `apt`

<div class="note-line">
  <code>apt update</code> 只从软件源同步最新包清单，<strong>不升级软件</strong>；<code>apt upgrade</code> 才真的下载安装新版本。
</div>

| 命令 | 作用 | 说明 |
| --- | --- | --- |
| `sudo apt install pkg` | 安装软件包并自动装依赖 | 可一次装多个，加 `-y` 跳过确认 |
| `sudo apt remove pkg` | 卸载软件程序 | 保留 `/etc` 下的配置文件，方便以后重装 |
| `sudo apt purge pkg` | 彻底卸载 | 连同 `/etc` 配置文件一起清掉 |
| `sudo apt autoremove` | 清理孤儿依赖 | 卸载软件后顺手跑一下，清掉没人用的依赖包 |
| `apt search / show pkg` | 查包名 / 看版本和说明 | 只读查询，不需要加 `sudo` |

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl htop tmux
```

---
layout: two-cols-header
---

<p class="kicker">08 / 运行态</p>

# 服务与进程

::left::

### Systemd 服务与日志

```bash
systemctl status nginx          # 看状态与最近日志
sudo systemctl start nginx      # 立即启动（stop 停止）
sudo systemctl restart nginx    # 重启（reload 重载）
sudo systemctl enable --now nginx # 开机自启并启动
journalctl -u nginx -f          # 实时盯服务日志
```

- `start` 管**现在**跑不跑，`enable` 管**重启后**起不起。
- 服务起不来，优先看 `journalctl -u <服务名> -n 50`。

::right::

### 查进程与停进程

```bash
ps aux | grep python  # 查进程 PID 和启动命令
htop                  # 实时看 CPU 和内存占用
kill 12345            # 发 SIGTERM，正常退出
kill -9 12345         # 发 SIGKILL，强制杀死
```

- 停进程先敲 `kill <PID>` 让它保存现场、关闭连接。
- 只有进程彻底卡死不响应时，再补 `kill -9`。

---
layout: default
---

<p class="kicker">09 / 网络与远程</p>

# 网络与远程连接

```bash
ssh alice@192.168.1.10 -p 22                     # 远程登录（配 ~/.ssh/config 后可直接 ssh prod）
ssh-keygen -t ed25519 && ssh-copy-id alice@host  # 生成密钥并配免密登录

scp app.tar.gz alice@host:/tmp/                  # 临时传单个小文件
rsync -avz --progress ./dist/ alice@host:/var/www/  # 增量同步目录，支持断点续传

ip a                                             # 查本机网卡和 IP（替代老旧的 ifconfig）
sudo ss -tulpn                                   # 查监听端口与对应进程（替代 netstat）
curl -I https://www.debian.org                   # 只看 HTTP 状态码和响应头
```

- 传大目录或反复部署优先用 `rsync`，只传有变化的文件。
- 端口连不上按顺序查：先在服务器本机 `curl 127.0.0.1:端口`，再看 `ss -tulpn` 监听地址，最后查防火墙。

---
layout: default
---

<p class="kicker">10 / 避坑</p>

# 几个容易把系统搞挂的坑

<ul class="pitfall-list">
  <li>
    <span class="pitfall-num">01</span>
    <div>
      <div class="pitfall-title"><code>rm -rf &#36;DIR/*</code> 变量为空时绕过保护删根目录</div>
      <div class="pitfall-body">GNU <code>rm</code> 默认会拦住 <code>rm -rf /</code>，但 <code>&#36;DIR</code> 为空时 <code>&#36;DIR/*</code> 展开成 <code>/*</code> 直接绕过；通配符删除前先 <code>ls</code> 预览，脚本里务必判空或加 <code>set -u</code>。</div>
    </div>
  </li>
  <li>
    <span class="pitfall-num">02</span>
    <div>
      <div class="pitfall-title">直接改 <code>/etc</code> 里的系统配置不备份</div>
      <div class="pitfall-body">改 SSH、Nginx、网络配置前顺手 <code>sudo cp file.conf file.conf.bak</code>，改坏了立刻换回原文件，不用盲猜哪里改错了。</div>
    </div>
  </li>
  <li>
    <span class="pitfall-num">03</span>
    <div>
      <div class="pitfall-title">SSH 跑升级或导数据不套 <code>tmux</code></div>
      <div class="pitfall-body">网络一闪断，当前终端里的长任务会被直接掐断。先 <code>tmux new -s work</code>，按 <code>Ctrl+B</code> 再按 <code>D</code> 挂后台，重连后 <code>tmux attach -t work</code> 接回来。</div>
    </div>
  </li>
  <li>
    <span class="pitfall-num">04</span>
    <div>
      <div class="pitfall-title">忘参数就去搜十年前的老帖子</div>
      <div class="pitfall-body">本机自带的 <code>&lt;cmd&gt; --help</code> 和 <code>man &lt;cmd&gt;</code> 最贴合当前 Debian 版本；进 <code>man</code> 后按 <code>/关键词</code> 搜、<code>q</code> 退出。</div>
    </div>
  </li>
</ul>

---
layout: default
---

<p class="kicker">11 / 速查</p>

# 高频命令一页速查

<div class="table-compact">

| 场景 | 高频命令 | 用途 |
| --- | --- | --- |
| 目录与文件 | `pwd` · `ls -la` · `cd -` · `mkdir -p` · `cp -r` · `mv` · `rm -i` | 定位、切目录、建目录、复制移动与安全删除 |
| 文本与日志 | `cat` · `less` · `head -n` · `tail -f` · `grep -rn` · `find` | 分页读日志、实时追日志、搜内容与找文件 |
| 管道重定向 | `cmd1 \| cmd2` · `>` · `>>` · `2>&1` · `2>/dev/null` | 串联过滤、覆盖/追加写文件、合并或屏蔽报错 |
| 权限与提权 | `chmod +x` · `chmod 755 / 644 / 600` · `chown -R` · `sudo !!` | 改权限位、改归属用户组、提权重跑上条命令 |
| Debian 装包 | `apt update` · `apt upgrade` · `apt install` · `purge` · `autoremove` | 同步源索引、升级、安装、彻底卸载与清孤儿依赖 |
| 服务与进程 | `systemctl status / restart / enable` · `journalctl -u -f` · `htop` · `kill` | 启停服务、设自启、查服务日志、监控和停进程 |
| 网络与会话 | `ssh` · `rsync -avz` · `ip a` · `ss -tulpn` · `curl -I` · `tmux` | 远程登录、增量同步、查网卡端口、测接口与防断连 |

</div>

---
layout: center
---

<p class="kicker">12 / 现场演练</p>

# Live Demo & Q&A

<p class="lead" style="margin-top: 0.2rem !important;">切回终端，现场串一遍登录、查日志、装服务和 tmux 断线重连</p>

<div class="cover-rule" style="margin: 1.35rem auto 1.1rem;"></div>

<p class="cover-meta">有问题随时打断 &nbsp;·&nbsp; 按 O 键打开总览，可随时切回第 12 页速查表</p>
