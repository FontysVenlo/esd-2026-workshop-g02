FROM node:22-alpine AS frontend
WORKDIR /build
COPY src/workshop/package.json src/workshop/pnpm-lock.yaml src/workshop/pnpm-workspace.yaml ./
RUN corepack enable && corepack prepare pnpm@11.25.0 --activate
RUN pnpm install --frozen-lockfile --ignore-scripts
COPY src/workshop/build.mjs ./
COPY src/workshop/src/ ./src/
COPY src/workshop/content/ ./content/
COPY src/workshop/public/ ./public/
RUN node build.mjs

FROM node:22-alpine
WORKDIR /app/src/workshop
COPY src/workshop/services/ ./services/
COPY --from=frontend /build/build/ ./build/
COPY src/workshop/src/shared/ ./src/shared/
COPY src/workshop/content/ ./content/
COPY docs/ /app/docs/
USER node

CMD ["node", "services/storefront.mjs"]
