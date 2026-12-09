<!-- locale: zh-CN | source_locale: ko -->

# User Journey

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文** · [繁體中文](README.zh-TW.md)

输入网站首页地址，让 AI 访客（用户画像）在真实浏览器中模拟浏览，评估访客能否顺利找到目标页面和关键信息的 macOS 桌面应用。应用会记录成功率、首击命中率、卡点位置及每一步的判断理由，并输出可视化结果与 A4 PDF 报告。

> **分发说明：** 本仓库 **仅分发安装包**，不公开源代码。  
> **界面语言说明：** 当前桌面界面与导出的 PDF 报告仅支持韩语。

---

## 下载与安装

请前往 [**最新发行版（GitHub Releases）**](https://github.com/Hansoo3366/user-journey-releases/releases/latest) 下载 `.dmg` 安装包。

### macOS（Apple Silicon · macOS 12 及以上）

1. 打开 `User.Journey_<版本>_aarch64.dmg`，将 **User Journey.app** 拖入 **应用程序（Applications）** 文件夹。
2. 由于安装包未经过 Apple 公证（Notarization），首次启动时 macOS Gatekeeper 会提示“已损坏”并阻止打开。请在终端执行一次以下命令解除隔离属性：

```sh
xattr -cr "/Applications/User Journey.app"
```

- **暂不支持的环境：** Intel Mac 与 Windows 安装包目前尚未提供。

---

## 使用前准备

- **浏览器：** 本机需安装 **Google Chrome** 或 **Microsoft Edge（120 及以上）**。
- **AI API Key：** 需要 Anthropic（Claude）、Google（Gemini）或 OpenAI 的 API Key。在应用引导界面或设置中填写，密钥仅加密保存在 macOS 钥匙串中。
  - 默认探索模型为 `Claude Opus 5.5`，可在设置中切换为 Gemini 或 OpenAI 模型。
  - **信息查找的语义判定** 与 **站点内容检查** 当前固定使用 Anthropic（`Claude Sonnet 5.5`）。

---

## 使用步骤

1. 首次启动应用，输入待测网站的首页地址（例如 `https://www.example.com`）。
2. 在接下来的引导页面填写 AI 服务商 API Key（也可跳过，稍后在设置中填写）。
3. 在 **新建测试** 页面创建场景：
   - 选择 **页面到达**（抵达目标 URL）或 **信息查找**（摘录页面原文并作答），并选用内置画像（4 种常规 + 2 种无障碍：读屏用户、听障用户）或自定义画像。
4. 确认预估耗时与费用后启动测试。运行期间可实时观看浏览器画面，结束后可在结果页查看详情或导出 A4 PDF 报告。

---

## 评测内容

- **双模式探索：** 每个场景均同时运行 **允许站内搜索** 与 **仅用菜单导航** 两种模式，按设定重复次数执行（默认 2 次，共 4 次运行）。
- **人工耗时耐心上限：** 为排除模型响应速度波动，系统按操作累加模拟人工耗时（新页面 8 秒、点击 2 秒、输入搜索词 6 秒等），超过画像耐心上限（约 1、3 或 6 分钟）即判定为放弃。
- **指标与回放：** 提供成功率、目标页到达率、首击命中率、路径效率、点击数中位数、卡点位置、路径流向图，以及逐步截图与 AI 思考过程。
- **站点内容检查：** 测试结束后自动排查已访问页面及相关页面中的数值矛盾、表述不一致、命名差异与信息缺失。

---

## 费用与限制

- **API 费用：** 所有请求直接通过您本人的 API Key 发起，费用由对应服务商计费。使用 `Claude Opus 5.5` 运行 1 个场景 × 4 次（2 模式 × 2 重复）大致花费 **$0.3–$2**，测试后自动执行的站点内容检查每批次约 **$0.20**。启动前会显示预估费用，实际支出可在 **用量** 页面查看。
- **无法探索的页面：** 需要登录的页面、严格反爬虫/WAF 拦截页及触发 CAPTCHA 的页面无法完成探索。
- **结果解读：** AI 访客不等同于真实用户，结果适合用于诊断站点信息架构与文案的可发现性，不替代真实流量统计。

---

## 隐私与本地数据

- 不向任何开发者服务器回传数据。所有网络请求仅由您的 Mac 直接发往目标网站及所选 AI 服务商。
- 测试记录与截图仅保存在本地目录：`~/Library/Application Support/dev.userjourney.desktop/`
- API Key 仅存放于 macOS 钥匙串，不会写入导出的报告中。

---

## 反馈与致谢

- 如遇问题或有建议，请在 [GitHub Issues](https://github.com/Hansoo3366/user-journey-releases/issues) 提交反馈。
- 应用界面与 PDF 报告使用 [Pretendard](https://github.com/orioncactus/pretendard) 字体（SIL Open Font License 1.1）。
