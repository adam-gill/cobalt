# syntax=docker/dockerfile:1

# docker build -f web/Dockerfile -t cobalt-web --build-arg WEB_DEFAULT_API=http://localhost:9000 .

FROM node:24-alpine AS builder

WORKDIR /app

RUN npm install -g pnpm

# Copy monorepo into container
COPY . .

# Install all deps for monorepo
RUN pnpm install --frozen-lockfile

# WEB_DEFAULT_API is baked in at build time via SvelteKit's $env/static/public
ARG WEB_DEFAULT_API
ENV WEB_DEFAULT_API=$WEB_DEFAULT_API

RUN pnpm --filter @imput/cobalt-web run build


FROM caddy:alpine

WORKDIR /usr/share/caddy
COPY --from=builder /app/web/build .

COPY web/Caddyfile /etc/caddy/Caddyfile

EXPOSE 80

# caddy:alpine default entrypoint/cmd: caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
