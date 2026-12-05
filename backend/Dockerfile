FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# folder where server.js writes users_dump.csv (bind mounted by compose)
RUN mkdir -p /app/data

EXPOSE 3000

CMD ["node", "server.js"]
