# yuan-ops-probe

云端可用性探测：每 5 分钟检查网站 HTTP、SSH 端口与内核判活，失联自动开告警 Issue，持续失联超 15 分钟触发实例重启（每小时最多一次）。

## 配置

- `SERVER_HOST`（可选，GitHub Secrets）：SSH 探测目标主机名或 IP，默认 `api.huodouai.com`。
- `TENCENT_SECRET_ID` / `TENCENT_SECRET_KEY`（GitHub Secrets）：腾讯云 API 凭据，用于失联保险丝重启。
