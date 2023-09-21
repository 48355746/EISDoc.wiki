# 反向代理http
以下是一个示例的nginx配置文件，用于代理asp.net core mvc应用，并指定IP地址、scheme和客户端请求的最大body大小：
```
server {
    listen 80;
    server_name your-domain.com;

    client_max_body_size 20M;  # 设置客户端请求的最大body大小为20MB

    location / {
        proxy_pass http://127.0.0.1:5000;  # asp.net core mvc应用的监听地址
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```
请注意，上述配置文件中的your-domain.com应替换为你的域名或IP地址，http://127.0.0.1:5000应替换为你asp.net core mvc应用的监听地址。20M表示允许的最大body大小为20MB，你可以根据实际需求进行调整。

保存以上配置文件并重启nginx服务后，nginx将代理所有的请求到asp.net core mvc应用，并限制客户端请求的最大body大小。
# 反向代理https
要代理HTTPS流量，你需要使用nginx的SSL模块，并配置SSL证书。以下是一个示例的nginx配置文件，用于代理HTTPS的asp.net core mvc应用：
```
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate /path/to/ssl_certificate.crt;  # SSL证书路径
    ssl_certificate_key /path/to/ssl_certificate.key;  # SSL证书私钥路径

    client_max_body_size 20M;  # 设置客户端请求的最大body大小为20MB

    location / {
        proxy_pass http://127.0.0.1:5000;  # asp.net core mvc应用的监听地址
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```
请注意，上述配置文件中的your-domain.com应替换为你的域名，/path/to/ssl_certificate.crt和/path/to/ssl_certificate.key应替换为你的SSL证书和私钥的路径。http://127.0.0.1:5000应替换为你asp.net core mvc应用的监听地址。

# identityserver4
proxy_buffer_size指令用于设置nginx代理请求的缓冲区大小。缓冲区是用来存储从上游服务器（如后端应用）接收到的响应数据的临时存储空间。
proxy_buffers指令用于设置nginx代理请求的缓冲区数量和大小。缓冲区是用来存储从上游服务器（如后端应用）接收到的响应数据的临时存储空间。
proxy_busy_buffers_size指令用于设置nginx代理请求的繁忙缓冲区的大小。繁忙缓冲区是用来存储正在被处理的请求数据的临时存储空间。

以下是将proxy_busy_buffers_size、proxy_buffers和proxy_buffer_size设置为全局的示例配置：
```
http {
    # 其他http配置...

    proxy_busy_buffers_size 4k;
    proxy_buffers 4 4k;
    proxy_buffer_size 4k;

    server {
        listen 80;
        server_name your-domain.com;

        location / {
            proxy_pass http://127.0.0.1:5000;  # asp.net core mvc应用的监听地址
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection keep-alive;
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    }
}

```
请注意，上述配置将proxy_busy_buffers_size、proxy_buffers和proxy_buffer_size设置为全局配置，将会应用于所有的代理请求。你可以根据实际需求调整缓冲区的大小。同时，你需要将your-domain.com替换为你的域名或IP地址，http://127.0.0.1:5000替换为你asp.net core mvc应用的监听地址。

这样设置全局缓冲区可以提高性能，但如果设置过小，可能会导致性能下降。建议根据实际情况进行调整和测试。
