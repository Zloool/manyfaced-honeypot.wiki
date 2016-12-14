Specify port (8000 for example) in config file or set with argunemnt ```-c 8000```

Run manyfaced in client mode ```python -c -v -p``` or ```python -c 8000 -v -p``` 

```-c``` for **C**lient

```-v``` for **V**~~endeta~~ erbose

```-p``` for **P**roxy

Setup nginx vhost for proxying :

```
server {
    listen       80 default_server;
    location / {
    proxy_set_header X-Manyfaced-IP $remote_addr;
    proxy_pass http://localhost:8000/;
    }
}
```

...

Profit!

