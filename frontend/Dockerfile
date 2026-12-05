FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]  
# 0.0.0.0 dah by5li eldev bta3 elserver eny a2dr ageebo mn 5arg elcontainer
