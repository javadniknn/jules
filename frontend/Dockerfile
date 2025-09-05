# Use an official Node.js runtime as a parent image
FROM node:18-alpine

# Set work directory
WORKDIR /app

# Copy package.json and package-lock.json (if available)
COPY package*.json ./

# Install dependencies
# Using --frozen-lockfile is a good practice for CI/CD to ensure reproducible builds
RUN npm ci

# Copy project
COPY . .

# Create a non-root user
# Using -S for system user which doesn't have a password or a home directory
RUN addgroup -S app && adduser -S app -G app

# Change ownership of the app directory
RUN chown -R app:app /app

# Switch to the non-root user
USER app

# Expose the port the app runs on. This is good practice for documentation.
EXPOSE 3000

# The command to run the application will be in the docker-compose.yml
# CMD ["npm", "run", "dev", "--", "--host"]
