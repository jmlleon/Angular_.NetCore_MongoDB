
### STAGE 1: Build ###
ARG NODE_VERSION=18.13.0
FROM node:${NODE_VERSION}-alpine AS build
WORKDIR /usr/src/app
# Define a build argument for the API base URL
ARG API_URL_A

COPY package*.json ./
RUN npm install
COPY . .

RUN sed -i "s|API_URL_PLACEHOLDER|${API_URL_A}|g" src/environments/environment.ts
RUN npm run ng build -- --configuration=production

### STAGE 2: Run ###
FROM nginx:latest
COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /usr/src/app/dist/Angular_MongoDB/browser /usr/share/nginx/html