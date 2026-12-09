---
name: vibe-learning
description: 打开 Vibe Learning（Antigravity 版）：一个在本机网页里树状追问、边讲边画图的学习应用。用户说「/vibe-learning」「打开 Vibe Learning」「打开学习页」「我想学 X」「用 Vibe Learning 学 X」「Vibe Learning 怎么用」「Vibe Learning 换个模型」「更新 Vibe Learning」「让 Vibe Learning 能读我电脑上的文件」「Vibe Learning 打不开 / 报错」「卸载 Vibe Learning」时使用。
---

# Vibe Learning（Antigravity 版）

这个 skill 所在的文件夹（一般是 `~/.gemini/config/skills/vibe-learning`）就是整个程序。学习在浏览器的本机网页里进行，底层调用官方 Antigravity CLI（`agy`），与反重力桌面端共享登录态。跟用户说话用中文、用大白话，不讲技术细节，除非他问。

下面的命令里，`$VL` 指这个文件夹。

## 打开

```
open -a "Vibe Learning"
```

它会在后台开好本机服务（`http://127.0.0.1:4178`），再在浏览器里打开首页。找不到这个应用，运行 `node "$VL/setup.mjs"` 重新做图标、打开首页（没有 `node` 命令，就用 `~/.vibe-learning/_node/bin/node`）。

打开以后，用一两句话告诉他首页在浏览器里开好了。他是第一次用、或者问怎么用，照下面「怎么用」讲给他。

## 我想学 X

先照「打开」把服务开起来，等 `curl -s --noproxy '*' http://127.0.0.1:4178/__vl` 有回应，再替他开一个项目（`<他的原话>` 照原样放进 JSON）：

```
curl -s --noproxy '*' -X POST -H 'Content-Type: application/json' -H 'Origin: http://127.0.0.1:4178' -d '{"q":"<他的原话>"}' http://127.0.0.1:4178/api/new
```

拿到 `slug` 后运行 `open "http://127.0.0.1:4178/<slug>/#ask=<他的原话，URL 编码>"`，页面会自己开始回答这句话。告诉他回答在浏览器里。

## 怎么用（讲给他听）

- 在首页写一句想学的东西，按回车。AI 一边讲一边画图；有先后的事，图会分几页，点「下一步」往下翻。
- 哪一段没看懂，用鼠标选中它，点「追问」，问答会挂在旁边；还能在旁边接着追问，或者点开成一整页继续往下分叉。不同分支可以同时问，最多 4 个一起回答。沿着备注往下问时，AI 也能看到每次选中那段话的前后文。
- 顶栏可以直接切换模型（快速档适合查小概念，深度档适合画复杂原理图）；主模型异常时会自动切换备选模型重试。
- 想看看自己懂没懂：鼠标移到回答上，点右上角的复述图标，用自己的话讲一遍，AI 会把他讲的画出来、帮他改对。改好的图能收进首页的「思维模型」。
- 用的是你本机 Antigravity 的登录和额度。学习记录只存在这台电脑的 `~/.vibe-learning/` 里。

## 换模型

除了直接在学习页顶栏下拉框切换，也可以直接编辑 `~/.vibe-learning/settings.json`：

```json
{
  "model": "gemini-4-neon-high",
  "fallbackModel": "claude-sonnet-5-5-high"
}
```

运行 `agy models` 可以查看当前账号所有可用模型标识。

## 更新

```
bash "$VL/install.sh"
```

会同步最新版、重新做图标、重启服务，学习记录不动。

## 让它能读电脑上的文件

页面上的 AI 默认只读得到每个学习项目自己的文件夹，不能运行终端命令或调 MCP。他想让它讲自己电脑上的代码、软件、设置时，先用一句话说清：打开以后它能读这台电脑上的所有文件；它也会上网查资料，网页里万一藏着骗 AI 的话，可能被骗去读私人文件。他同意了，在 `~/.vibe-learning/settings.json` 里加上 `"readAnywhere": true`，下一次提问起生效。想关掉，删掉这一项。

## 出问题

- **点图标没反应、首页打不开**：运行 `node "$VL/serve.mjs"` 看它说什么；日志在 `~/.vibe-learning/server.log`。端口被占了，告诉他是哪个程序占的。
- **页面上说「找不到 agy 命令」**：运行 `curl -fsSL https://antigravity.google/cli/install.sh | bash` 安装官方 Antigravity CLI，再运行 `node "$VL/setup.mjs"` 重新做图标。
- **页面上说「没有登录」**：先在反重力桌面端登录，或在终端运行 `agy` 完成登录。
- **页面上说「连不上 Antigravity」**：先看终端里的 `agy models` 能不能跑通。上网要开代理的话，打开代理后重启服务（先 `node "$VL/serve.mjs" stop`，再重新点图标）。
- **用量到上限**：可以在页面顶栏切到另一个模型家族（例如在 Gemini 4 和 Claude 5.5 之间切换），或等额度恢复。

## 卸载

先 `node "$VL/serve.mjs" stop`，再删掉「应用程序」里的 `Vibe Learning.app`、桌面上的「Vibe Learning」快捷方式和 `$VL` 这个文件夹。学习记录在 `~/.vibe-learning/`，要不要删问他。

## 改它

想改页面、回答的样子或后端调用，在 `$VL` 里开会话，先读 `AGENTS.md`。
