# Use Node.js base image
FROM node:21-alpine

# Set working directory in container
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies (include dev deps so Vite is available)
RUN npm install --include=dev

# Copy application code
COPY . .

# Expose port
EXPOSE 5173

# Define start command for development
CMD ["npm", "run", "dev"]