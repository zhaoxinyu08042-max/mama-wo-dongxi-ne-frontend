# mama-wo-dongxi-ne-frontend
# 妈！我东西呢？前端

一个帮助用户记录物品存放位置、搜索物品位置，并结合语音录入、图像识别和习惯推荐的轻量前端页面。

## 项目简介

这个仓库是 **“妈！我东西呢？”** 的前端部分，采用原生 HTML、CSS 和 JavaScript 编写，不依赖 React、Vue 或其他前端框架。

核心功能包括：

- 用户注册 / 登录
- 物品录入
- 搜索已保存物品
- 语音录入辅助填写
- 图像识别辅助填写
- 基于历史记录的位置推荐

## 技术栈

前端技术：

- HTML
- CSS
- Vanilla JavaScript

后端依赖：

- Railway 部署的 Node.js / Express API
- PostgreSQL 数据库
- OpenAI 语音识别与图像识别接口代理

## 目录结构

```text
.
├── index.html
└── README.md
```

## 本地运行

直接打开 `index.html` 即可。
```

## 后端接口配置

前端通过 `index.html` 中的 `API_BASE` 变量连接后端 API。

当前示例：

```js
const API_BASE = 'https://mama-wo-dongxi-ne-backend-production.up.railway.app';
```

如果后端地址变更，请修改为新的线上 API 地址。

## 部署方式

### GitHub Pages

本项目适合直接部署到 GitHub Pages。

#### 发布步骤

1. 将首页文件命名为 `index.html`
2. 上传到仓库根目录
3. 打开仓库 `Settings`
4. 进入 `Pages`
5. 在 **Build and deployment** 中设置：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
6. 保存后等待 GitHub 自动发布

发布成功后，访问地址通常为：

```text
https://你的用户名.github.io/仓库名/
```

例如：

```text
https://zhaoxinyu08042-max.github.io/mama-wo-dongxi-ne-frontend/
```

## 功能说明

### 1. 登录 / 注册
用户通过邮箱和密码创建账户并登录，登录后获得专属数据空间。

### 2. 物品录入
用户可以填写：

- 物品名称
- 存放位置
- 物品类别
- 补充说明
- 图片

### 3. 语音录入
用户可以使用浏览器录音，将语音发送给后端进行语音转文字，并自动回填表单。

### 4. 图像识别
用户上传图片后，前端将图片发送给后端识别，并自动填写：

- 物品名称
- 建议位置
- 类别
- 描述信息

### 5. 搜索
用户可以按照物品名、类别或位置关键词搜索已保存的记录。

### 6. 推荐位置
系统会根据历史记录，推荐常用存放位置。

## 注意事项

- 本项目依赖后端 API，若后端不可用，注册、登录、保存、搜索、语音识别和图像识别都会失败。
- 浏览器需要允许麦克风权限，语音录入才能正常工作。
- 图片识别依赖后端 OpenAI 代理接口。
- 若通过 GitHub Pages 部署，前端为公开可访问页面，请不要在前端代码中暴露任何私密密钥。

## 后端仓库

后端仓库：

```text
zhaoxinyu08042-max/mama-wo-dongxi-ne-backend
```

## 后续可优化方向

- 将单文件页面拆分为模块化结构
- 接入本地持久化登录态
- 增加删除 / 编辑物品功能
- 优化移动端体验
- 引入组件化框架（如 React / Vue）
- 增加更完善的错误提示和加载状态

## License

MIT
