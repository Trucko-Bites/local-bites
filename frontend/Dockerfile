# Production image for the frontend.
# Stage 1 builds the React app; stage 2 serves it with Caddy, which also
# reverse-proxies /api and /admin to Django and handles HTTPS certificates.

# ---- Stage 1: build ----
FROM node:22-alpine AS build
WORKDIR /app

# Install dependencies first so this layer is cached between code changes
COPY package.json package-lock.json ./
RUN npm ci

COPY . .

# Vite bakes VITE_* variables into the bundle at build time, so every one the
# React code reads must be passed in here as a build arg. Changing one in .env
# needs a rebuild of this image (up -d --build), not just a restart.
ARG VITE_TILE_URL=""
# Photo upload for reviews and owner cover photos (frontend/src/api/reviews.js). Both are public values:
# they end up in the browser bundle, so the upload preset must be unsigned
# and restricted to images in the Cloudinary console.
ARG VITE_CLOUDINARY_CLOUD_NAME=""
ARG VITE_CLOUDINARY_UPLOAD_PRESET=""
ENV VITE_TILE_URL=${VITE_TILE_URL} \
    VITE_CLOUDINARY_CLOUD_NAME=${VITE_CLOUDINARY_CLOUD_NAME} \
    VITE_CLOUDINARY_UPLOAD_PRESET=${VITE_CLOUDINARY_UPLOAD_PRESET}
RUN npm run build

# ---- Stage 2: serve ----
FROM caddy:2-alpine
COPY Caddyfile /etc/caddy/Caddyfile
COPY --from=build /app/dist /srv
