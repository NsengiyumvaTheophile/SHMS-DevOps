FROM node:22-bookworm-slim

RUN apt-get update && apt-get install -y openssl && rm -rf /var/lib/apt/lists/*

WORKDIR /app/backend

COPY package.json /app/package.json
COPY backend/package*.json ./
COPY backend/prisma ./prisma

RUN npm ci
RUN npx prisma generate --schema=prisma/schema.prisma

COPY backend/src ./src

RUN mkdir -p /app/data/backups && chown -R node:node /app/data

ENV NODE_ENV=production
ENV PORT=5000
ENV BACKUP_DIR=/app/data/backups

USER node

EXPOSE 5000

CMD ["sh", "-c", "npx prisma db push --schema=prisma/schema.prisma --skip-generate && npm start"]

