# Build stage
FROM node:18

WORKDIR /src

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy all files
COPY . .

# Expose port for frontend
EXPOSE 3000

# Start the React app
CMD ["npm", "start"]
