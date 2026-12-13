# MochiTree Plus

一个独立的 MochiTree 风格 3D 圣诞互动网页升级版。

灵感来源：[`xjsbx8/mochi-tree`](https://github.com/xjsbx8/mochi-tree)。
本项目为独立实现，不修改原作者仓库，也不冒充原项目官方版本。

## 在线部署（GitHub Pages）

1. 在自己的 GitHub 账号中新建一个 **Public** 仓库，例如 `mochitree-plus`。
2. 将本项目全部文件上传到仓库根目录（确保 `index.html` 在根目录）。
3. 打开仓库的 **Settings → Pages**，将 Source 设为 **GitHub Actions**。
4. 上传并提交本仓库自带的 `.github/workflows/pages.yml` 工作流（如果尚未随文件一起上传）。
5. 打开 **Actions**，等待 `Deploy to GitHub Pages` 成功。
6. 网站地址通常为 `https://你的用户名.github.io/mochitree-plus/`。

GitHub Pages 只负责托管静态网页。网页里的云端留言/附件同步，需要在网页「云端设置」里连接你自己的 Supabase 项目并初始化数据库；不配置时，3D 场景仍可浏览和体验，但不能实现多人云端同步。

## 当前功能

- 3D 极光、镜面湖、圣诞树、飘雪与互动挂饰
- 拖动旋转、滚轮/触屏缩放、点击挂饰查看信件
- 自定义寄件人、收件人、留言与信纸颜色
- 图片/视频附件
- 可选 Supabase 云端留言与实时同步

## 注意

- 页面依赖 Three.js、Supabase JS 和字体 CDN，访问时需要联网。
- 不要把 Supabase `service_role` / secret key 放进前端；只能使用公开 anon / publishable key。
- 开放式匿名留言墙可能遭遇垃圾内容。正式公开分享前建议加验证码、限流、审核与删除管理。
- 本项目是独立升级版，不是原仓库的官方发布。
