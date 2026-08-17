# MC 风格桌宠 (Electron)

一个 Minecraft 风格的桌面宠物应用，使用 Electron 构建。

## 🎮 功能特性

- **双角色切换**: 史蒂夫 (Steve) 和苦力怕 (Creeper)
- **互动玩法**: 
  - 鼠标拖拽移动
  - 点击跳跃 + 爱心特效
  - 随机对话气泡
  - 自动行走模式
- **键盘控制**:
  - `←` `→`: 左右移动
  - `空格`: 跳跃
  - `C`: 切换角色
  - `L`: 开关对话
- **MC 风格场景**: 蓝天白云、像素草地背景

## 🚀 快速启动

### 前置要求
- Node.js (v16+)
- npm

### 安装与运行

```bash
# 1. 克隆项目
git clone <你的GitHub仓库地址>
cd <仓库目录>

# 2. 安装依赖
npm install

# 3. 启动应用
npm start
```

## 📦 打包发布 (可选)

```bash
# 安装打包工具
npm install --save-dev electron-builder

# 在 package.json 中添加 build 配置后执行
npm run build
```

## 🎯 使用说明

1. 应用启动后，你会看到 MC 风格的桌面宠物
2. 点击右下角按钮切换角色
3. 拖动宠物到任意位置
4. 点击宠物可触发跳跃动画
5. 使用键盘方向键控制移动

## 📁 项目结构

```
├── main.js          # Electron 主进程
├── mc-pet.html      # 宠物界面 (HTML/CSS/JS)
├── package.json     # 项目配置
└── README.md        # 说明文档
```

## 📝 License

MIT
