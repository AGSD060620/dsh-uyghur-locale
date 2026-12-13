# dsh-uyghur-locale — DeepSeek Harness 维吾尔语界面插件

给 DeepSeek Harness 加上维吾尔语（ئۇيغۇرچە，语言代码 `ug`，阿拉伯字母、从右到左）界面。只做界面本地化：聊天、设置、插件管理、审批、任务/会话、侧边栏、工作区等核心界面的文字译成维语；还没译到的条目自动回退英文，不会空白或报错。

## 安装

先装好 DeepSeek Harness（桌面版或 web 版），然后把本插件文件夹注册进去。

桌面版（macOS / Linux，bash）：

```bash
cd dsh-uyghur-locale
dsh plugin --profile desktop add link:$(pwd)
```

桌面版（Windows，PowerShell）：

```powershell
cd dsh-uyghur-locale
dsh plugin --profile desktop add link:(Get-Location).Path
```

Web 版：

```bash
cd dsh-uyghur-locale
dsh plugin --profile web add link:$(pwd)
dsh web
```

## 使用

打开 **Settings → Language**（设置 → 语言），选择 **ئۇيغۇرچە** 即可。界面方向（RTL）由 DeepSeek Harness 本身处理；插件另外给维语指定了合适的字体栈（Microsoft Uighur / UKIJ / Noto Naskh Arabic）。

## 卸载

```bash
dsh plugin --profile desktop remove dsh-uyghur-locale
# web 版把 desktop 换成 web
```

## 说明与限制

- 覆盖范围：核心界面命名空间（common、chat、conversation、settings 系列、pluginManager、workspace、sidebar 系列、approval、command、subagent、job 等）。其余长尾界面（如 forgePanel、timeline、trajectory、stats、liveshare、schedule 等）暂未翻译，显示英文回退。
- 菜单栏、右键菜单、更新弹窗属于桌面外壳，插件改不了。
- DeepSeek Harness 升级后新增的字符串会先显示英文，补译后更新本插件即可。
- 译文欢迎纠正：直接改 `locale/ug/<命名空间>.json`，然后运行 `node tools/build-client.mjs` 重新生成 `lib/client.js`。占位符如 `{name}` 必须原样保留。

## 致谢与许可

插件结构参考了 [sayho-pm/dsh-locale-pack](https://github.com/sayho-pm/dsh-locale-pack)（MIT 许可）的 locale-pack 做法：通过 `ctx.locale.addLanguage` 注册语言、`ctx.locale.register` 注册词典，缺失条目回退英文。本仓库代码为独立实现，维语译文为本项目原创。

MIT License.
