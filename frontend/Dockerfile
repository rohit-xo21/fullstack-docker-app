# Use Node.js base image
FROM node:14-alpine

# Set working directory in container
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Build the application
RUN npm run build

# Install serve to serve the React app
RUN npm install -g serve

# Expose port
EXPOSE 3000

# Define start command
CMD ["serve", "-s", "build", "-l", "3000"]