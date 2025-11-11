# Use official nginx image
FROM nginx:latest

# Remove default nginx index page
RUN rm -rf /usr/share/nginx/html/*

# Copy your custom HTML file
COPY index.html /usr/share/nginx/html/

# Expose port 8080
EXPOSE 8080

# Run Nginx on port 8080
CMD ["nginx", "-g", "daemon off;"]
