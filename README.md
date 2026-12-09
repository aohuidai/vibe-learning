# Vibe Learning（Antigravity 版）

想学什么，写一句话。AI 回答你的时候，会一边讲一边把背后的道理画成一张图：有哪几样东西、它们怎么连、背后是哪条规律。看懂了图，你就能自己往下推。

本分支（`antigravity`）基于 [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) 适配官方 **Google Antigravity CLI (`agy`)**，在你的 Mac 本机运行，复用你当前的 Antigravity 账号和模型额度（与桌面端共享系统钥匙串凭证）。

![首页：写一句想学的](docs/images/home.png)

![一步步翻的图：每页出一个变化，讲它的话就画在旁边](docs/images/step.png)

![翻到最后，整张图连起来](docs/images/answer.png)

## 能做什么

- **每个回答一张 AI 自己画的图**。图上写真名字（术语），每个跟一句大白话。讲的是有先后的事，图会一页一页翻：每页出一个变化，讲它的那句话就画在旁边，像老师在白板上边讲边画。
- **哪段没看懂，选中它接着问**。问答挂在旁边的备注里，备注还能展开成一整页，里面再选中再问。不同分支可以同时问，最多 4 个一起回答。沿着备注往下问时，AI 也能看到每次选中那段话的前后文。
- **记着你一路是怎么问下来的**。左边的目录、顶上的地图，重点的页可以标颜色。
- **复述**：想看看自己是不是真懂了，用自己的话讲一遍。AI 把你讲的画出来，和正确的对比，改掉想错的地方。改好的图可以收进首页的「思维模型」。
- **都在你自己的电脑上**：学习记录存在本机 `~/.vibe-learning/`，提问走你本机官方 `agy` CLI 的登录与额度。
- **Antigravity 增强特性**：
  - 顶栏一键切换模型（如快速追问用 `gemini-4-carbon-medium`，深度画图用 `gemini-4-neon-high` 或 `claude-opus-5-5-high`），自动发现账号可用模型；
  - 主模型遇到限流或上游异常时自动切备选模型重试一次；
  - 正文 Markdown 支持 KaTeX 行内/块级数学公式（`$...$`、`$$...$$`、`\(...\)`、`\[...\]`）。

## 安装

需要一台 Mac，装好官方 [Antigravity CLI (`agy`)](https://antigravity.google/docs/getting-started)（如尚未安装：`curl -fsSL https://antigravity.google/cli/install.sh | bash`），并已登录反重力桌面端或在终端登录过 `agy`。

**方法一**：打开「终端」，粘贴这一行，按回车：

```bash
curl -fsSL https://raw.githubusercontent.com/aohuidai/vibe-learning/antigravity/install.sh | bash
```

**方法二（本地仓库安装）**：

```bash
git clone -b antigravity https://github.com/aohuidai/vibe-learning.git
bash vibe-learning/install.sh
```

## 怎么用

- **打开**：点桌面上的「Vibe Learning」（「应用程序」里也有，可以拖到程序坞），或者在 Antigravity 里说「打开 Vibe Learning」。
- **学**：在首页写一句想学的东西，按回车。有先后的事，图会分几页，点「下一步」往下翻。
- **追问**：哪一段没看懂，用鼠标选中它，点「追问」，侧边备注还能展开成整页继续往下分叉。
- **换模型**：点学习页顶栏的模型下拉框即可实时切换并自动保存到 `~/.vibe-learning/settings.json`。
- **复述**：鼠标移到回答上，点右上角的复述图标，用自己的话讲一遍。

## 要知道的

- **花的是你 Antigravity 账号的模型额度**，与反重力桌面端共享本机系统钥匙串登录态，切换桌面端账号后会同步生效。
- **学习记录**存在 `~/.vibe-learning/`，只在你的电脑上。
- **AI 能碰什么**：通过官方 `agy --sandbox --settings` 限制——能上网查资料；默认只读得到每个学习项目自己的文件夹；只能往项目的 `files/` 里存东西；**禁止运行终端命令、调用 MCP 和控制浏览器**。想让它读电脑上别的文件，在 `~/.vibe-learning/settings.json` 中加上 `"readAnywhere": true`。
- 目前只支持 Mac，页面和回答都是中文。

## 它是怎么运转的

```
浏览器里的页面  ⇄  serve.mjs（本机的小服务，127.0.0.1:4178）  ⇄  agy --input-format stream-json --output-format stream-json
                         │
                  ~/.vibe-learning/<项目>/：问答、资料
```

页面把问题和这一页的来龙去脉发给本机的小服务，小服务调用你电脑上的官方 `agy` CLI，回答边写边传回页面，页面边收边画。回答的格式和画图的规矩在 `answer-spec.md`，设计为什么是现在这样在 `docs/design.md`，改它之前先读 `AGENTS.md`。

## 协议

[MIT](LICENSE)。页面用到的开源库（marked、DOMPurify、KaTeX）和它们的协议见 [`vendor/`](vendor/README.md)。
