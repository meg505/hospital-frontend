# Stage 1 — build
FROM node:18-alpine AS build
WORKDIR /app

# Copy lock + manifest first for better caching
COPY package*.json ./
# use npm ci if package-lock exists
RUN npm ci --silent

COPY . .
# build the Vite app (output goes to /app/dist by default)
RUN npm run build

# Stage 2 — serve with nginx
FROM nginx:stable-alpine
# Remove default nginx  
RUN rm -rf /usr/share/nginx/html/*

# Copy built assets from builder
COPY --from=build /app/dist /usr/share/nginx/html

# If your app uses client-side routing (React Router), enable redirect to index.html:
RUN printf '\nserver {\n  listen 80;\n  location / {\n    try_files $uri $uri/ /index.html;\n  }\n}\n' > /etc/nginx/conf.d/spa.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
