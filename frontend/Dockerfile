# Étape 1 : build de l'application Vite/React
FROM docker.io/library/node:22-alpine AS build

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci 2>/dev/null || npm install

COPY index.html vite.config.* ./
COPY src ./src

RUN npm run build

# Étape 2 : serveur statique Nginx non-root (port 8080)
FROM docker.io/nginxinc/nginx-unprivileged:alpine AS runtime

COPY --chown=101:101 nginx.conf /etc/nginx/conf.d/default.conf
COPY --chown=101:101 --from=build /app/dist /usr/share/nginx/html

USER 101

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]