# 合成大红中

一个「合成大西瓜」玩法的头像合成小游戏：投放头像，相同头像碰撞后合成升级，一路合出第 9 级和第 10 级「红中」。

## 玩法

- 点击或拖动游戏区域投放头像
- 两个相同的头像碰到一起，就会合成，变成下一级
- 只有前 5 级头像会随机投放
- 合成到第 9 级：屏幕弹出「恭喜你，合成了亮好！」
- 合成到第 10 级：屏幕显示「恭喜你，合成大红中」，「红中」两字红色、加粗、加大
- 头像堆叠超过危险线一段时间，游戏结束

## 目录结构

```text
.
├── index.html       # 页面入口
├── style.css        # 页面样式
├── README.md        # 项目说明
├── wrangler.jsonc   # Cloudflare Workers 配置
└── assets/
    ├── game.js      # 游戏逻辑
    ├── matter.min.js
    └── lv01.png ~ lv10.png
```

根目录只保留页面、样式、说明和部署配置；游戏脚本、物理引擎与头像都位于 `assets/`。

## 技术

- 纯静态页面（HTML / CSS / JavaScript），无构建步骤
- [Matter.js](https://brm.io/matter-js/) 物理引擎（已本地化到 `assets/`，不依赖 CDN）
- Web Audio API 实时合成音效（投放、合成、胜利、结束），右上角可静音
- 最高分保存在浏览器 `localStorage`
- 支持鼠标、触屏与键盘（← → 移动，空格投放）

## 本地预览

在项目根目录运行任意静态服务器，例如：

```bash
python -m http.server 8000
```

然后打开 <http://localhost:8000>。

## 部署到 Cloudflare Workers

站点直接从根目录发布，`wrangler.jsonc` 使用仓库外的 `../dist` 作为 Cloudflare 资源目录：

```powershell
# 在仓库根目录执行：生成只含站点文件的临时发布目录
$dist = Join-Path (Split-Path -Parent (Get-Location)) 'dist'
if (Test-Path -LiteralPath $dist) { Remove-Item -LiteralPath $dist -Recurse -Force }
New-Item -ItemType Directory -Path $dist | Out-Null
Copy-Item -LiteralPath 'index.html','style.css' -Destination $dist
Copy-Item -LiteralPath 'assets' -Destination $dist -Recurse

npx wrangler login
npx wrangler deploy
```

`dist/` 位于仓库外，不需要提交；Workers 只会上传页面、样式和 `assets/` 内容。
