# 个人网站部署指南（本仓库）

> 适用于当前项目（Vite + Vue3 静态站点）。

## 1) 本地构建

```bash
# 进入项目
cd /workspace/home

# 安装依赖
npm install

# 准备环境变量（首次）
cp .env.example .env

# 构建
npm run build
```

构建完成后，静态文件位于 `dist/`。

---

## 2) 服务器部署（推荐：Nginx）

将 `dist/` 目录整体上传到服务器，例如 `/var/www/home`。

Nginx 示例：

```nginx
server {
    listen 80;
    server_name your-domain.com;

    root /var/www/home;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

生效命令：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 3) Docker 部署（最省心）

```bash
# 在项目根目录
cd /workspace/home

# 构建镜像
docker build -t home .

# 启动容器
docker run -d --name home -p 12445:12445 home
```

访问：`http://<你的服务器IP>:12445`

也可使用 `docker compose`：

```bash
docker compose up -d --build
```

---

## 4) 快速公网托管（Vercel）

1. Fork 本仓库到你的 GitHub。
2. 在仓库中复制 `.env.example` 为 `.env`（或在 Vercel 环境变量中配置同名变量）。
3. 登录 Vercel 并导入该仓库。
4. 直接 Deploy。

---

## 5) 常见问题

- 页面空白：确认 `dist/` 是否完整上传。
- 刷新 404：Nginx 是否配置了 `try_files ... /index.html`。
- 天气不显示：检查 `.env` 里的 `VITE_WEATHER_KEY`。
- 音乐不显示：检查 `VITE_SONG_API / VITE_SONG_SERVER / VITE_SONG_TYPE / VITE_SONG_ID`。
