修改 nginx.conf 
* 以下为关键代码，
* 需要先自己申请好https证书
* 安装godfs，启动

` 
        upstream godfs {
        server 127.0.0.1:8080;
        }
`

代理到https

`
        server  {
        listen      443 ssl http2;
        server_name  xxxx.com;

        add_header Strict-Transport-Security 'max-age=31536000';
        add_header X-Frame-Options DENY;
        add_header X-Content-Type-Options nosniff;

        ssl_certificate fullchain.cer;
        ssl_certificate_key xxx.key;
        ssl_session_tickets on;
        ssl_session_timeout 1d;
        ssl_protocols TLSv1.1 TLSv1.2 TLSv1.3;

        charset utf-8;
        proxy_connect_timeout 180;
        proxy_send_timeout 180;
        proxy_read_timeout 180;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarder-For $remote_addr;

        location / {
            proxy_pass http://godfs;
        }
        }
`