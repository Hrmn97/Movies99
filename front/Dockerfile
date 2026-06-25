FROM node:latest

#create working directory
WORKDIR /app

COPY package.json .

RUN npm install --legacy-peer-deps
# Copying the content
COPY . .

CMD ["npm","start"]
