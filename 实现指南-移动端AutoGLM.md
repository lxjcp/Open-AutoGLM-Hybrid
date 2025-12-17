# 📱 在 Android 手机上直接运行 Open-AutoGLM - 完整实现指南

> **目标**: 无需连接电脑，在手机上直接运行 Open-AutoGLM，实现真正的移动端 AI 自动化

---

## 📋 总体流程概览

```
┌─────────────────────────────────────────────────────────────┐
│                     实现分为两个阶段                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  阶段一: 电脑端操作 (准备 APK)            │  约 10-30 分钟   │
│  阶段二: 手机端操作 (安装和部署)          │  约 30-40 分钟   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🖥️ 阶段一：电脑端操作（准备 APK）

### 方法 A：使用 GitHub Actions 自动构建（推荐，最简单）

#### 1️⃣ 创建 GitHub 仓库

1. **访问 GitHub 并登录**
   - 网址: https://github.com
   - 如果没有账号，先注册一个

2. **创建新仓库**
   - 点击右上角 "+" → "New repository"
   - 仓库名: `Open-AutoGLM-Hybrid`
   - 可见性: Public 或 Private（都可以）
   - **不要**勾选 "Initialize this repository with a README"
   - 点击 "Create repository"

#### 2️⃣ 上传项目代码

**选项 1: 使用 Git 命令（推荐）**

在电脑上打开终端/命令提示符：

```bash
# 1. 进入项目目录
cd D:\cousor_project\glm_auto_go\Open-AutoGLM-Hybrid

# 2. 初始化 Git 仓库（如果还没有）
git init

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Initial commit: Open-AutoGLM 混合方案"

# 5. 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/Open-AutoGLM-Hybrid.git

# 6. 推送代码
git branch -M main
git push -u origin main
```

**选项 2: 使用 GitHub 网页上传（更简单）**

1. 在 GitHub 仓库页面，点击 "uploading an existing file"
2. 将项目文件夹中的所有文件拖拽到页面
3. 点击 "Commit changes"

#### 3️⃣ 等待自动构建

1. **查看构建进度**
   - 在 GitHub 仓库页面，点击 "Actions" 标签
   - 看到 "Build Android APK" 正在运行（橙色圆圈）
   - 等待 5-10 分钟，直到显示绿色勾号 ✅

2. **下载构建好的 APK**
   - 点击构建任务名称
   - 滚动到底部 "Artifacts" 部分
   - 点击 "AutoGLM-Helper-Debug" 下载（ZIP 文件）
   - 解压 ZIP，得到 `app-debug.apk`

---

### 方法 B：使用 Android Studio 本地构建

如果 GitHub Actions 构建失败，可以使用此方法：

1. **安装 Android Studio**
   - 下载: https://developer.android.com/studio
   - 安装并打开

2. **构建 APK**
   ```bash
   # 打开终端，进入项目目录
   cd D:\cousor_project\glm_auto_go\Open-AutoGLM-Hybrid\android-app
   
   # Windows 用户：
   gradlew.bat assembleDebug
   
   # Linux/Mac 用户：
   chmod +x gradlew
   ./gradlew assembleDebug
   ```

3. **获取 APK**
   - APK 位置: `android-app/app/build/outputs/apk/debug/app-debug.apk`

---

## 📱 阶段二：手机端操作（安装和部署）

### 第 1 步：安装必要的 APP

#### 1.1 安装 Termux

**方式 A: 从 F-Droid 安装（推荐）**

1. 在手机浏览器访问: https://f-droid.org/
2. 点击 "Download F-Droid"
3. 下载并安装 F-Droid.apk
4. 打开 F-Droid，搜索 "Termux"
5. 点击 "Install" 安装

**方式 B: 从 GitHub 下载**

1. 访问: https://github.com/termux/termux-app/releases
2. 下载最新版本的 APK（根据手机架构选择）
   - 大多数手机: `termux-app_*_arm64-v8a.apk`
3. 安装下载的 APK

#### 1.2 安装 AutoGLM Helper

1. **传输 APK 到手机**
   - 通过 USB 数据线连接电脑和手机
   - 将 `app-debug.apk` 复制到手机下载文件夹
   - 或通过微信/QQ 发送给自己

2. **安装 APK**
   - 在手机上找到 `app-debug.apk` 文件
   - 点击安装
   - 如果提示"未知来源"，点击设置→允许安装
   - 等待安装完成

---

### 第 2 步：开启无障碍权限

#### 2.1 打开 AutoGLM Helper

1. 在手机应用列表找到 "AutoGLM Helper"
2. 点击打开应用
3. 你会看到主界面显示服务状态

#### 2.2 开启无障碍服务

**方法 1: 通过 APP 快捷方式**
1. 在 AutoGLM Helper 主界面
2. 点击 "打开设置" 按钮
3. 自动跳转到无障碍设置页面

**方法 2: 手动打开**

不同品牌手机的路径：

| 手机品牌 | 设置路径 |
|---------|---------|
| **小米 (MIUI)** | 设置 → 更多设置 → 无障碍 → 已安装的服务 |
| **华为/荣耀** | 设置 → 辅助功能 → 无障碍 |
| **OPPO/一加** | 设置 → 其他设置 → 无障碍 |
| **vivo** | 设置 → 更多设置 → 辅助功能 |
| **三星** | 设置 → 辅助功能 → 已安装的服务 |
| **原生 Android** | 设置 → 无障碍 |

#### 2.3 启用服务

1. 找到 "AutoGLM Helper"
2. 点击进入
3. 打开开关
4. 在弹出的对话框中点击 "允许"

#### 2.4 验证权限

返回 AutoGLM Helper APP，应该看到：
- ✅ "AutoGLM 服务运行中"
- ✅ "服务器状态: 运行中 (端口 8080)"

---

### 第 3 步：在 Termux 中部署 Open-AutoGLM

#### 3.1 打开 Termux 并更新

1. 打开 Termux APP
2. 执行以下命令：

```bash
# 更新软件包列表
pkg update -y

# 升级已安装的软件包
pkg upgrade -y
```

#### 3.2 安装必要软件

```bash
# 安装 Python 和 Git
pkg install python git curl wget -y

# 升级 pip
pip install --upgrade pip
```

#### 3.3 安装 Python 依赖

```bash
# 安装必要的 Python 库
pip install pillow openai requests aiohttp
```

#### 3.4 下载并安装 Open-AutoGLM

```bash
# 进入主目录
cd ~

# 下载 Open-AutoGLM 项目
git clone https://github.com/zai-org/Open-AutoGLM.git

# 进入项目目录
cd Open-AutoGLM

# 安装 Open-AutoGLM
pip install -e .
```

#### 3.5 安装混合方案脚本

```bash
# 创建配置目录
mkdir -p ~/.autoglm

# 下载 phone_controller.py
cd ~/.autoglm
```

**复制 phone_controller.py 文件内容**

在 Termux 中执行：
```bash
nano ~/.autoglm/phone_controller.py
```

然后将项目中的 `termux-scripts/phone_controller.py` 的内容粘贴进去：
- 按住屏幕调出菜单
- 选择 "Paste"
- 粘贴完成后，按 `Ctrl + X`，然后按 `Y`，最后按 `Enter` 保存

---

### 第 4 步：配置 GRS AI

#### 4.1 获取 GRS AI API Key

1. 访问: https://grsai.com
2. 注册账号并获取 API Key

#### 4.2 创建配置文件

在 Termux 中执行：

```bash
# 创建配置文件
nano ~/.autoglm/config.sh
```

粘贴以下内容（替换 `your_actual_api_key` 为你的实际 API Key）：

```bash
#!/data/data/com.termux/files/usr/bin/bash

# GRS AI 配置
export PHONE_AGENT_BASE_URL="https://api.grsai.com/v1"
export PHONE_AGENT_API_KEY="sk-your_actual_api_key"
export PHONE_AGENT_MODEL="gpt-4-vision-preview"

# AutoGLM Helper 配置
export AUTOGLM_HELPER_URL="http://localhost:8080"
```

保存文件（Ctrl + X, Y, Enter）

#### 4.3 加载配置

```bash
# 添加到 .bashrc
echo 'source ~/.autoglm/config.sh' >> ~/.bashrc

# 立即加载
source ~/.autoglm/config.sh

# 验证配置
echo $PHONE_AGENT_API_KEY
```

---

### 第 5 步：创建启动脚本

#### 5.1 创建启动脚本

```bash
# 创建 bin 目录
mkdir -p ~/bin

# 创建启动脚本
nano ~/bin/autoglm
```

粘贴以下内容：

```bash
#!/data/data/com.termux/files/usr/bin/bash

# 加载配置
source ~/.autoglm/config.sh

# 将 phone_controller.py 添加到 Python 路径
export PYTHONPATH=$PYTHONPATH:~/.autoglm

# 启动 AutoGLM
cd ~/Open-AutoGLM
python -m phone_agent.cli
```

保存并设置执行权限：

```bash
chmod +x ~/bin/autoglm

# 添加 ~/bin 到 PATH
echo 'export PATH=$PATH:~/bin' >> ~/.bashrc
source ~/.bashrc
```

---

### 第 6 步：测试连接

#### 6.1 测试 AutoGLM Helper

```bash
# 测试 HTTP 服务器
curl http://localhost:8080/status
```

应该看到类似输出：
```json
{
  "status": "ok",
  "service": "AutoGLM Helper",
  "version": "1.0.0",
  "accessibility_enabled": true
}
```

#### 6.2 测试 phone_controller

```bash
cd ~/.autoglm
python phone_controller.py
```

应该看到：
```
检测可用的控制模式...
✅ 使用无障碍服务模式 (http://localhost:8080)
当前模式: accessibility
测试截图...
截图成功: (1080, 2400)
```

---

### 第 7 步：首次启动 AutoGLM

#### 7.1 启动命令

```bash
autoglm
```

#### 7.2 测试任务

看到提示符后，输入测试任务：

```
请输入任务: 打开设置
```

手机应该会自动打开设置应用！

#### 7.3 更多测试示例

```
# 购物类
打开淘宝搜索蓝牙耳机
打开京东查看购物车

# 社交类
打开微信
打开抖音

# 工具类
打开支付宝
打开高德地图
```

---

## ✅ 成功标志

如果一切正常，你应该看到：

1. ✅ AutoGLM Helper 显示 "服务运行中"
2. ✅ Termux 中 `curl http://localhost:8080/status` 返回成功
3. ✅ `autoglm` 命令可以正常启动
4. ✅ 输入任务后，手机自动执行操作

---

## 🔧 故障排除

### 问题 1: AutoGLM Helper 无法连接

**症状**: `curl http://localhost:8080/status` 失败

**检查清单**:
- [ ] AutoGLM Helper 是否已安装？
- [ ] AutoGLM Helper 是否正在运行？
- [ ] 无障碍权限是否已开启？
- [ ] 手机是否允许后台运行？（检查电池优化设置）

**解决方法**:
1. 打开 AutoGLM Helper APP
2. 检查状态显示
3. 如果显示 "服务已停止"，重新开启无障碍权限
4. 在手机设置中关闭 AutoGLM Helper 的电池优化：
   - 设置 → 应用 → AutoGLM Helper → 电池 → 无限制

---

### 问题 2: pip install 失败

**症状**: 
```
ERROR: Could not install packages
```

**解决方法**:
```bash
# 更新 Termux 仓库
pkg update
pkg upgrade

# 重新安装 Python
pkg reinstall python

# 使用国内镜像源
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# 重新安装依赖
pip install pillow openai requests
```

---

### 问题 3: git clone 失败

**症状**: 
```
fatal: unable to access
```

**解决方法**:
```bash
# 使用国内镜像
git clone https://gitee.com/mirrors/Open-AutoGLM.git

# 或者手动下载 ZIP
cd ~
wget https://github.com/zai-org/Open-AutoGLM/archive/refs/heads/main.zip
unzip main.zip
mv Open-AutoGLM-main Open-AutoGLM
```

---

### 问题 4: 截图失败（Android 7-10）

**症状**: 
```
截图失败
```

**原因**: Android 7-10 不支持无障碍服务截图

**解决方法**:
1. 安装 LADB 作为备用方案
2. 从 Google Play 安装 LADB
3. 打开 LADB 并配对
4. phone_controller 会自动降级到 LADB 模式

---

### 问题 5: GRS AI API 调用失败

**症状**: 
```
Error: API key not found
```

**解决方法**:
```bash
# 检查 API Key 是否正确
echo $PHONE_AGENT_API_KEY

# 如果为空，重新配置
nano ~/.autoglm/config.sh
# 修改 API Key

# 重新加载
source ~/.autoglm/config.sh
```

---

## 📊 系统要求

### 手机要求

| 项目 | 最低要求 | 推荐配置 |
|-----|---------|---------|
| **Android 版本** | 7.0+ | 11+ |
| **RAM** | 2GB | 4GB+ |
| **存储空间** | 500MB | 1GB+ |
| **网络** | WiFi 或 4G | WiFi |

### 兼容性

| 功能 | Android 7-8 | Android 9-10 | Android 11+ |
|-----|------------|-------------|-------------|
| 无障碍服务 | ✅ | ✅ | ✅ |
| 点击/滑动 | ✅ | ✅ | ✅ |
| 截图（无障碍） | ❌ | ❌ | ✅ |
| 截图（LADB） | ✅ | ✅ | ✅ |
| 输入文字 | ✅ | ✅ | ✅ |

*注: Android 7-10 需要安装 LADB 作为备用截图方案*

---

## 🎯 使用技巧

### 1. 保持 Termux 在后台运行

在手机设置中：
- 关闭 Termux 的电池优化
- 允许后台运行
- 锁定在最近任务列表

### 2. 创建快捷方式

可以使用 Termux Widget 创建桌面快捷方式：
1. 安装 Termux:Widget
2. 创建启动脚本快捷方式

### 3. 定期更新

```bash
# 更新 Open-AutoGLM
cd ~/Open-AutoGLM
git pull
pip install -e .

# 更新 Termux 软件包
pkg update && pkg upgrade
```

---

## 📈 性能优化

### 1. 减少截图延迟

在 `phone_controller.py` 中调整：
- 降低图片质量（JPEG 质量 60-80）
- 压缩图片尺寸

### 2. 减少 API 调用成本

- 使用更简洁的任务描述
- 避免复杂的多步骤任务
- 考虑使用更便宜的 AI 模型

---

## 🌟 进阶功能

### 1. 语音输入

可以集成语音识别：
```bash
pkg install termux-api
```

### 2. 远程访问

通过 Termux 的 SSH 服务器远程控制：
```bash
pkg install openssh
sshd
```

### 3. 任务脚本

创建常用任务脚本：
```bash
# ~/.autoglm/tasks/shopping.txt
打开淘宝
搜索蓝牙耳机
查看第一个商品
```

---

## 📞 需要帮助？

如果遇到问题：

1. **查看日志**
   ```bash
   # 查看 Termux 日志
   logcat | grep AutoGLM
   ```

2. **重新部署**
   ```bash
   # 清理并重新开始
   rm -rf ~/Open-AutoGLM ~/.autoglm
   # 重新执行第 3 步开始的所有步骤
   ```

3. **社区支持**
   - GitHub Issues
   - Telegram 群组
   - Discord 社区

---

## 🎉 完成！

恭喜！你现在拥有了一个完全在手机上运行的 AI 自动化系统！

**接下来可以做什么？**

1. ✅ 尝试更多任务
2. ✅ 自定义任务脚本
3. ✅ 分享给朋友
4. ✅ 贡献代码改进

---

## 📅 维护提示

### 每周检查

- [ ] 更新 Termux 软件包
- [ ] 检查 AutoGLM Helper 是否正常运行
- [ ] 清理 Termux 缓存

### 每月检查

- [ ] 更新 Open-AutoGLM
- [ ] 检查 API Key 余额
- [ ] 备份配置文件

---

**祝你使用愉快！随时随地享受 AI 自动化带来的便利！** 🚀

---

*最后更新: 2024-12-17*
*版本: 1.0.0*

