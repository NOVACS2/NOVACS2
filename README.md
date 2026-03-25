# NOVA CS2 开箱平台

> 🎮 纯前端 CS2 开箱娱乐演示网站，无需后端，支持一键部署到 GitHub Pages

---

## ✨ 功能特色

- 🔓 **模拟开箱** — 滚动动画 + 概率加权掉落系统
- 🎆 **稀有品特效** — 金级/隐秘级掉落触发烟花动画  
- 📊 **实时掉落栏** — 底部滚动播报玩家获得物品
- 🔥 **热门掉落展示** — 每8秒刷新一次
- 📱 **全设备适配** — 手机/平板/PC 均可使用
- ⚡ **零依赖** — 纯 HTML/CSS/JS，无需安装任何包

---

## 🚀 部署到 GitHub Pages（3步完成）

### 方法一：GitHub Actions 自动部署（推荐）

1. **创建 GitHub 仓库**
   ```
   新建一个 public 仓库，例如：nova-cs2
   ```

2. **上传文件**
   ```
   将 index.html 和 .github/ 文件夹一起上传到仓库根目录
   ```

3. **开启 Pages**
   ```
   仓库 → Settings → Pages
   Source 选择：GitHub Actions
   保存后等待约1分钟即可访问
   ```

   访问地址：`https://你的用户名.github.io/仓库名/`

---

### 方法二：直接从分支部署

1. 上传 `index.html` 到仓库 `main` 分支根目录
2. `Settings → Pages → Source → Deploy from branch → main / (root)`
3. 等待约2分钟，访问生成的链接

---

## 📁 文件结构

```
nova-cs2/
├── index.html                    # 主页面（全部代码在这里）
├── README.md                     # 说明文档
└── .github/
    └── workflows/
        └── deploy.yml            # 自动部署脚本
```

---

## ⚠️ 免责声明

本项目仅供**学习与娱乐演示**，不涉及任何真实货币交易、赌博行为或实际CS2物品。
开箱结果完全由前端随机数生成，不与任何游戏账户关联。

---

## 🛠 本地运行

直接用浏览器打开 `index.html` 即可，无需任何服务器。

```bash
# 或用 Python 起一个本地服务器
python3 -m http.server 8080
# 访问 http://localhost:8080
```
