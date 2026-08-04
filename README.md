# 工商注册资料 AI 审核工作流

基于本地部署的 Dify、通义千问 `qwen3.7-max` 和企业微信机器人，实现工商注册资料提取、完整性检查、结构化审核及群消息通知。

> 本仓库仅保存脱敏后的项目说明。API Key、Webhook、企业微信应用凭据、客户资料、身份证件及签名文件均不得提交到 GitHub。

## 当前能力

- 支持上传文档和补充案件说明。
- 自动提取公司、董事和股东资料。
- 检查资料缺失、持股比例、信息冲突及人工核对项。
- 清理模型思考内容，输出可直接解析的 JSON。
- 将审核摘要以 Markdown 消息推送到企业微信群。
- 已使用脱敏示例完成端到端测试。

当前企业微信群机器人 Webhook 仅支持 Dify 向企业微信发送消息，不支持接收用户消息。

要实现“企业微信输入消息 -> Dify 工作流 -> 企业微信回复”，还需要企业微信自建应用的回调服务，以及以下配置：

- `WECOM_CORP_ID`
- `WECOM_AGENT_ID`
- `WECOM_APP_SECRET`
- `WECOM_CALLBACK_TOKEN`
- `WECOM_ENCODING_AES_KEY`
- 可被企业微信访问的公网 HTTPS 回调地址

## 工作流结构

```mermaid
flowchart LR
    A[上传资料和案件说明] --> B[提取文档内容]
    B --> C[合并案件资料]
    C --> D[qwen3.7-max 审核]
    D --> E[清洗并校验 JSON]
    E --> F[返回结构化结果]
    E --> G[企业微信 Markdown 通知]
```

## 审核内容

工作流主要检查以下内容：

- 公司中英文名称、注册资本、经营范围和注册地址。
- 董事及股东的身份信息、联系方式、角色和持股比例。
- 身份证、护照、地址证明、签名等材料是否齐全。
- 股东持股比例合计是否为 100%。
- 不同资料之间是否存在姓名、地址、证件号码等冲突。
- 无法由文本判断的图片清晰度、水印和证件完整性是否需要人工复核。

## 输出示例

以下内容为虚构数据，仅用于说明字段结构：

```json
{
  "status": "需要补件",
  "company": {
    "chinese_name": "示例有限公司",
    "english_name": "Example Limited"
  },
  "people": [],
  "received_materials": [
    "公司中英文名称"
  ],
  "missing_materials": [
    "董事签名"
  ],
  "conflicts": [],
  "manual_checks": [
    "人工检查证件图片是否清晰、完整、无水印"
  ],
  "customer_message": "资料已收到，请补充董事签名。"
}
```

## 本地配置

推荐版本：

- Dify `1.4.x`
- Docker Desktop
- 通义模型插件
- 模型 `qwen3.7-max`

所有凭据应保存在 Dify 的模型凭据或 Secret 环境变量中，不要写入工作流说明、脚本或 Git 文件。

| 配置项 | 用途 | 保存位置 |
| --- | --- | --- |
| `DASHSCOPE_API_KEY` | 调用通义模型 | Dify 模型供应商凭据 |
| `WECOM_WEBHOOK` | 向企业微信群推送结果 | Dify Secret 环境变量 |
| `DIFY_APP_API_KEY` | 从外部调用工作流 | 调用方的 Secret 环境变量 |
| `DIFY_BASE_URL` | Dify API 地址 | 本地环境变量，例如 `http://localhost` |

脱敏配置示例：

```dotenv
DIFY_BASE_URL=http://localhost
DIFY_APP_API_KEY=app-REPLACE_ME
DASHSCOPE_API_KEY=sk-REPLACE_ME
WECOM_WEBHOOK=https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=REPLACE_ME
```

## API 调用流程

外部系统调用工作流时需要先上传文件，再把文件 ID 传给工作流。以下示例只展示请求结构，不包含真实凭据：

```text
POST /v1/files/upload
Authorization: Bearer ${DIFY_APP_API_KEY}

POST /v1/workflows/run
Authorization: Bearer ${DIFY_APP_API_KEY}
Content-Type: application/json
```

工作流输入：

- `attachments`：Dify 已上传文件列表。
- `case_notes`：图片说明、客户补充信息或纯文本资料。

工作流输出：

- `review_result`：结构化审核 JSON。
- `wecom_status_code`：企业微信接口 HTTP 状态。
- `wecom_response`：企业微信接口业务响应。

企业微信推送成功时通常返回：

```json
{
  "errcode": 0,
  "errmsg": "ok"
}
```

## 隐私与安全

提交前必须确认：

- 不包含真实姓名、身份证号码、电话号码和家庭住址。
- 不包含身份证、护照、签名或地址证明图片。
- 不包含 Dify API Key、通义 API Key 或企业微信 Webhook。
- 不包含 Dify 应用 ID、工作流运行 ID、租户 ID和数据库记录。
- Dify 导出的 DSL 已检查并删除凭据、内部地址和客户数据。
- 示例内容全部为虚构或不可逆脱敏数据。

如果凭据曾经被提交到 Git 历史，仅删除文件不够；应立即在对应平台轮换凭据，并使用 Git 历史清理工具删除旧记录。

## GitHub 上传

本目录包含不应公开的原始业务资料，因此 `.gitignore` 使用默认拒绝策略，只允许提交项目说明文件。首次上传前执行：

```powershell
git init
git add README.md .gitignore
git status
git commit -m "docs: add sanitized project overview"
```

务必检查 `git status`，确认暂存区中只有准备公开的文件，再添加远程仓库并推送。

