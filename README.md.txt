# Docker Nginx Web Server

## Objective

Deploy a simple web server using Docker and Nginx.

## Commands Used

```bash
docker pull nginx
docker run -d -p 8080:80 nginx
docker ps
```

## Output

The Nginx web server was successfully deployed using Docker and accessed through:

http://localhost:8080

The browser displayed the Nginx Welcome Page, confirming successful deployment.
