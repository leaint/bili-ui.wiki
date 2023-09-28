### 后端反代设置，使用nginx

#### Home页设置

API prefix：`http://127.0.0.1:8001/proxy/`

Video API prefix：`http://127.0.0.1:8001/`

#### nginx配置文件

把下面的内容加入到nginx的配置文件中。

```
    server {
        # API prefix
        listen 127.0.0.1:8001;
        resolver 223.5.5.5;
        proxy_buffer_size  128k;
        proxy_buffers   32 32k;
        proxy_busy_buffers_size 128k;

        location / {
            if ($request_method = 'OPTIONS') {
                add_header 'Access-Control-Allow-Headers' 'X-Cookie, X-Referer, X-Origin, ReferrerPolicy, Referrer, Content-Type, Range';
                add_header 'Access-Control-Allow-Origin' '*';
                return 204;
            }

            proxy_pass http:/$request_uri;
            proxy_set_header Origin 'https://www.bilibili.com';
            proxy_set_header Referer 'https://www.bilibili.com';
            proxy_set_header Cookie "$http_x_cookie";
            proxy_set_header X-Cookie '';
            proxy_set_header X-Referer '';
            proxy_set_header X-Origin '';
            proxy_buffering off;
            proxy_http_version 1.1;
            proxy_set_header Connection '';

            proxy_hide_header 'Access-Control-Allow-Headers';
            proxy_hide_header 'Access-Control-Allow-Origin';
            add_header 'Access-Control-Allow-Headers' 'X-Cookie, X-Referer, X-Origin, ReferrerPolicy, Referrer, Content-Type, Range';
            add_header 'Access-Control-Allow-Origin' '*';
        
        }

	location ~ ^/proxy/https:/(.*) {

            if ($request_method = 'OPTIONS') {
                add_header 'Access-Control-Allow-Headers' 'X-Cookie, X-Referer, X-Origin, ReferrerPolicy, Referrer, Content-Type';
                add_header 'Access-Control-Allow-Origin' '*';
                return 204;
            }

            proxy_pass "https://$1?$args";
            proxy_set_header Origin 'https://www.bilibili.com';
            proxy_set_header Referer 'https://www.bilibili.com';
            proxy_set_header Cookie "$http_x_cookie";
            proxy_set_header X-Cookie '';
            proxy_set_header X-Referer '';
            proxy_set_header X-Origin '';
            proxy_buffering off;
            proxy_http_version 1.1;
            proxy_set_header Connection '';

            proxy_hide_header 'Access-Control-Allow-Headers';
            proxy_hide_header 'Access-Control-Allow-Origin';
            add_header 'Access-Control-Allow-Headers' 'X-Cookie, X-Referer, X-Origin, ReferrerPolicy, Referrer, Content-Type';
            add_header 'Access-Control-Allow-Origin' '*';
        }
    }

```