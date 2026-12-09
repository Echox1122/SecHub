# SecHub · 网络安全工具集

本仓库用于汇总网络安全学习与 SRC（安全应急响应中心）漏洞挖掘过程中常用的工具与资料。

## 当前收录

### 幻影（Phantom）— SRC 页面信息收集浏览器扩展

- **版本**：v1.8.3
- **类型**：Chrome / Edge MV3 浏览器扩展，纯前端，无需编译
- **功能**：页面内自动提取 API 接口、域名子域、JS/CSS 资源、邮箱/手机号/身份证/IP/JWT/云厂商 AK/SK 等敏感信息，支持深度递归扫描、AST 语法树分析、Vue 路由提取、Webpack/SourceMap 解析、批量 API 测试与结果导出
- **本地路径**：见 `Phantom/` 目录

> ⚠️ **重要声明：本工具为转载收录，非本仓库原创。**
>
> - **原始项目**：[Team-intN18-SoybeanSeclab/Phantom](https://github.com/Team-intN18-SoybeanSeclab/Phantom)
> - **原作者**：Phantom、yihuo、Junzhe(Kosef) Wang（SoybeanSeclab 大豆安全实验室）
> - **许可证**：Apache License 2.0（见 [`Phantom/LICENSE`](Phantom/LICENSE) 及本仓库 [`LICENSE`](LICENSE)）
> - **转载目的**：学习、研究与安全工具整理；完整保留原作者版权声明与原始许可证，未做实质性修改
> - 如原作者或权利方认为本转载不妥，可通过 GitHub Issue 联系，将立即处理

## 合规使用提醒

1. 幻影仅可用于**授权范围内**的安全测试（SRC 收录资产、自有资产或书面授权目标）
2. 禁止用于未授权渗透、入侵、数据窃取等任何非法用途
3. 使用前请阅读原始项目的 README 与许可证，遵守目标站点安全策略与所在地法律法规
4. 使用者需自行承担使用责任

## 目录结构

```
SecHub/
├── README.md          # 本说明（含署名声明）
├── LICENSE            # Apache-2.0 许可证副本
└── Phantom/           # 幻影扩展完整源码（原样转载）
    ├── manifest.json  # MV3 扩展清单
    ├── popup.html     # 插件界面
    ├── background.js / content.js
    ├── src/           # 扫描器核心（AST/Vue/Webpack/ApiTester 等）
    ├── filters/       # 提取规则
    ├── icons/         # 图标资源
    └── LICENSE        # 原始许可证（来自上游仓库）
```

---

*本仓库遵循 Apache-2.0 许可证分发所收录的工具；原始工具的知识产权归其原作者所有。*
