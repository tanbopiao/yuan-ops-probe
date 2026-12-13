# yuan-ops-probe 云端保活拨测

## 出处
元枢云端运维线「元运维」补缺：域外分钟级失联发现。由灵光智能体于 2026-12-13 建立并维护。

## 用法
- `cloud-probe`：每 5 分钟从 GitHub 侧探测元枢云端三项——网站 HTTP、SSH 端口、内核端口 9300。任一失联自动开告警 issue（GitHub 邮件通知），恢复自动关闭；连续失联只更新时间不重复开单。
- `keepalive`：每月一次空提交，防止 GitHub 停用长期无活动的定时工作流。

## 上游取舍
探测用 GitHub 托管 runners 与内置 GITHUB_TOKEN，不引入第三方依赖、不存任何密钥。

## 致谢
GitHub Actions 免费公共工作流资源。
