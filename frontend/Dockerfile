# Stage 1: Build React application
FROM node:24-slim AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

# ARG REACT_APP_API_BASE_URL=http://localhost:3500
ARG REACT_APP_API_BASE_URL=/api

ENV REACT_APP_API_BASE_URL=${REACT_APP_API_BASE_URL}

RUN npm run build


#this is the Stage 2 for nginx
FROM nginx:alpine

WORKDIR /app

COPY --from=builder /app/build /usr/share/nginx/html

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]



