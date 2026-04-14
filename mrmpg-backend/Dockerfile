# mrmpg-backend
FROM node:20

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# 🔥 Prisma generate (IMPORTANT)
RUN npx prisma generate

# 🔥 build
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
