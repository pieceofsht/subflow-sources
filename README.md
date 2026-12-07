# SubFlow 订阅源与签到脚本仓库 (`subflow-sources`)

本仓库是 **SubFlow (`app.subflow`)** 本地订阅推送应用的独立扩展源仓库，将具体网站订阅规则、签到打卡脚本与应用宿主彻底解耦。

## 一键导入地址

在 SubFlow 应用的 **「网站」 -> 「导入订阅源」** 中粘贴以下仓库索引直链即可浏览并按需勾选安装订阅源及绑定的签到脚本：

```text
https://raw.githubusercontent.com/pieceofsht/subflow-sources/main/index.json
```

也可以直接粘贴 `sources/<site>.json` 单源直链或 `checkins/<task>.json` 签到脚本直链单独导入。

## 目录结构

- `index.json`：仓库源目录索引（包含各订阅源元信息与关联的可选签到脚本列表）
- `sources/*.json`：独立订阅源定义（支持 `timeline_*`、`dlsite`、`discuz`、`phpwind`、`invision`、`kemono`、`html_forum`、`rss` 及自定义 `css_selector` 选择器规则）
- `checkins/*.json`：与订阅源 `siteId` 绑定的可选自动签到/任务脚本（支持冷却周期打卡、零点定时签到及 `declarative_http` 声明式请求步骤）

## 自定义通用网页 / RSS / 签到脚本扩展

除内置引擎外，任何符合以下结构的 JSON 直链均可直接导入 SubFlow：

### 1. 自定义 CSS 选择器或 RSS 订阅源 (`sources/custom_example.json`)
```json
{
  "id": "MY_GALLERY",
  "version": 1,
  "label": "示例画廊",
  "mark": "画",
  "category": "自定义源",
  "engine": "css_selector",
  "home": "https://example.com",
  "hosts": ["example.com"],
  "rules": {
    "itemSelector": "article.post-card",
    "titleSelector": "h2.title",
    "linkSelector": "a.permalink",
    "imageSelector": "img.cover",
    "authorSelector": ".author-name",
    "nextSelector": "a.next-page",
    "articleBodySelector": ".entry-content"
  },
  "targets": [
    {"name": "最新作品", "url": "https://example.com/latest", "kind": "BOARD"}
  ],
  "checkIns": []
}
```

### 2. 绑定到订阅源的可选声明式签到脚本 (`checkins/custom_signin.json`)
```json
{
  "id": "MY_GALLERY_SIGNIN",
  "siteId": "MY_GALLERY",
  "version": 1,
  "label": "示例每日签到",
  "rule": "每 24 小时执行一次签到请求",
  "page": "https://example.com/checkin",
  "schedule": "cooldown_hours",
  "cooldownHours": 24,
  "driver": "declarative_http",
  "params": {
    "tokenPage": "https://example.com/checkin",
    "tokenRegex": "name=\"formhash\" value=\"([0-9a-zA-Z]+)\"",
    "actionUrl": "https://example.com/checkin?action=sign&formhash={{token}}",
    "method": "POST",
    "formFields": {"qdxq": "kx", "todaysay": "签到"},
    "successRegex": "签到成功|今日已签"
  }
}
```
