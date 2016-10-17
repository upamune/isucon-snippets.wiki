```
worker_processes  1;

events {
  worker_connections  1024;
}

http {
  upstream app {
    server unix:/var/tmp/nginx.sock;
  }

  server {
    location / {
      proxy_pass http://app;
    }
  }
}
```