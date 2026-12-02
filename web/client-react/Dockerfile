# Stage 1: Build React application
FROM node:24-bookworm AS build

WORKDIR /usr/src/app

COPY package*.json ./

RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .

RUN npm run build

# Stage 2: Serve with Nginx
FROM nginxinc/nginx-unprivileged:1.25-alpine-perl

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /usr/src/app/dist /usr/share/nginx/html

EXPOSE 8080
