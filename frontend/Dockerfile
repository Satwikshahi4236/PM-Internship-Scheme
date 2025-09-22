# =============================================================================
# MULTI-STAGE DOCKERFILE FOR FRONTEND (React/Vite)
# Supports: Development & Production
# =============================================================================

# =============================================================================
# STAGE 1: Frontend Base
# =============================================================================
FROM node:18-alpine AS frontend-base

WORKDIR /app

# Copy package files separately (better layer caching)
COPY package*.json ./

RUN if [ -f package-lock.json ]; then npm ci; else npm install; fi

# Install dependencies
RUN npm ci

# =============================================================================
# STAGE 2: Frontend Development
# =============================================================================
FROM frontend-base AS frontend-development

# Copy full source code
COPY . .

# Expose development port
EXPOSE 3000

# Health check for dev server
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/ || exit 1

# Run Vite dev server with hot reload
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0", "--port", "3000"]

# =============================================================================
# STAGE 3: Frontend Build
# =============================================================================
FROM frontend-base AS frontend-build

# Copy source code
COPY . .

# Run build
RUN npm run build

# =============================================================================
# STAGE 4: Frontend Production (Nginx)
# =============================================================================
FROM nginx:alpine AS frontend-production

# Copy built app from build stage
COPY --from=frontend-build /app/dist /usr/share/nginx/html

# Copy custom nginx config (proxy to backend if needed)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Create non-root nginx user
RUN addgroup -g 101 -S nginx && \
    adduser -S -D -H -u 101 -h /var/cache/nginx -s /sbin/nologin -G nginx -g nginx nginx

# Fix permissions
RUN chown -R nginx:nginx /usr/share/nginx/html /var/cache/nginx /var/log/nginx /etc/nginx/conf.d && \
    touch /var/run/nginx.pid && chown nginx:nginx /var/run/nginx.pid

USER nginx

# Expose nginx port
EXPOSE 80

# Health check for prod server
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost/ || exit 1

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
