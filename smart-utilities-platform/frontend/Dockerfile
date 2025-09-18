# Use Node.js image
FROM node:18-alpine

# Set work directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy all frontend files
COPY . .

# Run Vite dev server
CMD ["npm", "run", "dev"]
