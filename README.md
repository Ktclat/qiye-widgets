# 栖页小组件 · Qiye Widgets

本仓库独立维护栖页小组件的源码、清单、资源、测试和发布。桌面系统、窗口管理、主题、宿主 API 和基础设置位于 [Ktclat/qiye](https://github.com/Ktclat/qiye)。

需要栖页 0.10.0 或支持宿主 API v2 的版本。在栖页 **设置 → 组件源** 启用预置的官方源，然后从 **添加 → 小组件** 选择组件。新安装的栖页不附带组件，也不会默认连接本仓库。

官方源：<https://ktclat.github.io/qiye-widgets/index.json>

```sh
npm test
npm run check
npm run build
```

源码在 `src/`，每个组件的清单在 `manifests/`，隔离运行适配器在 `runtime/`，测试在 `tests/`。构建产物只包含组件网页和目录，不包含主程序扩展包。

发布使用本仓库独立的 `vX.Y.Z` 标签。目录指向 `/releases/X.Y.Z/widget.html` 的固定版本。更新目录后，已添加的组件需手动更新；旧版本页面保留以便回退。组件发布不触发主程序构建或版本更新。

如需重新部署已发布的目录与历史组件，在 Actions 的 **Verify and publish widgets** 中选择 **Run workflow → main**。工作流校验通过后，从 `gh-pages` 获取已构建的静态文件并发布。若只有部署作业失败，可单独重跑该作业，继续使用已上传的同一份文件。

完整协议、开发和发布说明见 [架构说明](docs/ARCHITECTURE.md)。原生组件实现及研究记录见 [组件文档](docs/WIDGETS.md)。组件实现迁移自 qiye 提交 `018b3b1`。本仓库原创代码统一使用 **GPL-3.0-only**，与 [主程序](https://github.com/Ktclat/qiye) 一致，完整许可见 [LICENSE](LICENSE)。发布包从 LICENSE 生成同一许可证的兼容副本 LICENSE-GPL-3.0；第三方代码、字体及素材遵循各自的原许可证，详见 [第三方声明](docs/THIRD_PARTY.md)。

**维护者声明：** 本仓库维护者不希望 Anthropic（含 Claude 及其相关服务）使用本仓库内容，例如抓取、训练或评估。此声明不是新增许可条款，不改变现有许可授予的权利，也不代表上游作者。
