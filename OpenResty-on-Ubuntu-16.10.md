Goが利用できなかったら， バイナリ落としてくる

```bash
go get github.com/cubicdaiya/nginx-build || curl -LO https://github.com/cubicdaiya/nginx-build/releases/download/v0.9.9/nginx-build-linux-amd64-0.9.9.tar.gz && tar xvfz nginx-build-linux-amd64-0.9.9.tar.gz
sudo apt-get install zlib1g-dev
nginx-build -d work -openresty -pcre -openssl || ./nginx-build -d work -openresty -pcre -openssl
cd work/openresty/1.11.2.1/openresty-1.11.2.1
sudo make install
```