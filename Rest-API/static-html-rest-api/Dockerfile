FROM nginx:alpine

# Apply latest Alpine security patches
RUN apk upgrade --no-cache

# Copy static site into nginx web root
COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
