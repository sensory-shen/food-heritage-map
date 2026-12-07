# 中餐非遗寻味地图 · DeepSeek 部署版

本项目以现有暖色网页原型 v8 为基础，保留地图、清单、六味精选、栏目切换和专题地图，并将「疑义相析」聊天窗口接入 DeepSeek API。

## 文件结构

- `public/index.html`：完整网页
- `data/knowledge.json`：从原网页六项精品栏目与55条已有坐标的项目记录（原底表项目总数为82，未定位项目尚未进入当前地图）提取的 Agent 上下文
- `server.js`：后端 API；DeepSeek Key 只在服务器端读取
- `render.yaml`：Render 部署配置
- `.env.example`：本地配置示例

## 本地运行

需要 Node.js 20 或更高版本。复制 `.env.example` 为 `.env`，填写 `DEEPSEEK_API_KEY`，然后执行：

```bash
npm install
npm start
```

浏览器访问 `http://localhost:3000`。健康检查：`http://localhost:3000/api/health`。

## 部署到互联网（Render）

1. 解压项目压缩包。
2. 在 GitHub 新建仓库，将**解压后的项目文件夹内部所有文件**上传到仓库根目录；确认根目录直接看到 `render.yaml`、`package.json`、`server.js`、`public`、`data`。
3. 登录 https://dashboard.render.com/ ，选择 **New → Blueprint**，连接该 GitHub 仓库。Render 会读取 `render.yaml` 创建 Node Web Service。
4. 在 Render 的 Environment 中填写 `DEEPSEEK_API_KEY` 的真实值，保存并部署。
5. 部署成功后，Render 会提供 `https://....onrender.com` 网址。打开 `/api/health`，确认返回 `ok: true`、`apiConfigured: true`，再回首页测试 Agent。

也可以通过 **New → Web Service** 手动创建，配置 Runtime `Node`、Build Command `npm install`、Start Command `npm start`、Health Check Path `/api/health`。

## 安全与功能边界

- 不要把真实 API Key 写入 HTML、JS、README 或 GitHub；`.env` 已加入 `.gitignore`。
- 六项精品项目会把网页现有「古法本味」「一方水土」「前世今生」内容作为上下文。
- 其他项目目前只有名称、地区、类别等底表字段，Agent 会说明资料不足，不会假装拥有完整档案。
- 切换项目会清空上一项目的对话；同一项目内支持连续追问。
- 服务端包含基础频率限制、输入长度校验和超时处理。
- Render 免费 Web Service 在一段时间无访问后可能休眠，首次唤醒需要等待；DeepSeek API 按实际模型和 token 使用量计费。

## 模型配置

默认模型 `deepseek-flash`，API 地址 `https://api.deepseek.com`。可通过 Render 环境变量 `DEEPSEEK_MODEL` 更换模型，无需修改前端。

## v4.6 图片与地图更新

- 六项精品及首页首图使用 Wikimedia Commons 对应食物照片；请保留页面底部的来源说明。
- 主地图新增 Esri World Topographic Map 地形底图，并叠加透明 World Hillshade 地形阴影。
- 地图中的六项精品点位使用对应食物照片标记；其他项目仍使用类别图标。
- 图片依赖 Wikimedia Commons 在线访问；地图底图依赖 Esri 在线瓦片服务。

## v4.6 图片与地图更新

- 六项精品及首页首图使用 Wikimedia Commons 对应食物照片；请保留页面底部的来源说明。
- 主地图新增 Esri World Topographic Map 地形底图，并叠加透明 World Hillshade 地形阴影。
- 地图中的六项精品点位使用对应食物照片标记；其他项目仍使用类别图标。
- 图片依赖 Wikimedia Commons 在线访问；地图底图依赖 Esri 在线瓦片服务。

## v4.6 图片与地图更新

- 六项精品及首页首图使用 Wikimedia Commons 对应食物照片；请保留页面底部的来源说明。
- 主地图新增 Esri World Topographic Map 地形底图，并叠加透明 World Hillshade 地形阴影。
- 地图中的六项精品点位使用对应食物照片标记；其他项目仍使用类别图标。
- 图片依赖 Wikimedia Commons 在线访问；地图底图依赖 Esri 在线瓦片服务。

## v4.6 图片与地图更新

- 六项精品及首页首图使用 Wikimedia Commons 对应食物照片；请保留页面底部的来源说明。
- 主地图新增 Esri World Topographic Map 地形底图，并叠加透明 World Hillshade 地形阴影。
- 地图中的六项精品点位使用对应食物照片标记；其他项目仍使用类别图标。
- 图片依赖 Wikimedia Commons 在线访问；地图底图依赖 Esri 在线瓦片服务。


## v5.1 整合备份说明（2026-12-07）

本目录为可部署的完整仓库备份，根目录包含 `server.js`、`package.json`、`render.yaml`、`data/knowledge.json` 和 `public/` 静态站点资源。前端已更新为栏目顺序与视觉统一版。部署前请在 Render 环境变量中保留/设置 `DEEPSEEK_API_KEY`，不要将真实 API Key 上传至 GitHub。该包整合了本地最近可用的完整项目版本与后续前端、图片资源更新，未与 GitHub 在线仓库做逐文件同步校验。
