FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .

# hna elfolder elly elserverjs byktb fih el user dump csv 
RUN mkdir -p /app/data
EXPOSE 3000
CMD ["node", "server.js"]
