# -------- BUILD STAGE --------
FROM node:20 AS build
WORKDIR /build

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# -------- RUNTIME STAGE --------
FROM node:20-slim
WORKDIR /app

# Copy built files and dependencies
COPY --from=build /build/dist ./dist
COPY --from=build /build/node_modules ./node_modules
COPY --from=build /build/package*.json ./

# ⚡ Fix permissions for Node
RUN chmod -R 755 /app/dist

EXPOSE 8080

# Run correct entry point
ENTRYPOINT ["node", "dist/main.js"]


