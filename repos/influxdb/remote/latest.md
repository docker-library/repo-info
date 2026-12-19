## `influxdb:latest`

```console
$ docker pull influxdb@sha256:a8033aa034c284e1957f99fe08d980786f7683ff161f4789aff190f5ea987c3b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:latest` - linux; amd64

```console
$ docker pull influxdb@sha256:c7e221886adfc18fd1ef5add0b14048bdcc06384d6ca1a39bca5c2e53f668c2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.8 MB (112789889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f66f331651156f22621d3d404cf3472a49077b9bf8da1854fc26fceb9a959356`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:42 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:43 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:47 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:47 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:48 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:48 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:48 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:48 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:48 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:48 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:48 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4675b794699b865b7c2bea4112373e20693b74bf3cd97ac1ee2ffd58b4af650`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 9.6 MB (9624781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d624a1b36190f21662d66dcb86377edaa5c37d8efe6e8e608ca5c0ccdb526b`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.8 MB (3822786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50b8fe85ddd9965d86a60885bd368c784f79407358b3a551080cd56838617ed2`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a5ce94f7703efc0a396e8f58b86451a9a02f67145c4ca3934ef48d5117176c`  
		Last Modified: Tue, 08 Dec 2026 21:05:03 GMT  
		Size: 57.6 MB (57607020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd75e75d00cf1c38844d436a63317b789bf9e311017128153c8bebc52481d218`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 13.5 MB (13476872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee59b62cfcccce9f8c4063ae0da0f83696ebb9a97d2e175fc2942664afff923c`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 207.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd49db1d4f487ccd7450d78c3cd903fdffd28f32c15f717e8b29756cfcf95b4`  
		Last Modified: Tue, 08 Dec 2026 21:05:02 GMT  
		Size: 233.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98d3501e8b663849488dc69f683150192a53e70600efb1199d2eaaa65c248079`  
		Last Modified: Tue, 08 Dec 2026 21:05:04 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:f4833498ceff2c1523a112bbf64624b4070db47ee31cf32b01d432997ff68eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2996084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6b902973b59e225efdcbbdbeef8c4b7bb2585ae3d0d57e2094a9e14211d8eb`

```dockerfile
```

-	Layers:
	-	`sha256:89a02301148edfee1846094109409b2f460dfc1c62f44649fef8b21dadc0b1f3`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
		Size: 3.0 MB (2967460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39bca42958b49b3c4f463df543102e27ae618c06189a688c969cf105896f8f59`  
		Last Modified: Tue, 08 Dec 2026 21:05:01 GMT  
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
