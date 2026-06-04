# Use Node.js base image
FROM node:18

# Create app directory
WORKDIR /app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy source files
COPY . .

# Expose port for backend
EXPOSE 80

# Start the backend
CMD ["npm", "start"]
