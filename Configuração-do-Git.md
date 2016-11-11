Configurações essenciais:
    $ git config --list
    http.proxy=http://192.168.7.253:8080
    http.sslverify=false
    https.proxy=http://192.168.7.253:8080
    user.email=a.b@gmail.com
    user.name=A B

Para configurar o proxy:
   git config --global http.proxy 192.168.7.253:8080
   git config --global https.proxy 192.168.7.253:8080
   git config --global http.sslverify false
