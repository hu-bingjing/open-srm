FROM public.ecr.aws/docker/library/node:26.15.0-alpine@sha256:86e5f875d14818ce8131f24a3e8936c20694140045b8f03b645e60534852424e AS build
WORKDIR /workspace
COPY package.json package-lock.json .
RUN npm ci --ignore-scripts --no-fund
COPY index.html tsconfig.json vite.config.ts .
COPY src src
RUN npm run build
FROM public.ecr.aws/nginx/nginx-unprivileged:1.30-alpine@sha256:c3fc8fa482be50ef709c6438eb1bc98d50dbfe5a9b48be90711b8814f4dfd701
USER root
RUN apk add --no-cache zlib=1.4-r0
COPY --from=build /workspace/dist /usr/share/nginx/html
USER 101:101
EXPOSE 8080 8443
ENTRYPOINT ["nginx", "-g", "daemon off;"]
