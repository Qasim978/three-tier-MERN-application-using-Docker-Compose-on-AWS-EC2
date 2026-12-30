FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:18-alpine

RUN npm install -g serve
RUN adduser -S appuser

WORKDIR /app

COPY --from=builder /app/build ./build

USER appuser

EXPOSE 8000

CMD ["serve", "-s", "build", "-l", "8000"]
