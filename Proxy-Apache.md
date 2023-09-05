```
# Descomentar as seguintes linhas
#LoadModule proxy_module modules/mod_proxy.so
#LoadModule proxy_ajp_module modules/mod_proxy_ajp.so
#LoadModule proxy_http_module modules/mod_proxy_http.so
#LoadModule proxy_http2_module modules/mod_proxy_http2.so
#LoadModule ssl_module modules/mod_ssl.so
<VirtualHost *:80>
	SSLProxyEngine on
    ServerName zgithub.com
    ProxyPass / https://github.com/
    ProxyPassReverse / https://github.com/
</VirtualHost>

<VirtualHost *:80>
	SSLProxyEngine on
    ServerName api.zgithub.com
    ProxyPass / https://api.github.com/
    ProxyPassReverse / https://api.github.com/
</VirtualHost>
```