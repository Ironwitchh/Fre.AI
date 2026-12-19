# Configuration reference

FreAI has no `.env` file. Configuration is split across `docker-compose.yml`, `nginx.conf` and the in-browser **API** tab.

## docker-compose.yml

### `engine`

| Key | Default | Notes |
|---|---|---|
| `image` | `localai/localai:latest-aio-cpu` | CPU "all-in-one" image with starter models. For NVIDIA GPUs use `localai/localai:latest-aio-gpu-nvidia-cuda-12`. |
| `container_name` | `freai-engine` | Also the hostname used by nginx's `proxy_pass` is the service name `engine`. |
| `volumes` | `./models:/models` | Persists downloaded models on the host. |
| `environment` | `MODELS_PATH=/models` | The only environment variable the compose file sets. LocalAI supports many more variables, see its documentation, and add them under `environment:` if needed. |
| `restart` | `unless-stopped` | |
| GPU block (optional) | not present | See the README for the `deploy.resources.reservations.devices` snippet. |

### `app`

| Key | Default | Notes |
|---|---|---|
| `image` | `nginx:alpine` | |
| `container_name` | `freai-app` | |
| `ports` | `8080:80` | Change the host side to move the UI to another port. |
| `volumes` | `./web:/usr/share/nginx/html:ro`, `./nginx.conf:/etc/nginx/conf.d/default.conf:ro` | Edits to `web/` show up on refresh. Edits to `nginx.conf` need `docker compose restart app`. |
| `depends_on` | `engine` | |
| `restart` | `unless-stopped` | |

## nginx.conf

| Directive | Value |
|---|---|
| `listen` | `80` |
| `client_max_body_size` | `50m` |
| `location /` | `root /usr/share/nginx/html; try_files $uri /index.html;` |
| `location /api/` | `proxy_pass http://engine:8080/;` with `proxy_read_timeout 1800s;` and `proxy_buffering off;` |

## Browser settings (API tab)

Saved as JSON in `localStorage` under the key `freai`: `{"prov": "...", "base": "...", "key": "..."}`. To reset, choose **FreAI Local** and save, or clear the site's storage.

| Provider value | Label | Default base URL | Chat | Image | Audio | Video |
|---|---|---|---|---|---|---|
| `local` | FreAI Local | `/api/v1` | local | local | local | local |
| `openai` | OpenAI | `https://api.openai.com/v1` | yes | yes | yes | local |
| `openrouter` | OpenRouter | `https://openrouter.ai/api/v1` | yes | local | local | local |
| `anthropic` | Anthropic Claude | `https://api.anthropic.com/v1` | yes | local | local | local |
| `groq` | Groq | `https://api.groq.com/openai/v1` | yes | local | local | local |
| `deepseek` | DeepSeek | `https://api.deepseek.com/v1` | yes | local | local | local |
| `custom` | Other (OpenAI-compatible) | empty | yes | yes | yes | local |

Authentication headers:

- Anthropic: `x-api-key`, `anthropic-version: 2023-06-01`, `anthropic-dangerous-direct-browser-access: true`.
- Others: `Authorization: Bearer <key>`. The local engine receives no key.

The status line after saving reads `<provider> · N models` (plus `+ local` if the local engine also answered). For the local provider it reads `local engine online · N models`, or `engine not ready` while waiting.

## Environment variables

The repository itself reads no environment variables. The only one set is `MODELS_PATH=/models` for the LocalAI container.
