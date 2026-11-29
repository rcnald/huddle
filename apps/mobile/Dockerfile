FROM node:26-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
COPY apps/api/package.json ./apps/api/package.json
COPY apps/mobile/package.json ./apps/mobile/package.json
RUN npm ci --workspace=@huddle/mobile --include-workspace-root=false
COPY apps/mobile ./apps/mobile
RUN npm exec --workspace=@huddle/mobile -- expo export --platform web

FROM nginx:alpine
COPY apps/mobile/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/apps/mobile/dist /usr/share/nginx/html
EXPOSE 80
