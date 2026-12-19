## `influxdb:latest`

```console
$ docker pull influxdb@sha256:31744e294887be53884d2f1dc4b933d652c6be0517f3334171ca3be2d945b065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:latest` - linux; amd64

```console
$ docker pull influxdb@sha256:0c5c7d24cbf62dc9240077eacce29903b409f0d36a22c8913d513436b112dd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112795732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc93ec49a64c7efed0044974ae508bfd835712d95b52ec4bb9f8224e7a692aea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:42:07 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:42:11 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:42:11 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:42:12 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:42:12 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:42:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:12 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:42:12 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:42:12 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:42:12 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889268a8e8d7ad32482cfc1486b05432a8fa5bd641b35aa17d4ee1f1edffee9e`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 9.6 MB (9624816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a8872dd1bfea1b1b65505547da9b17220145618eaf2774e150a4718182af95`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.8 MB (3822782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7993f5231bf59a0d43373d96d3bca6a2300e787607d211231deacb0224899613`  
		Last Modified: Sat, 19 Dec 2026 02:42:22 GMT  
		Size: 3.2 KB (3229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad85aade8912b81d7ff8ab82da6799a77b8efd18d459ca041bd19ae32adfd18`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 57.6 MB (57607027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8924e85f2616bbe864e7dee07f8d90bf7448eae1bcc9bf5618b1bf3143ab5c5`  
		Last Modified: Sat, 19 Dec 2026 02:42:24 GMT  
		Size: 13.5 MB (13476851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6caceeb7a29a40d97961571b60918bd9332ebb3ce8cb42c1022592a8f5df344e`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 209.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05b2f1fc1bb4ac99b6e51441b70f32a4fa079c6dafa01f71a909194ce9545b8`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5edf4e6f0c089d7a0bf5f2b205e144bb1a28d690be59b17ccafd704af54b868`  
		Last Modified: Sat, 19 Dec 2026 02:42:25 GMT  
		Size: 6.8 KB (6801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:a0bad6d73e1f8eeab532b47626246fa97486c1309f66ce4bf741c5a06c2e7aea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3338315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b390cb677a96554bf772d5be3450a6f531edda5313176d6455f1c95a30b75d0`

```dockerfile
```

-	Layers:
	-	`sha256:63be4d5750ae0ff9fd8b41eb1773c480fd5a6ea70ea07934e3b86787a80d85a5`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 3.3 MB (3309691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28f8bef4e90b0c04fc16b8d89ef47cdb139e7a84f6d0c9f0d0b9b00fdfbf8a2f`  
		Last Modified: Sat, 19 Dec 2026 02:42:23 GMT  
		Size: 28.6 KB (28624 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:latest` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:86edd5802ed6e84712ccc38b947e190399dd21369023d5276c1b710c66eabd98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108129049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e320bad7f971ec6e2bc1bc1954a3e4288a244aac093819b804b04fce5c50683`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:46:25 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Sat, 19 Dec 2026 02:46:26 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUXDB_VERSION=2.10.3
# Sat, 19 Dec 2026 02:46:29 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Sat, 19 Dec 2026 02:46:29 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Sat, 19 Dec 2026 02:46:31 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Sat, 19 Dec 2026 02:46:31 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Sat, 19 Dec 2026 02:46:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 19 Dec 2026 02:46:31 GMT
CMD ["influxd"]
# Sat, 19 Dec 2026 02:46:31 GMT
EXPOSE map[8086/tcp:{}]
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PORT=9999
# Sat, 19 Dec 2026 02:46:31 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Sat, 19 Dec 2026 02:46:31 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8f31ae2d1aaf3ee4ebdde35acad143e21b39ba4e9c8bb048eac4f51be1e0e47`  
		Last Modified: Sat, 19 Dec 2026 02:46:44 GMT  
		Size: 9.4 MB (9448995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd0a1cd54d84342ae1bb3b6b8b1be04395b1d6c9d0d8c38ab4e96b2d1f61ce98`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.5 MB (3459176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8816544af9df3b67489b08aaf5855f02031e039b6b9ab6fbbaedb6a918c915`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 3.2 KB (3227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d57c4553b80fc5370358e8756cab5ea06259236573d938bb5326a0db9d99b256`  
		Last Modified: Sat, 19 Dec 2026 02:46:51 GMT  
		Size: 54.7 MB (54675413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7998d3b9236d0197ed55b390862e4d973d1bce195e3bda58e2f1995b4c468d90`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 12.4 MB (12380881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0be662cc609acd64c8efb09f634405fd72e7ad57606633dac0be9ca6768687`  
		Last Modified: Sat, 19 Dec 2026 02:46:46 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61aa49f136b2e9591acfabf68537e175ee73ead97d641a9737313e7f8012b32b`  
		Last Modified: Sat, 19 Dec 2026 02:46:47 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30291cd7973464422acd57bf60919cc30374772cccde43927d19d3ad8ba2fc4e`  
		Last Modified: Sat, 19 Dec 2026 02:46:48 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:fc1eaa0b29d7a98de9e47173a97bd0dc6da2acdcee8c073b951f0769b5dedf88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:901b9bb8d0de6886ab19fa4b1efca0d1f0ffa3c42c08c32ffff0289782efdeab`

```dockerfile
```

-	Layers:
	-	`sha256:77534171e4e56f474fab3a1a4d30dc1553a62e5a7f3062abedd3112fc1ae6032`  
		Last Modified: Sat, 19 Dec 2026 02:46:43 GMT  
		Size: 3.3 MB (3308085 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b642cebf242c144c7e5269bc41e2625a142de739417cacb4f89589f22cfaf06c`  
		Last Modified: Sat, 19 Dec 2026 02:46:42 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json
