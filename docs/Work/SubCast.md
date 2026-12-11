# Windows 利用 Junction 迁移 SubCast 数据

## 一、为什么要迁移？

部分 Windows 软件会将配置、缓存、数据库和模型文件存放在 AppData 目录中。

例如 SubCast：

```text
C:\Users\username\AppData\Roaming\ai.qiaomu.subcast
```

随着软件使用时间增加，缓存和应用数据可能占用越来越多的 C 盘空间。

可以利用 Windows 自带的目录联接（Junction）功能，将实际数据迁移到其他磁盘，而不改变软件原来的访问路径。

## 二、核心原理：Junction（目录联接）

Windows 提供 `mklink /J` 命令，可以创建目录联接。

其工作原理：

```text
C盘原始目录
    │
    │ Junction（目录联接）
    ▼
其他磁盘实际目录
```

主要特点：

- C 盘保留原来的目录路径。
- 其他磁盘负责实际存储数据。
- 软件继续访问 C 盘原路径。
- Windows 自动将访问请求转向目标磁盘。
- 不需要修改软件源码或注册表。

**C 盘保留访问入口，目标磁盘负责实际存储。**

## 三、SubCast 原始目录

原始数据目录：

```text
C:\Users\username\AppData\Roaming\ai.qiaomu.subcast
```

也可以通过环境变量访问：

```cmd
%APPDATA%\ai.qiaomu.subcast
```

## 四、第一次迁移：C 盘 → G 盘

### 001. 创建目标目录

```text
G:\SubCastData
```

### 002. 退出 SubCast

- 关闭软件主窗口。
- 检查任务管理器。
- 确保相关后台进程已经退出。

### 003. 移动原始数据

将原始目录中的全部内容移动到：

```text
G:\SubCastData
```

注意保留原有文件结构。

### 004. 备份原始目录

如果 C 盘原目录仍然存在，先确认 G 盘数据完整，再执行：

```cmd
ren "%APPDATA%\ai.qiaomu.subcast" "ai.qiaomu.subcast.bak"
```

### 005. 创建目录联接

打开 CMD，执行：

```cmd
mklink /J "%APPDATA%\ai.qiaomu.subcast" "G:\SubCastData"
```

### 006. 验证目录联接

执行：

```cmd
dir "%APPDATA%" /AL
```

如果出现：

```text
<JUNCTION> ai.qiaomu.subcast [G:\SubCastData]
```

说明创建成功。

也可以执行：

```cmd
fsutil reparsepoint query "%APPDATA%\ai.qiaomu.subcast"
```

进一步检查目录联接信息。

## 五、第二次迁移：G 盘 → 移动硬盘 L 盘

### 001. 创建目标目录

```text
L:\SubCastData
```

### 002. 复制数据

将：

```text
G:\SubCastData
```

完整复制到：

```text
L:\SubCastData
```

也可以使用以下命令：

```cmd
robocopy "G:\SubCastData" "L:\SubCastData" /E /COPY:DAT /DCOPY:DAT /R:2 /W:2
```

注意：

- 保留全部文件。
- 保留原有目录结构。
- 不要遗漏隐藏文件。
- 不要将原目录额外嵌套一层。
- 确认复制完成后再切换目录联接。

### 003. 退出 SubCast

彻底关闭软件及相关后台进程。

### 004. 删除旧目录联接

打开 CMD，执行：

```cmd
rmdir "%APPDATA%\ai.qiaomu.subcast"
```

注意：这里删除的是 C 盘的目录联接入口，不是 G 盘的数据。

### 005. 创建新的目录联接

```cmd
mklink /J "%APPDATA%\ai.qiaomu.subcast" "L:\SubCastData"
```

成功后，SubCast 就会通过原来的 C 盘路径访问移动硬盘 L 盘。

### 006. 验证

```cmd
dir "%APPDATA%" /AL
```

预期结果：

```text
<JUNCTION> ai.qiaomu.subcast [L:\SubCastData]
```

## 六、最终目录结构

```text
C盘
└── Users
    └── username
        └── AppData
            └── Roaming
                └── ai.qiaomu.subcast
                     │
                     └──── Junction
                              │
                              ▼
移动硬盘 L盘
└── SubCastData
    ├── 配置文件
    ├── 数据库
    ├── 缓存
    └── 其他应用数据

G盘
└── SubCastData
    └── 原始备份数据
```

## 七、目录联接的实际行为

| 操作 | 实际结果 |
|---|---|
| 从 C 盘打开目录 | 访问目标磁盘数据 |
| 从 C 盘读取文件 | 读取目标磁盘文件 |
| 从 C 盘修改文件 | 修改目标磁盘文件 |
| 从 C 盘新建文件 | 写入目标磁盘 |
| 从 C 盘删除内部文件 | 删除目标磁盘对应文件 |
| 删除 C 盘目录联接 | 移除访问入口，不等于删除目标数据 |

注意：通过 C 盘访问联接目录时，实际上操作的是目标磁盘上的数据。

## 八、迁移时容易遇到的问题

### 001. 提示文件已经存在

错误提示：

```text
当文件已存在时，无法创建该文件。
```

原因：

C 盘原来的目录仍然存在。

解决方法：

先确认目标磁盘数据已经完整迁移，再将原目录重命名为 `.bak` 备份目录，然后重新创建联接。

### 002. 原来的订阅信息消失

可能原因：

- 原始数据库没有完整迁移。
- 软件启动后读取了新的空数据库。
- 原来的订阅信息仍然保存在旧目录中。

解决方法：

检查：

```text
%APPDATA%\ai.qiaomu.subcast.bak
```

以及：

```text
G:\SubCastData
```

或者：

```text
L:\SubCastData
```

对比两边的文件结构，确认数据库和配置文件是否完整。

不要急于重新导入订阅，也不要覆盖原有数据库。

### 003. 不要随意删除目录联接

需要区分：

- 删除联接内部的文件：实际删除目标磁盘数据。
- 删除目录联接本身：移除原始路径的访问入口。

解除联接建议使用：

```cmd
rmdir "%APPDATA%\ai.qiaomu.subcast"
```

注意：

- 不要使用 `/S` 参数。
- 不要直接清空联接目录。
- 操作前确认当前路径确实是目录联接。

解除联接后，目标磁盘原始数据仍然保留。

## 九、移动硬盘使用注意事项

由于最终存储位置是移动硬盘，需要特别注意：

1. 使用 SubCast 前，先连接移动硬盘。
2. 保持移动硬盘盘符为 L。
3. 不要在软件运行时拔掉移动硬盘。
4. 移动硬盘断开后，SubCast 将无法正常访问应用数据。
5. G 盘原始数据建议暂时保留，作为恢复备份。
6. 定期备份订阅数据库和应用配置。

另外，并非所有 AI 模型、视频下载文件和缓存都一定存放在 AppData 中，需要分别检查。

## 十、常用命令速查

### 001. 创建目录联接

```cmd
mklink /J "原始目录" "目标目录"
```

### 002. 查看目录联接

```cmd
dir "%APPDATA%" /AL
```

### 003. 查看目录联接详细信息

```cmd
fsutil reparsepoint query "%APPDATA%\ai.qiaomu.subcast"
```

### 004. 删除目录联接

```cmd
rmdir "%APPDATA%\ai.qiaomu.subcast"
```

### 005. 复制整个目录

```cmd
robocopy "源目录" "目标目录" /E /COPY:DAT /DCOPY:DAT /R:2 /W:2
```

该命令可以复制子目录、隐藏文件及文件属性，不会自动删除目标目录中多余的文件。

## 十一、总结

本次 SubCast 数据迁移经历了两个阶段：

```text
第一次：

C盘 AppData
     │
     ▼
G盘 SubCastData


第二次：

G盘 SubCastData
     │
     ▼
移动硬盘 L盘 SubCastData
```

最终实现：

- C 盘：保留软件原始访问路径。
- G 盘：保留原始数据备份。
- L 盘：承担 SubCast 当前实际数据存储。

**核心技术：Windows Junction（目录联接）。**

核心命令：

```cmd
mklink /J "原始目录" "目标目录"
```

一句话总结：

**软件不搬家，数据可以搬家；路径不改变，存储位置可以改变。**