# LynxCatTheThird 的第三个 Hexo 站点

使用 [Dragonfly](themes/dragonfly/README.md) 主题。主题配置位于 [\_config.dragonfly.yml](_config.dragonfly.yml)，Hexo 配置位于 [\_config.yml](_config.yml)。

> [!Caution]
> Dragonfly 的开发高度依赖 AI 编程工具。虽然开发者已经对全部由 AI 生成的代码尽力做过人工审核，但是由于知识和精力所限，并不能保证所做的修改没有任何问题。简而言之，您可以将本项目理解为许愿编程（Wish Coding）的产物。
>
> 因此，在您迁移之前，请完整备份旧的站点配置，用自己全部的文章在本地和预览环境测试，并详细检查全部功能，切勿直接推送至生产环境！

```sh
git submodule update --init --recursive
npm install
npm run build
```

安装命令会同时安装主题生产依赖。主题开发、配置与迁移说明见主题目录的文档；站点自身许可见 [LICENSE](LICENSE)，主题许可和来源见主题的 [LICENSE](themes/dragonfly/LICENSE) 与 [NOTICE](themes/dragonfly/NOTICE)。

预览：<https://web-v3-tester.vercel.app/>
