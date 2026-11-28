
### STAGE 1: Build ###
FROM node:24-alpine AS build
WORKDIR /usr/src/app
# Define a build argument for the API base URL
ARG API_URL_A

COPY package*.json ./
RUN npm install
COPY . .
# Replace the production environment value before building
#RUN sed -i "s|API_URL_PLACEHOLDER|${APIUrl}|g" src/environments/environment.ts
#RUN sed -i 's/original_text/new_text/g' /etc/sysctl.conf
RUN sed -i "s|API_URL_PLACEHOLDER|${API_URL_A}|g" src/environments/environment.ts
RUN npm run ng build -- --configuration=production

### STAGE 2: Run ###
FROM nginx:latest
COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /usr/src/app/dist/Angular_MongoDB/browser /usr/share/nginx/html