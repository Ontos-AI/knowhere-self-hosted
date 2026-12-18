# Knowhere Self-Hosted

English | [中文](README.zh-CN.md)

Knowhere Self-Hosted packages Knowhere for self-hosted deployments. If you want to use the SaaS/API version, see [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere).

## Requirements

- Docker and Docker Compose.
- A MinerU API key for the initial parsing of PDF documents.
- LLM provider API key: DeepSeek or Alibaba Cloud Model Studio DashScope.

For now, our setup uses MinerU as the default PDF parser. If you customize the parsing pipeline, your own parser can also work as long as it produces Markdown (`.md`) files for Knowhere to process. If you'd like to contribute support for additional PDF parsers, feel free to submit a pull request.

## 1. Prepare API Keys

- [MinerU](https://mineru.net/)
- [DeepSeek](https://platform.deepseek.com/)
- [Alibaba Cloud Model Studio DashScope](https://bailian.console.aliyun.com/)
- A Vercel AI Gateway key for page-image embeddings
- [Cursor](https://cursor.com/docs/api) only if you use Cursor agent retrieval

## 2. Configure `.env`

Create a new `.env` file with only the values you need.

For DeepSeek:

```bash
MINERU_API_KEYS=your-mineru-api-key
DS_KEY=your-deepseek-api-key
VERCEL_KEY=your-vercel-ai-gateway-key
```

For Alibaba Cloud Model Studio DashScope:

```bash
MINERU_API_KEYS=your-mineru-api-key
ALI_API_KEYS=your-dashscope-api-key
VERCEL_KEY=your-vercel-ai-gateway-key
NORMOL_MODEL=deepseek-flash
HIERARCHY_LLM_MODEL=deepseek-flash
IMAGE_MODEL=deepseek-flash
```

`use_agentic` on the request turns agent retrieval on or off. When it is off (`false`), retrieval is classic map-unit BM25 and needs no extra key. When it is on (omit or `true`), pick one agent mode with `AGENT_EXPLORE_HARNESS`:

```bash
# Cursor agent mode
AGENT_EXPLORE_HARNESS=cursor_sdk
CURSOR_API_KEY=your-cursor-api-key

# Knowhere's own agent mode (uses DS_KEY / ALI_API_KEYS)
AGENT_EXPLORE_HARNESS=openai
```

`MINERU_API_KEYS` and `ALI_API_KEYS` support multiple keys separated by commas. Multiple keys are optional; they form a key pool so Knowhere can rotate requests across keys when one key reaches provider quota or rate limits.

```bash
MINERU_API_KEYS=mineru-key-1,mineru-key-2
ALI_API_KEYS=dashscope-key-1,dashscope-key-2
```

Keyword search runs on PostgreSQL by default and needs no extra service. The Knowhere cloud service uses OpenSearch, which you can also choose here before the first start. See [Search Backend](docs/configuration.md#search-backend).

For local access, no other settings are required. Host ports bind to `127.0.0.1` by default.

For external access through a local reverse proxy, keep the default binds and set `DASHBOARD_PUBLIC_URL` to the exact URL users open in their browser:

```bash
DASHBOARD_PUBLIC_URL=https://knowhere.example.com
```

If `DASHBOARD_PUBLIC_URL` does not match the browser URL, login or signup may fail.

If users need to connect directly to the host ports from another machine, also expose only the required public services:

```bash
DASHBOARD_HOST_BIND=0.0.0.0
API_HOST_BIND=0.0.0.0
```

If pulling the default image from GHCR is slow or unavailable, use the Aliyun Docker registry:

```bash
KNOWHERE_IMAGE=knowhere-registry.cn-shenzhen.cr.aliyuncs.com/knowhere/knowhere:latest
```

Self-hosted deployments send anonymous product telemetry by default
(`TELEMETRY_ENABLED=true`). It uses a random installation id and aggregate
metrics only — not prompts, filenames, user identity, or request bodies. To opt
out, set `TELEMETRY_ENABLED=false`. See
[Anonymous product telemetry](docs/configuration.md#anonymous-product-telemetry)
for the event catalog, privacy bounds, and property tables.

## 3. Start Knowhere

```bash
docker compose up -d
```

Open the Dashboard:

```text
http://localhost:3000/login
```

API health check:

```text
http://localhost:5005/health
```

## API Usage

Use an official SDK to call the API:

- Node.js SDK: [Ontos-AI/knowhere-node-sdk](https://github.com/Ontos-AI/knowhere-node-sdk)
- Python SDK: [Ontos-AI/knowhere-python-sdk](https://github.com/Ontos-AI/knowhere-python-sdk)

## Common Commands

Check service status:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f app
```

Stop the stack:

```bash
docker compose down
```

Update images and restart:

```bash
docker compose pull
docker compose up -d
```

Database data and uploaded files remain in Docker volumes after `docker compose down`.
If you set `API_DATABASE_URL` for your own PostgreSQL, read
[Database roles](docs/configuration.md#database-roles) before updating.

## More Configuration

There are more configurations like model choices, storage, webhooks, database, and Redis settings are documented in [docs/configuration.md](docs/configuration.md).
