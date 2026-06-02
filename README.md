# tworzenie nowej sieci

### komenda
```
docker network create --driver bridge lab12net
```

### wynik
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker network create --driver bridge lab12net
c9f5e25604e092b3656a2fc26618ed193bb94ae3c0c3841272f4364efaa86e17

D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker network ls
NETWORK ID     NAME                      DRIVER    SCOPE
07c69d56c03c   bridge                    bridge    local
4ecc32e2f737   host                      host      local
773bdab2fd91   lab7_dockertest_default   bridge    local
c9f5e25604e0   lab12net                  bridge    local
69750656c9b4   mybridge                  bridge    local
e0817277de37   none                      null      local
cdec5f0de3e7   skynet                    bridge    local

D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>
```

# uruchamianie konetenerów

### web1
```
docker run -d --name web1 --network lab12net -p 2136:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web1_logs",target=/var/log/nginx nginx:1.27.0
```
### web 2
```
docker run -d --name web2 --network lab12net -p 2137:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web2_logs",target=/var/log/nginx nginx:1.27.0
```
### web 3
```
docker run -d --name web3 --network lab12net -p 2138:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web3_logs",target=/var/log/nginx nginx:1.27.0
```

### wyniki
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker run -d --name web1 --network lab12net -p 2136:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web1_logs",target=/var/log/nginx nginx:1.27.0
Unable to find image 'nginx:1.27.0' locally
1.27.0: Pulling from library/nginx
ed60582f2661: Pull complete
85664e7b25d6: Pull complete
472851929ad7: Pull complete
ca3474dd2ca6: Pull complete
e4fff0779e6d: Pull complete
e9d00ba15cc0: Pull complete
9c4e4e507b08: Pull complete
213d4c6915c7: Download complete
583a4f2fa383: Download complete
Digest: sha256:98f8ec75657d21b924fe4f69b6b9bff2f6550ea48838af479d8894a852000e40
Status: Downloaded newer image for nginx:1.27.0
eebec721e3e617818b98116895f6fc2a15c39a0e890271f48984f3c45edaba0f

D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker run -d --name web2 --network lab12net -p 2137:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web2_logs",target=/var/log/nginx nginx:1.27.0
bf01019f01f230f1710823ec59c84261da5f868f988818410512bc402b91c621

D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker run -d --name web3 --network lab12net -p 2138:80 --mount type=bind,source="%CD%\html",target=/usr/share/nginx/html,readonly --mount type=bind,source="%CD%\web3_logs",target=/var/log/nginx nginx:1.27.0
3910f318b91b27e7ec6db1c1b1239a723d29e22222a3f310535deb4e5e12bd08
```

# sprawdzanie działania

### web1
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>curl http://localhost:2136
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium nr 12</h1>
    <p>Autor: Kamil Rodak</p>
</body>
</html>
```
![web1](zdjecia/web1.png)

### web1_logs
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>dir web1_logs
 Volume in drive D is Data
 Volume Serial Number is 3CD8-278E

 Directory of D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12\web1_logs

02.06.2026  21:01    <DIR>          .
02.06.2026  21:09    <DIR>          ..
02.06.2026  21:08               442 access.log
02.06.2026  21:06            10 943 error.log
               2 File(s)         11 385 bytes
               2 Dir(s)  104 435 646 464 bytes free
```
---

### web2
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>curl http://localhost:2137
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium nr 12</h1>
    <p>Autor: Kamil Rodak</p>
</body>
</html>
```
![web2](zdjecia/web2.png)

### web2_logs
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>dir web2_logs
 Volume in drive D is Data
 Volume Serial Number is 3CD8-278E

 Directory of D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12\web2_logs

02.06.2026  21:01    <DIR>          .
02.06.2026  21:09    <DIR>          ..
02.06.2026  21:12               647 access.log
02.06.2026  21:06             6 767 error.log
               2 File(s)          7 414 bytes
               2 Dir(s)  104 435 646 464 bytes free

```

---

### web3
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>curl http://localhost:2138
<!DOCTYPE html>
<html>
<head>
    <title>Laboratorium 12</title>
</head>
<body>
    <h1>Laboratorium nr 12</h1>
    <p>Autor: Kamil Rodak</p>
</body>
</html>
```
![web3](zdjecia/web3.png)

### web3_logs
```
Directory of D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12\web3_logs

02.06.2026  21:03    <DIR>          .
02.06.2026  21:09    <DIR>          ..
02.06.2026  21:03                 0 access.log
02.06.2026  21:07             4 185 error.log
               2 File(s)          4 185 bytes
               2 Dir(s)  104 435 646 464 bytes free

```
--- 
```
docker network inspect lab12net
```
```
D:\Pliki\Pliki Studia\Programowanie_aplikacji_w_chmurze_obliczeniowej\Lab12>docker network inspect lab12net
[
    {
        "Name": "lab12net",
        "Id": "c9f5e25604e092b3656a2fc26618ed193bb94ae3c0c3841272f4364efaa86e17",
        "Created": "2026-06-02T18:56:30.858916601Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv4": true,
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "172.20.0.0/16",
                    "Gateway": "172.20.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Options": {
            "com.docker.network.enable_ipv4": "true",
            "com.docker.network.enable_ipv6": "false"
        },
        "Labels": {},
        "Containers": {
            "3910f318b91b27e7ec6db1c1b1239a723d29e22222a3f310535deb4e5e12bd08": {
                "Name": "web3",
                "EndpointID": "e47662bc8971626569b8a2d4d409b5d6dde1f94ed06150b9c6b681968cc74d03",
                "MacAddress": "ae:a0:08:46:17:26",
                "IPv4Address": "172.20.0.4/16",
                "IPv6Address": ""
            },
            "bf01019f01f230f1710823ec59c84261da5f868f988818410512bc402b91c621": {
                "Name": "web2",
                "EndpointID": "f1d3081aa38c4b334cb4d7da001e6945322c27e237560462b1ffcd49aad47de7",
                "MacAddress": "ca:d7:a3:6a:df:ba",
                "IPv4Address": "172.20.0.3/16",
                "IPv6Address": ""
            },
            "eebec721e3e617818b98116895f6fc2a15c39a0e890271f48984f3c45edaba0f": {
                "Name": "web1",
                "EndpointID": "2dc9088849b128d068771cb23769000a5662641d509eed109fcd8371d70f5520",
                "MacAddress": "1e:a5:4a:f3:90:84",
                "IPv4Address": "172.20.0.2/16",
                "IPv6Address": ""
            }
        },
        "Status": {
            "IPAM": {
                "Subnets": {
                    "172.20.0.0/16": {
                        "IPsInUse": 6,
                        "DynamicIPsAvailable": 65530
                    }
                }
            }
        }
    }
]

```