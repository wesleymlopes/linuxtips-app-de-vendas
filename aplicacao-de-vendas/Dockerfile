FROM node:20-alpine

ARG GH_PACKAGES_TOKEN
RUN npm config set //npm.pkg.github.com/:_authToken=$GH_PACKAGES_TOKEN \
  && npm config set @wesleymlopes:registry=https://npm.pkg.github.com

WORKDIR /app
COPY package*.json ./
RUN npm install --only=production

COPY . .
EXPOSE 3000
CMD ["npm", "start"]