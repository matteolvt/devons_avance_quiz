FROM node:26-alpine3.24

WORKDIR /app

RUN apk add --no-cache python3 make gcc g++
RUN npm install -g yarn
COPY package.json yarn.lock ./
RUN yarn 

COPY tsconfig.json ./ 
COPY src ./src 

EXPOSE 3000

CMD yarn dev