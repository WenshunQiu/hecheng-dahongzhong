# 合成大红中

一个「合成大西瓜」玩法的头像合成小游戏：投放头像，相同头像碰撞后合成升级，一路合出第 9 级和第 10 级「红中」。

## 玩法

- 点击或拖动游戏区域投放头像
- 两个相同的头像碰到一起就会合成，变成下一级
- 只有前 5 级头像会随机投放
- 合成到第 9 级：屏幕弹出「恭喜你，合成了亮好！」
- 合成到第 10 级：屏幕显示「恭喜你，合成大红中」，「红中」两字红色、加粗、加大
- 头像堆叠超过危险线一段时间，游戏结束

## 技术

- 纯静态页面（HTML / CSS / JavaScript），无构建步骤
- [Matter.js](https://brm.io/matter-js/) 物理引擎（已本地化到 `vendor/`，不依赖 CDN）
- Web Audio API 实时合成音效（投放、合成、胜利、结束），右上角可静音
- 最高分保存在浏览器 `localStorage`
- 支持鼠标、触屏与键盘（← → 移动，空格投放）

## 本地预览

在本目录运行任意静态服务器，例如：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 部署到 GitHub Pages

1. 把本目录内容推送到 GitHub 仓库的 `main` 分支
2. 仓库 Settings → Pages → Source 选择 `Deploy from a branch`
3. Branch 选 `main`，目录选 `/ (root)`，保存
4. 稍等片刻，访问 `https://<用户名>.github.io/<仓库名>/`

## 素材

`assets/lv01.png` ~ `assets/lv10.png` 由 `头像贴纸素材包` 中的 10 张头像整理而来。

## 部署到 Cloudflare Workers

仓库已经提交可直接发布的静态资源 `dist/`。Cloudflare Workers 的配置位于根目录 `wrangler.jsonc`，资源目录明确指向 `./dist`。

```powershell
npx wrangler login
npx wrangler deploy
```

也可以不登录交互式 CLI，在 Cloudflare 控制台通过 **Workers & Pages** 导入 Git 仓库；构建命令留空，部署命令使用 `npx wrangler deploy`。部署前可运行以下命令检查配置：

```powershell
npx wrangler deploy --dry-run
```
