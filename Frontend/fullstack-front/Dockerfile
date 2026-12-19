FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json .

RUN npm ci

COPY . .

RUN npm ci --fetch-retries=5 --fetch-retry-mintimeout=20000 --fetch-retry-maxtimeout=120000


FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html 
