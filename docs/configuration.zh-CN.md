# Knowhere Self-Hosted 配置参考

[English](configuration.md) | 中文

本文档记录启动服务以外的可选配置。普通本地部署需要 README 中的 `MINERU_API_KEYS`、`VERCEL_KEY`，以及 `DS_KEY` 或 `ALI_API_KEYS`。只有打开 agent 检索且模式为 Cursor 时，才需要 `CURSOR_API_KEY`。

Docker Compose 会先读取 `.env.defaults`，再读取 `.env`。`.env.defaults` 是内置默认值参考；实际部署时请新建一个小的 `.env`，只写需要覆盖的值，不要把真实密钥提交到 Git。

## 基础访问地址和镜像

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `DASHBOARD_PUBLIC_URL` | 用户浏览器访问 Dashboard 的公开地址，也用于登录、注册和回调校验。 | `http://localhost:3000`、`https://knowhere.example.com` |
| `DASHBOARD_HOST_BIND` | Dashboard 端口绑定的宿主机网卡地址。默认只绑定本机；只有需要从宿主机外部直连 Dashboard 时才使用 `0.0.0.0`。 | `127.0.0.1`、`0.0.0.0` |
| `DASHBOARD_HOST_PORT` | Dashboard 映射到宿主机的端口。 | `3000`、`8080` |
| `API_HOST_BIND` | API 端口绑定的宿主机网卡地址。默认只绑定本机；只有需要从宿主机外部直连 API 时才使用 `0.0.0.0`。 | `127.0.0.1`、`0.0.0.0` |
| `API_HOST_PORT` | API 映射到宿主机的端口。 | `5005` |
| `POSTGRES_HOST_BIND` | PostgreSQL 端口绑定的宿主机网卡地址。除非外部数据库客户端必须直连，否则保持默认值。 | `127.0.0.1`、`0.0.0.0` |
| `POSTGRES_HOST_PORT` | PostgreSQL 映射到宿主机的端口。 | `5432` |
| `REDIS_HOST_BIND` | Redis 端口绑定的宿主机网卡地址。除非外部 Redis 客户端必须直连，否则保持默认值。 | `127.0.0.1`、`0.0.0.0` |
| `REDIS_HOST_PORT` | Redis 映射到宿主机的端口。 | `6379` |
| `LOCALSTACK_HOST_BIND` | LocalStack 端口绑定的宿主机网卡地址。除非外部 S3 兼容工具必须直连，否则保持默认值。 | `127.0.0.1`、`0.0.0.0` |
| `LOCALSTACK_HOST_PORT` | LocalStack S3 兼容存储映射到宿主机的端口。 | `4566` |
| `KNOWHERE_IMAGE` | Knowhere 自托管镜像。 | `ghcr.io/ontos-ai/knowhere:latest` |

国内网络可使用阿里云镜像：

```bash
KNOWHERE_IMAGE=knowhere-registry.cn-shenzhen.cr.aliyuncs.com/knowhere/knowhere:latest
```

## 必填外部服务

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `MINERU_API_KEYS` | MinerU API Key 池，用于 PDF 解析。支持 JSON 数组、逗号分隔或换行分隔，条目也可写成 `token_id=api_key`。 | `mineru-key-1,mineru-key-2` |
| `DS_KEY` | DeepSeek API Key。使用 DeepSeek 作为文本模型时填写。 | `sk-...` |
| `ALI_API_KEYS` | 阿里云百炼 DashScope API Key 池。使用 Qwen 模型时填写，格式同 `MINERU_API_KEYS`。 | `sk-...` |
| `VERCEL_KEY` | 页图和查询 embedding 使用的 Vercel AI Gateway Key。 | `vck_...` |

`MINERU_API_KEYS` 和 `ALI_API_KEYS` 支持多个 Key 是为了组成 Key 池，在单个 Key 触发额度或限流时可以轮换使用其他 Key。只有一个 Key 也可以正常运行。

Key 请从各服务商官网获取：

- [MinerU](https://mineru.net/)
- [DeepSeek](https://platform.deepseek.com/)
- [阿里云百炼 DashScope](https://bailian.console.aliyun.com/)

## AI 模型和供应商

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `DS_URL` | DeepSeek OpenAI-compatible base URL。 | `https://api.deepseek.com/v1` |
| `ALI_URL` | DashScope OpenAI-compatible base URL。 | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `GPT_API_KEY` | OpenAI 或其他兼容服务的 Key。当前默认 URL 路由仍以模型名判断，使用前请确认镜像支持对应 provider。 | `sk-...` |
| `CURSOR_API_KEY` | Cursor API Key。仅在打开 agent 检索且 `AGENT_EXPLORE_HARNESS=cursor_sdk` 时需要。 | `key_...` |
| `GLM_API_KEY` | 智谱 GLM API Key。 | `...` |
| `GLM_URL` | 智谱 GLM base URL。 | `https://open.bigmodel.cn/api/paas/v4` |
| `ARK_API_KEY` | 火山方舟 API Key。 | `...` |
| `ARK_URL` | 火山方舟 chat completions URL。 | `https://ark.cn-beijing.volces.com/api/v3/chat/completions` |
| `VERCEL_KEY` | 页图和查询 embedding 使用的 Vercel AI Gateway Key。 | `vck_...` |
| `NORMOL_MODEL` | 主要文本、表格理解和摘要模型。 | `deepseek-flash`、`qwen-plus` |
| `HIERARCHY_LLM_MODEL` | 文档标题层级、目录识别模型；为空时回退到 `NORMOL_MODEL`。 | `deepseek-flash`、`qwen-plus` |
| `IMAGE_MODEL` | 图片摘要、图集和 OCR 相关的默认视觉模型。 | `deepseek-flash` |
| `SPEECH_MODEL` | 音视频转写使用的 DashScope Fun-ASR 模型。需要 `ALI_API_KEYS`，Worker 镜像需包含 `ffmpeg`。 | `fun-asr` |
| `EMBEDDING_MODEL` | 页图和查询 embedding 模型。走 `VERCEL_KEY`。 | `google/gemini-embedding-2` |
| `EMBEDDING_DIM` | embedding 向量维度，必须和 embedding 模型一致。 | `3072` |
| `OPENAI_CLIENT_TIMEOUT` | OpenAI-compatible 客户端超时时间，单位秒。 | `300` |
| `LLM_MOCK_ENABLED` | 是否用 mock 响应短路 LLM 调用，主要用于测试。 | `false` |
| `HEADING_LLM_MAX_CONCURRENT` | 标题识别并发 LLM 调用上限。 | `8` |
| `SUMMARY_LLM_MAX_CONCURRENT` | 摘要、图片、表格 LLM 调用并发上限。 | `8` |
| `ALI_TOKEN_RPM_LIMIT` | 每个 DashScope Key 的每分钟请求上限。 | `300` |
| `ALI_TOKEN_DAILY_LIMIT` | 每个 DashScope Key 的每日请求上限。 | `10000` |
| `ALI_TOKEN_COOLDOWN_SECONDS` | DashScope Key 触发 429 后冷却秒数。 | `60` |
| `ALI_INLINE_MAX_RETRIES` | DashScope token 轮换重试次数。 | `3` |
| `ALI_SDK_MAX_RETRIES` | 单个 DashScope token 内部 SDK 重试次数。 | `3` |

DeepSeek 示例：

```bash
DS_KEY=your-deepseek-api-key
VERCEL_KEY=your-vercel-ai-gateway-key
NORMOL_MODEL=deepseek-flash
HIERARCHY_LLM_MODEL=deepseek-flash
IMAGE_MODEL=deepseek-flash
```

阿里云百炼示例：

```bash
ALI_API_KEYS=your-dashscope-api-key
VERCEL_KEY=your-vercel-ai-gateway-key
NORMOL_MODEL=deepseek-flash
HIERARCHY_LLM_MODEL=deepseek-flash
IMAGE_MODEL=deepseek-flash
```

## MinerU 和可选解析服务

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `MINERU_URL` | MinerU API base URL。 | `https://mineru.net/api/v4` |
| `MINERU_UPLOAD_MODE_ENABLED` | 使用 MinerU 直传模式，不使用可复用 S3 URL。自托管默认设为 `true`，因为本地存储 URL 通常只在 compose 网络内可访问。 | `true` |
| `MINERU_TOKEN_RPM_LIMIT` | 每个 MinerU Key 的每分钟请求上限。 | `300` |
| `MINERU_TOKEN_DAILY_LIMIT` | 每个 MinerU Key 的每日请求上限。 | `10000` |
| `MINERU_TOKEN_COOLDOWN_SECONDS` | MinerU Key 触发限流后的冷却秒数。 | `60` |
| `MINERU_API_TIMEOUT` | MinerU API 请求超时，单位秒。 | `60` |
| `MINERU_UPLOAD_CONNECT_TIMEOUT` | MinerU 文件上传连接超时，单位秒。 | `10` |
| `MINERU_UPLOAD_READ_TIMEOUT` | MinerU 文件上传读取超时，单位秒。 | `600` |
| `MINERU_RATE_LIMIT_MAX_RETRY_AFTER` | MinerU 429 retry-after 最大等待秒数。 | `60` |
| `MINERU_POOL_MAXSIZE` | MinerU HTTP 连接池大小。 | `50` |
| `MINERU_UPLOAD_RETRY_TOTAL` | MinerU 上传瞬时失败重试次数。 | `3` |
| `MINERU_UPLOAD_RETRY_BACKOFF_FACTOR` | MinerU 上传重试退避系数。 | `2` |
| `MINERU_URL_MODE_PRESIGN_EXPIRY` | MinerU URL 模式下预签名 URL 有效期，单位秒。 | `3600` |
| `ILOVEAPI_PUBLIC_KEY` | iLoveAPI public key，用于 PPTX 转 PDF。 | `project_public_key` |
| `ILOVEAPI_SECRET_KEY` | iLoveAPI secret key。 | `project_secret_key` |
| `ILOVEAPI_KEYS` | iLoveAPI 项目池，JSON 数组，每项包含 `public_key` 和 `secret_key`。 | `[{"public_key":"...","secret_key":"..."}]` |
| `ILOVEAPI_BASE_URL` | iLoveAPI base URL。 | `https://api.ilovepdf.com/v1` |
| `ILOVEAPI_TIMEOUT` | iLoveAPI 请求超时，单位秒。 | `120` |
| `ILOVEAPI_TOKEN_RPM_LIMIT` | 每个 iLoveAPI 项目的分钟请求上限。 | `25` |
| `ILOVEAPI_TOKEN_DAILY_LIMIT` | 每个 iLoveAPI 项目的每日文件上限。 | `250` |
| `ILOVEAPI_MAX_CONCURRENT` | iLoveAPI 并发转换上限。 | `5` |

## Dashboard、认证和品牌

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | Dashboard 公开地址；未设置时由 `DASHBOARD_PUBLIC_URL` 派生。 | `https://knowhere.example.com` |
| `BETTER_AUTH_URL` | Better Auth 回调和可信来源地址；未设置时由 `NEXT_PUBLIC_APP_URL` 派生。 | `https://knowhere.example.com` |
| `NEXT_PUBLIC_API_URL` | Dashboard 代理到 API 的 base URL。单容器默认用本机 API。 | `http://127.0.0.1:5005/api` |
| `NEXT_PUBLIC_AUTH_BASE_URL` | Better Auth 路由前缀。 | `/api/auth` |
| `PASSWORD_LOGIN_ENABLED` | 是否在登录页显示密码登录入口。自托管默认开启。 | `true` |
| `BETTER_AUTH_SECRET` | Better Auth 密钥；未设置时首次启动自动生成并保存到 volume。 | `a-random-secret-at-least-32-chars` |
| `SECRET_KEY` | API JWT 密钥；未设置时首次启动自动生成并保存到 volume。 | `a-random-secret` |
| `USERS_VERIFY_TOKEN_SECRET` | 邮箱验证 token 密钥；未设置时自动生成。 | `a-random-secret` |
| `USERS_RESET_PASSWORD_TOKEN_SECRET` | 重置密码 token 密钥；未设置时自动生成。 | `a-random-secret` |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub OAuth 登录。 | `...` |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth 登录。 | `...` |
| `APPLE_CLIENT_ID` / `APPLE_CLIENT_SECRET` | 预留 Apple OAuth 配置。 | `...` |
| `RESEND_API_KEY` | Resend 邮件服务 Key，用于 magic link 和重置密码邮件。 | `re_...` |
| `RESEND_FROM` | Dashboard 认证邮件发件人。 | `Knowhere <noreply@example.com>` |
| `RESEND_FROM_EMAIL` | API 邮件发件邮箱。 | `noreply@example.com` |
| `RESEND_FROM_NAME` | API 邮件发件名称。 | `Knowhere` |
| `RESEND_MAX_RETRIES` | API 发送 Resend 邮件的最大重试次数。 | `3` |
| `RESEND_RETRY_DELAY` | API 发送 Resend 邮件的重试间隔，单位秒。 | `1.0` |
| `COMPANY_NAME` | Dashboard 运行时品牌名称。 | `Knowhere AI` |
| `SIMPLE_COMPANY_NAME` | Dashboard 运行时品牌简称。 | `Knowhere` |
| `ICP_NUMBER` | ICP 备案号，填写后页脚显示。 | `沪ICP备...号` |
| `ICP_URL` | ICP 备案链接。 | `https://beian.miit.gov.cn/` |
| `DEV_EXTERNAL_API_AUTHORIZATION` | Dashboard 开发环境转发 API 请求时使用的固定 `Authorization` 头。生产环境不要设置。 | `Bearer dev-token` |

## 数据库

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | 内置 PostgreSQL 的 root 密码。 | `root123` |
| `API_DATABASE_URL` | API 和 Worker 使用的 PostgreSQL async URL，其角色不能有 `SUPERUSER` 或 `BYPASSRLS`。使用内置 PostgreSQL 时，启动会自动创建并使用 `knowhere_runtime` 角色，不要设置。 | `postgresql+asyncpg://knowhere_runtime:password@db.example.com:5432/Knowhere` |
| `MIGRATION_DATABASE_URL` | 仅在启动时执行 API 数据库迁移使用的 PostgreSQL async URL。设置了 `API_DATABASE_URL` 时必填；内置 PostgreSQL 默认用 `root`。 | `postgresql+asyncpg://knowhere_owner:password@db.example.com:5432/Knowhere` |
| `DASHBOARD_DATABASE_URL` | Dashboard 使用的 PostgreSQL URL；默认由内置 PostgreSQL 配置派生。 | `postgresql://root:root123@postgres:5432/Knowhere` |
| `DATABASE_URL` | 上游 API/Dashboard 开发模式使用；自托管通常不用直接设置。 | `postgresql+asyncpg://...` |
| `DB_SSL_MODE` | PostgreSQL SSL 模式。 | `disable`、`require`、`verify-full` |
| `DB_SSL_CERT` | PostgreSQL 客户端证书路径。 | `/path/to/client-cert.pem` |
| `DB_SSL_KEY` | PostgreSQL 客户端私钥路径。 | `/path/to/client-key.pem` |
| `DB_SSL_ROOT_CERT` | PostgreSQL CA 证书路径。 | `/path/to/ca.pem` |
| `UNSAFE_DB_SSL_ENABLED` | Dashboard 数据库 SSL 开关，供部署环境兼容使用。 | `true` |
| `DB_POOL_SIZE` | API 数据库连接池大小。 | `20` |
| `DB_MAX_OVERFLOW` | API 数据库连接池最大溢出连接数。 | `30` |
| `DB_POOL_RECYCLE` | 数据库连接回收间隔，单位秒。 | `1800` |
| `DB_POOL_TIMEOUT` | 数据库连接获取超时，单位秒。 | `30` |
| `DB_SYNC_POOL_SIZE` | Worker 同步数据库连接池大小。 | `5` |
| `DB_SYNC_MAX_OVERFLOW` | Worker 同步数据库连接池最大溢出连接数。 | `5` |
| `DB_USE_NULL_POOL` | 是否禁用 API async SQLAlchemy 连接池。 | `false` |

### 数据库角色

API 和 Worker 依赖行级安全，角色带有 `SUPERUSER` 或 `BYPASSRLS` 时会拒绝启动。数据库迁移则需要拥有表结构的角色。

使用内置 PostgreSQL 时不需要任何设置。每次启动先用 `root` 执行迁移，再创建或更新 `knowhere_runtime` 并授予所有表的访问权限。它的密码只生成一次，保存在 `SELF_HOSTED_SECRETS_PATH`。已有的部署在换用新镜像后第一次启动时自动切换。

使用自己的 PostgreSQL 时，数据库需要 `vector` 扩展（pgvector）。请用管理员创建运行角色，用表结构的拥有者执行授权，再设置两个 URL：

```sql
CREATE ROLE knowhere_runtime LOGIN PASSWORD 'choose-a-password'
  NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT NOBYPASSRLS;
GRANT CONNECT ON DATABASE "Knowhere" TO knowhere_runtime;
GRANT USAGE ON SCHEMA public TO knowhere_runtime;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO knowhere_runtime;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO knowhere_runtime;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO knowhere_runtime;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT USAGE, SELECT ON SEQUENCES TO knowhere_runtime;
```

```dotenv
MIGRATION_DATABASE_URL=postgresql+asyncpg://knowhere_owner:password@db.example.com:5432/Knowhere
API_DATABASE_URL=postgresql+asyncpg://knowhere_runtime:choose-a-password@db.example.com:5432/Knowhere
```

如果设置了 `API_DATABASE_URL` 却没有设置 `MIGRATION_DATABASE_URL`，启动会报错停止。以前一个 URL 同时承担两种用途，升级时把原来的 `API_DATABASE_URL` 填到 `MIGRATION_DATABASE_URL` 即可。

## Redis、Celery 和 Worker

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `REDIS_HOST` | Redis 主机。 | `redis` |
| `REDIS_PORT` | Redis 端口。 | `6379` |
| `REDIS_PASSWORD` | Redis 密码。 | `` |
| `REDIS_DATABASE` | Redis database index。 | `0` |
| `REDIS_SSL` | 是否使用 rediss/TLS。 | `false` |
| `REDIS_MAX_CONNECTIONS` | API Redis 连接池最大连接数。 | `20` |
| `REDIS_RETRY_ON_TIMEOUT` | Redis timeout 时是否重试。 | `true` |
| `REDIS_SOCKET_TIMEOUT` | Redis socket 超时，单位秒。 | `5.0` |
| `REDIS_SOCKET_CONNECT_TIMEOUT` | Redis 连接超时，单位秒。 | `5.0` |
| `REDIS_MAX_RETRIES` | Redis 最大重试次数。 | `3` |
| `REDIS_RETRY_DELAY` | Redis 重试间隔，单位秒。 | `1.0` |
| `REDIS_KEY_PREFIX` | Redis key 前缀。 | `knowhere-api` |
| `REDIS_DEFAULT_TTL` | Redis 默认 TTL，单位秒。 | `86400` |
| `REDIS_SYNC_MAX_CONNECTIONS` | Worker 同步 Redis 连接池最大连接数。 | `50` |
| `REDIS_SYNC_POOL_TIMEOUT` | Worker 同步 Redis 连接池等待超时，单位秒。 | `5` |
| `CELERY_REDIS_URL` | Celery broker/result backend/RedBeat Redis URL；默认由 `REDIS_*` 派生。 | `redis://redis:6379/0` |
| `BROKER_POOL_LIMIT` | Celery broker 连接池上限。 | `10` |
| `WORKER_CONCURRENCY` | Worker gevent 并发数。 | `50` |
| `KB_TASK_MAX_RETRIES` | 知识库任务最大重试次数。 | `2` |
| `KB_TASK_RETRY_COUNTDOWN` | 知识库任务重试间隔，单位秒。 | `120` |
| `PYMUPDF_MAX_CONCURRENT` | 单个 Pod 内 PyMuPDF 子进程并发上限。 | `2` |
| `WORKER_HEARTBEAT_FILE` | Worker heartbeat 文件路径。 | `/tmp/knowhere-worker-heartbeat.json` |
| `WORKER_HEARTBEAT_INTERVAL_SECONDS` | Worker heartbeat 写入间隔。 | `5` |
| `WORKER_HEARTBEAT_STALE_AFTER_SECONDS` | Worker heartbeat 判定过期时间。 | `45` |

## 本地 S3 兼容存储

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `S3_TYPE` | 存储后端类型。 | `s3`、`oss`、`minio` |
| `S3_BUCKET_NAME` | 默认上传 bucket。 | `knowhere-uploads` |
| `S3_UPLOADS_BUCKET` | 上传文件 bucket；未设置时由 `S3_BUCKET_NAME` 派生。 | `knowhere-uploads` |
| `S3_RESULTS_BUCKET` | 处理结果 bucket。 | `knowhere-results` |
| `S3_ACCESS_KEY_ID` | S3/OSS/MinIO access key。LocalStack 默认 `test`。 | `test` |
| `S3_SECRET_ACCESS_KEY` | S3/OSS/MinIO secret key。LocalStack 默认 `test`。 | `test` |
| `S3_ENDPOINT_URL` | S3 兼容服务 endpoint。 | `http://localhost.localstack.cloud:4566` |
| `S3_PRIVATE_DOMAIN` | 内部访问对象的 domain。 | `http://localhost.localstack.cloud:4566` |
| `S3_REGION` | S3 region。 | `us-west-1` |
| `S3_USE_SSL` | 是否用 SSL 连接存储服务。 | `false` |
| `S3_ADDRESSING_STYLE` | S3 地址风格。 | `path`、`virtual`、`auto` |
| `S3_TEMP_PATH` | S3 临时文件路径。 | `/tmp/knowhere` |
| `S3_WEBHOOK_AUTH_TOKEN` | S3 事件 webhook 鉴权 token。 | `change-me-storage-webhook-token` |
| `SNS_SIGNATURE_VERIFICATION` | 是否校验 SNS 签名。LocalStack 默认关闭。 | `false` |
| `OSS_ENDPOINT` | 阿里云 OSS endpoint；`S3_TYPE=oss` 时需要。 | `oss-cn-hangzhou.aliyuncs.com` |
| `OSS_EVENT_CALLBACK_KEY` | OSS 事件回调签名 key。 | `...` |
| `OSS_EVENT_VERIFY_SIGNATURE` | 是否校验 OSS 事件签名。 | `true` |
| `SELF_HOSTED_CREATE_STORAGE_BUCKETS` | 启动时自动创建 bucket。 | `true` |
| `SELF_HOSTED_CONFIGURE_STORAGE_EVENTS` | 启动时自动配置上传事件。 | `true` |
| `SELF_HOSTED_S3_EVENT_TOPIC_NAME` | LocalStack SNS topic 名称。 | `knowhere-s3-upload-events` |
| `SELF_HOSTED_S3_EVENT_WEBHOOK_URL` | S3 上传事件回调到 API 的 URL。 | `http://app:5005/v1/internal/s3-events` |
| `SELF_HOSTED_STORAGE_CORS_ALLOWED_ORIGINS` | Bucket CORS 允许来源，逗号分隔；为空时自动包含本地 Dashboard/API 地址。 | `https://knowhere.example.com` |
| `SELF_HOSTED_AWS_ENDPOINT_URL` | 自托管存储初始化脚本使用的 AWS endpoint；为空时使用 `S3_ENDPOINT_URL`。 | `http://localstack:4566` |

## 文件处理和检索

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `SUPPORTED_EXTENSIONS` | 允许上传的文件扩展名，逗号分隔。 | `.doc,.docx,.pdf,.txt,.xls,.xlsx,.csv,.tsv,.pptx,.jpg,.jpeg,.png,.gif,.webp,.bmp,.tif,.tiff,.heic,.heif,.md,.html,.htm,.mp3,.wav,.m4a,.aac,.flac,.ogg,.opus,.mp4,.mov,.webm,.mkv` |
| `MAX_FILE_SIZE` | 最大文件大小，单位字节。 | `104857600` |
| `MAX_MEDIA_FILE_SIZE` | 音视频最大文件大小，单位字节。默认与 `MAX_FILE_SIZE` 相同。 | `104857600` |
| `MEDIA_MAX_DURATION_FREE_SECONDS` | 免费用户和访客单个音视频文件的最长时长，单位秒。超出会在计费前被拒绝。 | `3600` |
| `MEDIA_MAX_DURATION_PAID_SECONDS` | 付费用户单个音视频文件的最长时长，单位秒。 | `7200` |
| `MAX_IMAGE_SIZE` | 最大图片大小，单位字节。 | `10485760` |
| `PDF_PROFILE_TOC_ENABLED` | 是否在文档画像阶段启用 PDF 目录抽取。 | `false` |
| `USERS_DATA_PATH` | API 和 Worker 共享用户数据目录，必须是绝对路径。 | `/data/users` |
| `TMP_PATH` | 应用临时目录。 | `/tmp/knowhere` |
| `FONT_PATH` | 字体文件路径。 | `/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf` |
| `CHROMEDRIVER_PATH` | ChromeDriver 路径。 | `/usr/bin/chromedriver` |
| `MIN_CONFIDENCE_THRESHOLD` | 解析置信度阈值。 | `0.05` |
| `HIGH_IOU_THRESHOLD` | 高 IoU 阈值。 | `0.9` |
| `PAGE_MEMORY_EMBED_CONCURRENCY` | 渐进式 M0 生成页图向量时的并发数。 | `10` |
| `DEFAULT_TOP_K` | 默认检索 top-k。 | `5` |
| `DEFAULT_BATCH_SIZE` | 默认批大小。 | `32` |
| `DEFAULT_EPOCHS` | 默认训练 epoch 数。 | `3` |
| `DEFAULT_THRESHOLD` | 默认阈值。 | `0.5` |
| `JOB_WAITING_EXPIRE_SECONDS` | Job 在 pending/waiting-file 状态的最大停留时间，也控制预签名 S3 URL 有效期。 | `7200` |
| `JOB_PROCESSING_EXPIRE_SECONDS` | Job 在 running/converting 状态的最大停留时间。 | `14400` |
| `KB_LAYOUT_LLM_COMPACT_INPUT` | 标题层级识别时是否压缩正文行以减少 prompt。 | `true` |
| `AGENT_EXPLORE_HARNESS` | `use_agentic` 打开时的 agent 模式。`cursor_sdk` 是 Cursor；`openai` 是自研，用 `DS_KEY` / `ALI_API_KEYS`。`use_agentic=false` 时忽略。无法识别的值回退到 `cursor_sdk`。 | `cursor_sdk`、`openai` |
| `AGENT_EXPLORE_CURSOR_MODEL` | Cursor 模式下的模型。自研模式和关掉 agent 时忽略。API 请求里的 `agent_explore_model` 会覆盖它。 | `composer-2.5` |
| `RETRIEVAL_POSTGRES_FTS_CANDIDATE_LIMIT` | classic BM25 的 Postgres FTS 预筛候选上限。仅 `use_agentic=false` 时使用。 | `2000` |
| `LOCAL_DEBUG` | 本地调试开关；部分解析流程会保存中间文件或跳过 Redis 状态写入。 | `0`、`1` |
| `KNOWHERE_HOME` | 旧版知识图谱和 MCP 自动注册使用的本地根目录。 | `~/.knowhere` |
| `KNOWHERE_API_KEY` | 自动注册 MCP server 时写入客户端配置的 Knowhere API Key。 | `kh_...` |

## 检索后端

Knowhere 的关键词检索支持两种后端。Knowhere 云服务使用 OpenSearch；自托管默认使用 PostgreSQL，OpenSearch 为可选项。

| | PostgreSQL（默认） | OpenSearch（可选） |
| --- | --- | --- |
| 额外服务 | 无 | 一个 OpenSearch 容器 |
| 额外内存 | 无 | 默认 1 GB 堆内存时约 2 GB |
| 原地替换文档（`replaces_document_id`） | 不支持 | 支持 |
| Knowhere 云服务是否使用 | 否 | 是 |

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `KNOWHERE_LEXICAL_BACKEND` | 关键词检索后端。 | `postgresql`、`opensearch` |
| `COMPOSE_PROFILES` | 设为 `opensearch` 时启动内置的 OpenSearch 容器。 | `opensearch` |
| `KNOWHERE_OPENSEARCH_URL` | API 和 Worker 访问 OpenSearch 的地址。 | `http://opensearch:9200` |
| `KNOWHERE_OPENSEARCH_ALLOW_INSECURE_HTTP` | 允许不带 TLS 和认证、以 `http://` 访问私有网络里的 OpenSearch。只有内置的 `http://opensearch:9200` 默认开启。外部 OpenSearch 应使用 `https://`，并配置 `KNOWHERE_OPENSEARCH_CA_FILE` 和登录凭据。 | `true`、`false` |
| `OPENSEARCH_HEAP_SIZE` | 内置 OpenSearch 容器的 Java 堆大小。容器内存建议约为它的两倍。 | `1g`、`4g` |

如需使用 OpenSearch，请在**首次启动之前**把下面两行都加入 `.env`：

```bash
COMPOSE_PROFILES=opensearch
KNOWHERE_LEXICAL_BACKEND=opensearch
```

在 Linux 主机上，OpenSearch 还要求 `vm.max_map_count` 不低于 `262144`：

```bash
sudo sysctl -w vm.max_map_count=262144
```

首次使用时，后端选择会记录到数据库。已有文档后再修改 `KNOWHERE_LEXICAL_BACKEND` 不会迁移这些文档，检索和索引都会报错，直到改回原来的值。目前还不支持把已有部署迁移到 OpenSearch。

内置 OpenSearch 没有开启身份验证，只能在 Compose 网络内访问。请不要对外开放它的端口。

## Webhook、QStash 和异步回调

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `WEBHOOK_SIGNING_SECRET` | 出站 webhook 签名密钥。 | `your-webhook-secret` |
| `WEBHOOK_MASTER_KEY` | Webhook secret 加密主密钥。 | `your-master-key` |
| `QSTASH_TOKEN` | Upstash QStash API token，用于异步 webhook 投递。 | `qstash_...` |
| `QSTASH_CALLBACK_BASE_URL` | QStash 回调的公开 API base URL。 | `https://api.example.com/api/v1` |
| `QSTASH_MAX_RETRIES` | QStash 最大投递重试次数。 | `5` |
| `QSTASH_CURRENT_SIGNING_KEY` | QStash 当前签名 key。 | `sig_...` |
| `QSTASH_NEXT_SIGNING_KEY` | QStash 下一签名 key，用于轮换。 | `sig_...` |

## 计费、额度和邮件模板

自托管默认关闭计费：`BILLING_ENABLED=false`。只有在 Stripe 和相关 API 端点都准备好时才开启。

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `BILLING_ENABLED` | 是否启用 Stripe/credits 计费。 | `false` |
| `STRIPE_SECRET_KEY` | Stripe secret key。 | `sk_live_...` |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key。 | `pk_live_...` |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook secret。 | `whsec_...` |
| `FREE_PLAN_INITIAL_CREDITS` | 新用户初始 credits。 | `5` |
| `FREE_PLAN_CREDITS` | Free plan 每月 credits。 | `100` |
| `PLUS_PLAN_CREDITS` | Plus plan 每月 credits。 | `1000` |
| `PRO_PLAN_CREDITS` | Pro plan 每月 credits。 | `10000` |
| `MICRO_DOLLARS_PER_PAGE` | 每页微美元成本，`1 USD = 1,000,000 micro dollars`。 | `1500` |
| `LOW_BALANCE_THRESHOLD` | 低余额阈值。 | `10000000` |
| `CREDITS_VALID_DAYS` | credits 有效天数。 | `365` |
| `PLUS_PLAN_PRICE` | Plus plan 价格，单位美分。 | `999` |
| `PRO_PLAN_PRICE` | Pro plan 价格，单位美分。 | `2999` |
| `FRONTEND_URL` | Stripe Checkout 成功/取消回调使用的前端地址。 | `https://knowhere.example.com` |
| `RESEND_TEMPLATE_WELCOME` | Resend 欢迎邮件模板 ID。 | `tmpl_...` |
| `RESEND_TEMPLATE_PURCHASE_CONFIRMATION` | Resend 购买确认模板 ID。 | `tmpl_...` |
| `RESEND_TEMPLATE_JOB_COMPLETION` | Resend Job 完成模板 ID。 | `tmpl_...` |
| `RESEND_TEMPLATE_JOB_FAILURE` | Resend Job 失败模板 ID。 | `tmpl_...` |
| `RESEND_TEMPLATE_WELCOME_ENABLED` | 是否启用欢迎邮件模板。 | `false` |
| `RESEND_TEMPLATE_PURCHASE_CONFIRMATION_ENABLED` | 是否启用购买确认邮件模板。 | `false` |
| `RESEND_TEMPLATE_JOB_COMPLETION_ENABLED` | 是否启用 Job 完成邮件模板。 | `false` |
| `RESEND_TEMPLATE_JOB_FAILURE_ENABLED` | 是否启用 Job 失败邮件模板。 | `false` |

## 限流和观测

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `RATE_LIMIT_ENABLED` | 是否启用 API 限流。自托管默认关闭。 | `false` |
| `RATE_LIMIT_WINDOW` | Redis 简单限流窗口，单位秒。 | `60` |
| `RATE_LIMIT_MAX_REQUESTS` | Redis 简单限流窗口内最大请求数。 | `1000` |
| `LOG_LEVEL` | 日志级别。 | `INFO`、`DEBUG` |
| `DEBUG` | API debug 模式。 | `false` |
| `LOGFIRE_TOKEN` | Logfire tracing token。 | `...` |
| `MOESIF_APPLICATION_ID` | Moesif application ID。 | `...` |
| `TELEMETRY_ENABLED` | 是否发送匿名自托管产品遥测。默认开启，可设置为 `false` 关闭。 | `true`、`false` |
| `GA_MEASUREMENT_ID` | Google Analytics measurement ID，格式如 `G-XXXXXXXXXX`。 | `G-ABC1234567` |

### 匿名产品遥测

自托管 API 实例默认会发送匿名产品遥测（`TELEMETRY_ENABLED=true`），用于了解开源/自托管采用情况、版本分布和基础集群健康。遥测使用保存在 `knowhere_secrets` Docker volume 中的随机安装 ID。遥测目标由 Knowhere 管理，不作为运维方需要配置的参数暴露。

**关闭遥测。** 在 `.env` 中设置以下变量并重启：

```bash
TELEMETRY_ENABLED=false
```

**隐私边界。** 事件仅限安装/版本/健康信号以及聚合软件指标。事件属性不得包含 prompt、模型回复、检索 query、文档名、文件名、用户 ID、邮箱、组织 ID、IP 地址、地理位置、Webhook URL、API Key、请求 body 或原始堆栈。文档类型与客户端名称仅使用允许列表枚举；自由文本元数据会在发送前被剥离。

**Schema。** 事件使用 `schema_version = 2026-07-telemetry-v2`。

**允许列表**

| 字段 | 允许值 |
| --- | --- |
| `document_type` | `pdf`、`docx`、`doc`、`xlsx`、`xls`、`pptx`、`ppt`、`csv`、`txt`、`md`、`html`、`image`、`other` |
| `created_by_client` | `cli`、`node-sdk`、`notebook`、`mcp`、`api`、`other` |
| `source_type`（通过计数体现） | `file`、`url`、`other` |

成功率字段在同一 24 小时窗口内按 `done / (done + failed)` 计算（排除非终态任务），并以 **0–1** 的浮点数上报。

**事件与属性**

| 事件 | 用途 | 主要属性 |
| --- | --- | --- |
| `oss_instance_started` | 实例启动 | 仅基础属性（`app_version`、`schema_version`、部署开关等） |
| `oss_instance_heartbeat` | 周期性存活探测 | `api_healthy`、`postgres_healthy`、`redis_healthy`、`uptime_bucket` |
| `oss_instance_shutdown` | 优雅关闭 | 基础属性 |
| `oss_usage_aggregate` | 核心用量 KPI | `jobs_created_24h`、`completed_jobs_24h` / `failed_jobs_24h`、`success_rate_24h`、`job_duration_p95_seconds_24h`、`pages_processed_24h`、`source_*_jobs_24h`、能力桶 |
| `oss_worker_aggregate` | 队列 / 积压 | pending/running/converting 计数、耗时均值 |
| `oss_retrieval_aggregate` | 检索量 | 次数、延迟、缓存命中、token（仅计数） |
| `oss_api_aggregate` | API 请求分布 | 状态码分段计数、延迟 avg/p95 |
| `oss_provider_aggregate` | Provider / Webhook 量 | token 与错误计数（不含模型 prompt） |
| `oss_document_type_aggregate` | 按文档类型 | `document_type`、任务/页数/成功率（永不包含文件名） |
| `oss_client_aggregate` | 按客户端 | `created_by_client`、创建/完成/失败任务数、`success_rate_24h` |

每个事件的基础属性包括 `app_version`、`app_env`、`environment`、`deployment_mode`、`service_name`、`schema_version`，以及 `billing_enabled`、`rate_limit_enabled` 等布尔部署开关。

## 运行时和自托管启动控制

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `ENVIRONMENT` | API 运行环境，允许 `development`、`staging`、`production`。 | `production` |
| `APP_ENV` | 部署环境标识，可为空或 `development`、`staging`、`production`。 | `production` |
| `APP_TITLE` | API 标题。 | `Knowhere API` |
| `APP_VERSION` | 镜像构建提供的应用版本；通常不要在 `.env` 中设置。 | 镜像提供 |
| `APP_DESCRIPTION` | API 描述。 | `Document ingestion, retrieval, and MCP backend` |
| `ALGORITHM` | JWT 签名算法。 | `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | API access token 有效期，单位分钟。 | `10080` |
| `API_STANDALONE_MODE_ENABLED` | API-only 模式。组合自托管应保持 `false`，由 Dashboard 初始化用户表。 | `false` |
| `NODE_ENV` | Dashboard Node 环境。 | `production` |
| `DASHBOARD_PORT` | 容器内部 Dashboard 端口。通常不要改。 | `3000` |
| `API_PORT` | 容器内部 API 端口。通常不要改。 | `5005` |
| `INTERNAL_DASHBOARD_ENDPOINT` | API 内部访问 Dashboard 的地址。 | `http://127.0.0.1:3000` |
| `SELF_HOSTED_SECRETS_PATH` | 自动生成密钥的保存目录。 | `/data/secrets` |
| `SELF_HOSTED_WAIT_ATTEMPTS` | 启动时等待依赖的最大尝试次数。 | `60` |
| `SELF_HOSTED_WAIT_DELAY_SECONDS` | 启动时等待依赖的重试间隔。 | `2` |
| `SELF_HOSTED_INIT_POSTGRES_EXTENSIONS` | 启动时自动创建 PostgreSQL 扩展。 | `true` |
| `HTTPS_PROXY` / `HTTP_PROXY` | Dashboard auth/email 等出站请求代理。 | `http://127.0.0.1:7890` |
| `SKIP_ENV_VALIDATION` | Dashboard 构建或特殊调试时跳过 env schema 校验。生产运行不要设置。 | `1` |

## 兼容字段

这些字段保留给旧代码路径或内部路径约定，通常不要修改。

| 变量 | 用途 | 示例值 |
| --- | --- | --- |
| `ALL_DF_COLS` | 旧版 dataframe 列定义。 | `content,path,type,length,keywords,summary,know_id,tokens,connectto,addtime,page_nums` |
| `DEFAULT_FOLDERS` | 旧版默认目录列表。 | `Supplementary_Files,Temporary_Files,templates,images,fragments` |
| `KB_TERM` | 旧版知识库数据目录名。 | `KB_DATA` |
| `KB_VEC_TERM` | 旧版知识库向量目录名。 | `KB_VECS` |
| `META_PATH` | 旧版 metadata 路径。 | `app/core/config/Meta_setting.csv` |
| `CONFIG_PATH` | 旧版 config 路径。 | `app/core/config/config.txt` |
| `PATH_IMAGE_PATTERN` | 旧版图片路径正则。 | `.*\.(png|jpe?g|gif)$` |
| `IMG_TBL_PATTERN` | 旧版图片/表格 markdown 正则。 | `\[(?:images|tables)/[^\]]+\]` |
| `SPLIT_CHAR` | 路径分隔符。 | `/` |

## 示例：公开域名部署

```bash
DASHBOARD_PUBLIC_URL=https://knowhere.example.com
MINERU_API_KEYS=your-mineru-api-key
DS_KEY=your-deepseek-api-key
```

修改后重启：

```bash
docker compose up -d
```
