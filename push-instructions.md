# 马里奥游戏项目推送指南

## 方法一：使用 Git 命令行（推荐）

### 1. 安装 Git
- 访问 https://git-scm.com/download/win
- 下载并安装 Git（使用默认设置）
- 重启 PowerShell 或 CMD

### 2. 配置 Git（首次使用）
```bash
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

### 3. 推送项目
```bash
# 进入项目目录
cd e:/DAIIMA

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 创建提交
git commit -m "Add Mario platformer game with complete features"

# 添加远程仓库
git remote add origin https://github.com/Nehc0721/bibilabu.git

# 推送到 GitHub
git push -u origin main
```

## 方法二：使用 GitHub Desktop

### 1. 下载安装
- 访问 https://desktop.github.com/
- 下载并安装 GitHub Desktop
- 登录你的 GitHub 账号

### 2. 添加本地仓库
1. 打开 GitHub Desktop
2. 点击 "File" → "Add Local Repository"
3. 选择 `e:/DAIIMA` 文件夹
4. 点击 "Add Repository"

### 3. 推送到 GitHub
1. 在 GitHub Desktop 中查看更改
2. 输入提交信息："Add Mario platformer game"
3. 点击 "Commit to main"
4. 点击 "Publish repository"
5. 输入仓库名称：`bibilabu`
6. 选择 "Publish to GitHub"

## 方法三：直接网页上传

### 1. 访问 GitHub
- 打开 https://github.com/Nehc0721/bibilabu

### 2. 上传文件
1. 点击 "Add file" → "Upload files"
2. 拖拽或选择以下文件：
   - `mario-game.html`
   - `git-setup-commands.txt`
3. 填写提交信息
4. 点击 "Commit changes"

## 项目文件说明

### 主要文件
- `mario-game.html` - 完整的马里奥游戏
- `git-setup-commands.txt` - Git 设置命令
- `push-instructions.md` - 本推送指南

### 游戏特性
- 🎮 完整的平台跳跃游戏
- 🪙 金币收集系统
- 👾 敌人和战斗系统
- 🚩 关卡进度系统
- 🎨 精美的视觉效果

## 推送后的访问地址
推送完成后，游戏可通过以下地址访问：
https://Nehc0721.github.io/bibilabu/mario-game.html

## 注意事项
- 确保你有该仓库的推送权限
- 如果仓库不存在，需要先在 GitHub 创建
- 推送前建议先检查文件内容

选择最适合你的方法，完成项目推送！
