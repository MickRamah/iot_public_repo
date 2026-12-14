FROM alpine:latest

# Install lightweight web server
RUN apk add --no-cache busybox-extras

WORKDIR /var/www/html

# Copy only the HTML file
COPY index.html .

# Expose HTTP port
EXPOSE 8080

# Start HTTP server
CMD ["httpd", "-f", "-p", "8080", "-h", "/var/www/html"]