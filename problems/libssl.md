# No usable version of libssl was found

This error occurs in Ubuntu 22.04.1 and dotnet sdk 3.1.426.

## Install from package

* download package

  ```bash
  curl -O http://security.ubuntu.com/ubuntu/pool/main/o/openssl1.0/libssl1.0.0_1.0.2n-1ubuntu5_amd64.deb
  ```

* install

  ```bash
  sudo dpkg -i libssl1.0.0_1.0.2n-1ubuntu5_amd64.deb
  ```

## Installation from source (not tested)

```bash
sudo dpkg -i libssl1.0.0_1.0.2n-1ubuntu5_amd64.deb
```

```bash
cd ~
wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz
wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz.sha256
sudo mkdir /opt/openssl
sudo tar xfvz ~/openssl-1.1.1w.tar.gz --directory /opt/openssl
export LD_LIBRARY_PATH=/opt/openssl/lib
cd /opt/openssl/openssl-1.1.1w
sudo ./config --prefix=/opt/openssl --openssldir=/opt/openssl/ssl
sudo make
sudo make test
sudo make install

current_openssl_version=$(/usr/bin/openssl version | awk '{print $2}')
mv /usr/bin/openssl /usr/bin/openssl-$current_openssl_version
ln -s /usr/local/bin/openssl /usr/bin/openssl
ldconfig

touch /etc/profile.d/openssl.sh
echo '#!/bin/sh' > /etc/profile.d/openssl.sh
echo 'export PATH=/opt/openssl/bin:${PATH}' >> /etc/profile.d/openssl.sh
echo 'export LD_LIBRARY_PATH=/opt/openssl/lib:${LD_LIBRARY_PATH}' >> /etc/profile.d/openssl.sh

chmod +x /etc/profile.d/openssl.sh source /etc/profile.d/openssl.sh
sudo updatedb
openssl version
```

## Links

* [No usable version of libssl was found #4749](https://github.com/dotnet/core/issues/4749#issuecomment-1445412860)
* [How to install OpenSSL 1.1.1 and libSSL package?](https://askubuntu.com/questions/1126893/how-to-install-openssl-1-1-1-and-libssl-package)
