
latest version

```
curl -s https://api.github.com/repos/atotto/fileserver/releases/latest | jq '.tag_name' -r
```

download

```
curl -sL -o fserv "https://github.com/atotto/fileserver/releases/download/$(curl -s https://api.github.com/repos/atotto/fileserver/releases/latest | jq '.tag_name' -r)/amd64.fserv"
```