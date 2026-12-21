# Git Bash 扩展工具链验收测试

本文档用于验证将本仓库的 `usr/` 目录覆盖到纯净 Git for Windows 安装后，所有扩展工具及其依赖库均可正常使用。

## 适用基线

- Git for Windows：`2.56.1.2`（`Git-2.56.1.2-64-bit.exe`）
- 安装包 SHA-256：`4666c08263a3d9e2b2631cc27a4b4b4fac67ce9815470b8fe10219dc09bd8b1f`
- PortableGit 安装包：`PortableGit-2.56.1.2-64-bit.7z.exe`
- PortableGit SHA-256：`61c3b2828a05e801c8b0f70abfd6df3d8af8c25dfd117d96aadb28f6f326f391`

> 当前仓库组件依赖 Git 2.56.1.2 自带的 MSYS2 运行库（如 `msys-crypto-4.dll`、`msys-nettle-9.dll`、`msys-zstd-1.dll`），不能直接用于旧版本 Git（例如 2.54.0）。

## 组件版本来源

组件均提取自 MSYS2 当前稳定仓库：

| 组件 | MSYS2 包版本 | 仓库文件 |
| --- | --- | --- |
| OpenSSH Server | `openssh 10.6p2-4` | `usr/bin/sshd.exe`、`usr/lib/ssh/sshd-auth.exe`、`usr/lib/ssh/sshd-session.exe` |
| rsync | `rsync 3.5.2-2` | `usr/bin/rsync.exe`、`usr/bin/rsync-ssl`、`usr/lib/rsync/rrsync` |
| wget | `wget 1.25.0-8` | `usr/bin/wget.exe` |
| netcat | `openbsd-netcat 1.234_2-2` | `usr/bin/nc.exe`、`usr/bin/netcat.exe` |
| procps-ng | `procps-ng 4.0.8-1` | `usr/bin/free.exe`、`pgrep.exe`、`pidof.exe`、`pkill.exe`、`pmap.exe`、`procps.exe`、`top.exe`、`uptime.exe`、`vmstat.exe`、`w.exe`、`watch.exe` |
| psmisc | `psmisc 23.7-1` | `usr/bin/fuser.exe`、`killall.exe`、`prtstat.exe`、`pslog.exe`、`pstree.exe` |
| zstd | `zstd 1.6.0-1` | `usr/bin/zstd.exe`、`usr/bin/unzstd.exe` |
| zip | `zip 3.0-5` | `usr/bin/zip.exe`、`zipcloak.exe`、`zipnote.exe`、`zipsplit.exe` |
| unzip | `unzip 6.0-7` | `usr/bin/unzip.exe`、`zipinfo.exe`、`funzip.exe` |
| xz | `xz 5.8.5-1` | `usr/bin/xz.exe`、`unxz.exe`、`xzcat.exe`、`lzma.exe`、`unlzma.exe`、`lzcat.exe` |
| bc | `bc 1.08.2-1` | `usr/bin/bc.exe`、`dc.exe` |
| jq | `jq 1.8.2-1` + `oniguruma 6.9.10-3` | `usr/bin/jq.exe`、`msys-onig-5.dll` |
| envsubst | `gettext 0.22.5-1` | `usr/bin/envsubst.exe` |
| flock | `util-linux 2.42.4-1` | `usr/bin/flock.exe` |
| tree | `tree 2.3.2-1` | `usr/bin/tree.exe` |
| micro | 上游 `v2.0.15` | `usr/bin/micro.exe` |
| 依赖库 | `libbsd 0.12.2-1`、`libxxhash 0.8.4-1` 等 | `usr/bin/msys-bsd-0.dll`、`msys-kafs-0.dll`、`msys-onig-5.dll`、`msys-popt-0.dll`、`msys-proc2-1.dll`、`msys-xxhash-0.dll` |

## 测试环境准备

### 方式一：使用纯净 PortableGit（推荐用于验收）

1. 下载并校验 `PortableGit-2.56.1.2-64-bit.7z.exe`。
2. 解压到全新目录，例如 `C:\Temp\PortableGit`。
3. 确认基础版本：

```bash
C:\Temp\PortableGit\cmd\git.exe --version
# git version 2.56.1.windows.2
```

### 方式二：使用纯净安装包

1. 安装 `Git-2.56.1.2-64-bit.exe` 到默认目录 `C:\Program Files\Git`。
2. 确认该目录下没有残留的旧版扩展组件。

## 部署仓库组件

将仓库 `usr/` 目录下的内容合并到 Git 安装根目录的 `usr/` 中，注意不要形成 `Git\usr\usr`。

在管理员权限的 CMD 中：

```bat
xcopy /E /Y /I usr "C:\Program Files\Git\usr"
```

或使用 PortableGit：

```bat
xcopy /E /Y /I usr "C:\Temp\PortableGit\usr"
```

在管理员权限的 Git Bash 中：

```bash
cp -a usr/. "/c/Program Files/Git/usr/"
```

如果从旧版仓库升级，删除已废弃的 `usr/bin/msys-md-0.dll`：

```bat
del "C:\Program Files\Git\usr\bin\msys-md-0.dll"
```

## 验收检查

以下命令在 Git Bash 中执行；如果是 PortableGit，请使用它自带的 `usr/bin/bash.exe`，并在脚本/命令中优先使用该 PortableGit 的 `/usr/bin`。

### 1. Git 版本检查

```bash
git --version
```

预期输出：

```text
git version 2.56.1.windows.2
```

### 2. DLL 依赖完整性检查

检查所有可执行文件和 DLL 是否存在缺失依赖：

```bash
missing=0
for f in /usr/bin/*.exe /usr/bin/*.dll /usr/lib/ssh/*.exe; do
    [ -f "$f" ] || continue
    if ldd "$f" 2>&1 | grep -q "not found"; then
        echo "MISSING: $f"
        ldd "$f" 2>&1 | grep "not found"
        missing=1
    fi
done
[ "$missing" -eq 0 ] && echo "all ldd OK"
```

预期结果：输出 `all ldd OK`，无任何 `not found`。

### 3. 仓库自带验证脚本

```bash
bash test/verify.sh
```

预期结果：所有检查项均为 `[OK]`。若尚未生成 SSH 主机密钥，`sshd` 项会提示跳过，请先执行第 4 步后再重新运行。

### 4. sshd 配置检查

生成主机密钥（仅测试环境或首次使用需要）：

```bash
ssh-keygen -A
sshd -t
```

预期结果：

- `ssh-keygen -A` 返回码为 `0`
- `sshd -t` 无输出且返回码为 `0`

### 5. 工具版本与启动检查

```bash
rsync --version
wget --version
nc -h
free -V
pgrep --version
pidof --version
pkill --version
pmap --version
procps --version
prtstat --version
pslog -V
pstree -V
top -V
uptime -V
vmstat -V
watch -v
fuser -V
killall -V
micro -version
zstd --version
unzstd --version
zip -v
unzip -v
xz --version
bc --version
dc --version
jq --version
envsubst --version
flock --version
tree --version
sshd -V
```

预期关键版本信息：

- rsync：`rsync  version 3.5.2  protocol version 33`
- OpenSSH：`OpenSSH_10.6p2`
- Wget：`GNU Wget 1.25.0`
- netcat：`OpenBSD netcat (Debian patchlevel 2)`
- zstd / unzstd：`v1.6.0`
- procps-ng：`4.0.8`
- psmisc：`23.7`
- zip：`Zip 3.0`
- unzip：`UnZip 6.00`
- xz：`xz (XZ Utils) 5.8.5`
- bc / dc：`bc 1.08.2` / `dc 1.5.2`
- jq：`jq-1.8.2`
- envsubst：`envsubst (GNU gettext-runtime) 0.22.5`
- flock：`flock from util-linux 2.42.4`
- tree：`tree v2.3.2`
- micro：`2.0.15`

所有命令均应能正常启动并返回有效版本信息，不能出现 DLL 缺失或运行库版本不匹配错误。

### 6. zstd 功能测试

```bash
printf 'git-for-windows-extend test\n' > /tmp/zsrc.txt
zstd -q -f /tmp/zsrc.txt -o /tmp/zsrc.txt.zst
unzstd -q -f /tmp/zsrc.txt.zst -o /tmp/zdst.txt
cmp /tmp/zsrc.txt /tmp/zdst.txt && echo "zstd roundtrip OK"
```

预期结果：输出 `zstd roundtrip OK`。

### 7. rsync 功能测试

```bash
rm -rf /tmp/rsrc /tmp/rdst
mkdir -p /tmp/rsrc
echo hello > /tmp/rsrc/a.txt
dd if=/dev/zero of=/tmp/rsrc/b.bin bs=1024 count=64 2>/dev/null
rsync -a /tmp/rsrc/ /tmp/rdst/
cmp /tmp/rsrc/a.txt /tmp/rdst/a.txt
cmp /tmp/rsrc/b.bin /tmp/rdst/b.bin
echo "rsync copy OK"
```

预期结果：输出 `rsync copy OK`，无报错。

### 8. 基础脚本工具功能测试

```bash
# bc / dc
[ "$(echo 'scale=2; 1/3' | bc)" = ".33" ] && echo "bc OK"
[ "$(echo '2 3 + p' | dc)" = "5" ] && echo "dc OK"

# jq / envsubst
[ "$(echo '{"a":1,"b":[2,3]}' | jq -c '.b')" = '[2,3]' ] && echo "jq OK"
[ "$(printf 'hello $NAME\n' | NAME=world envsubst)" = "hello world" ] && echo "envsubst OK"

# zip / unzip
rm -rf /tmp/archtest
mkdir -p /tmp/archtest
cd /tmp/archtest
echo test > a.txt
zip -q t.zip a.txt
unzip -q t.zip -d out
cmp a.txt out/a.txt && echo "zip/unzip OK"
zipinfo -1 t.zip | grep -qx 'a.txt' && echo "zipinfo OK"

# xz / tar -J
cp a.txt b.txt
xz -q b.txt && test ! -e b.txt
unxz -q b.txt.xz && cmp a.txt b.txt && echo "xz roundtrip OK"
tar -cJf t.tar.xz a.txt
mkdir tout
tar -xJf t.tar.xz -C tout && cmp a.txt tout/a.txt && echo "tar -J OK"
cd /tmp
rm -rf /tmp/archtest
```

预期结果：依次输出 `bc OK`、`dc OK`、`jq OK`、`envsubst OK`、`zip/unzip OK`、`zipinfo OK`、`xz roundtrip OK`、`tar -J OK`。

### 9. flock / tree 功能测试

```bash
# flock 互斥与自动释放
LOCK=/tmp/git-bash-extend-flock.lock
rm -f "$LOCK"
( flock -x 9; sleep 2 ) 9>"$LOCK" &
LOCK_PID=$!
sleep 0.3
if flock -n "$LOCK" true; then
    echo "flock FAIL: lock was not held"
else
    echo "flock lock OK"
fi
wait "$LOCK_PID"
flock -n "$LOCK" true && echo "flock release OK"

# tree 输出检查
rm -rf /tmp/treetest
mkdir -p /tmp/treetest/sub
echo a > /tmp/treetest/a.txt
echo b > /tmp/treetest/sub/b.txt
tree /tmp/treetest | grep -q 'a.txt' && tree /tmp/treetest | grep -q 'b.txt' && echo "tree OK"
rm -rf /tmp/treetest
```

预期结果：输出 `flock lock OK`、`flock release OK`、`tree OK`。

## 验收通过标准

| 检查项 | 通过条件 |
| --- | --- |
| Git 版本 | `git version 2.56.1.windows.2` |
| 覆盖部署 | `usr/` 内容合并成功，无路径嵌套 |
| DLL 依赖 | `ldd` 检查全部无 `not found` |
| 验证脚本 | `bash test/verify.sh` 所有项目 `[OK]` |
| SSH 服务端 | `ssh-keygen -A` 与 `sshd -t` 返回 0 |
| 工具启动 | 所有工具版本命令正常输出 |
| 功能测试 | zstd 往返一致、rsync 本地复制一致、zip/unzip 与 xz/tar -J 归档正常、bc/jq/envsubst 结果正确、flock 互斥释放正常、tree 输出正常 |

## 已验证记录

验证日期：2026-12-21

验证环境：

- Windows 10 专业版 22H2（build `19045.6466`，x64）
- 纯净 `PortableGit-2.56.1.2-64-bit`（版本与 `Git-2.56.1.2-64-bit.exe` 一致）
- 覆盖方式：将仓库 `usr/` 直接合并进 PortableGit 的 `usr/`

验证结果：

- `ldd` 检查所有可执行文件与 DLL：无缺失依赖
- `test/verify.sh`：全部 `[OK]`
- `ssh-keygen -A`：返回 0；`sshd -t`：返回 0
- 所有工具版本命令：正常执行，版本与上表一致
- zstd 压缩/解压往返测试：通过
- rsync 本地复制测试：通过
- bc / dc 计算测试：通过
- jq JSON 提取与 envsubst 模板替换测试：通过
- zip/unzip、zipinfo 归档与解压测试：通过
- xz 压缩/解压往返及 tar -J 测试：通过
- flock 互斥锁与自动释放测试：通过
- tree 目录树输出测试：通过
