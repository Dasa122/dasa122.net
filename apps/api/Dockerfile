FROM oven/bun:1.4.4-alpine AS base
WORKDIR /app
ENV NODE_ENV=production

FROM base AS builder
COPY . .
RUN bun install --frozen-lockfile
RUN bun run build --filter=@dasa122/api
RUN rm -rf node_modules apps/*/node_modules packages/*/node_modules \
    && bun install --production --frozen-lockfile

FROM base AS release
ENV PORT=3001
ENV MEDIA_DIR=/app/media
ENV MIGRATIONS_FOLDER=/app/src/database/migrations
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/apps/api/node_modules ./apps/api/node_modules
COPY --from=builder /app/apps/api/dist ./dist
COPY --from=builder /app/apps/api/src/database/migrations ./src/database/migrations
# esbuild is a Go build-time bundler; nothing loads it at runtime, and shipping
# it drags 26 Go stdlib CVEs into the image scan. Drop it and its platform
# package (the real files live under node_modules/.bun, the top-level entry is a
# symlink), covering both the hoisted and the per-package install trees.
RUN rm -rf \
      node_modules/.bun/@esbuild+* \
      node_modules/@esbuild \
      apps/*/node_modules/.bun/@esbuild+* \
      apps/*/node_modules/@esbuild \
      packages/*/node_modules/.bun/@esbuild+* \
      packages/*/node_modules/@esbuild
RUN mkdir -p /app/media && chown bun:bun /app/media
# The base tag ships stale Alpine packages; upgrade them so the scan sees the fixed point releases.
RUN apk upgrade --no-cache
USER bun
EXPOSE 3001/tcp
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD wget -q --spider "http://127.0.0.1:3001/api/health" || exit 1
ENTRYPOINT ["bun", "--bun", "run", "dist/index.js"]
