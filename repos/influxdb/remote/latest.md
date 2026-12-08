## `influxdb:latest`

```console
$ docker pull influxdb@sha256:93e3e123c9253a72b57fa67f9bef24ed2705969fee860bbd72623f8750cc87df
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
$ docker pull influxdb@sha256:6ea462e059fa3f86fcfe3e43fa7d0f4b00544765bb55a7c7008ccf9a18b8b4c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108119282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d06c97088944d4358c1875da1258d3b80335677da2f407428e495d8100c28480`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["influxd"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:04:36 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update -y &&     apt-get install -y --no-install-recommends       ca-certificates       curl       gnupg       util-linux &&     apt-get clean &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     curl -fL "https://github.com/TomWright/dasel/releases/download/v3.4.1/dasel_linux_${arch}.gz" | gzip -d > /usr/local/bin/dasel &&     case ${arch} in       amd64) echo '3c947a8dcd88856a32c172081db091c38059394fb57a15fa43871f6d046427e1  /usr/local/bin/dasel' ;;       arm64) echo 'a128c5554c53e6e4af880700adba1d212ce651db208da1592fb1cae0e959cbc6  /usr/local/bin/dasel' ;;     esac | sha256sum -c - &&     chmod +x /usr/local/bin/dasel &&     dasel version # buildkit
# Tue, 08 Dec 2026 21:04:36 GMT
RUN groupadd -r influxdb --gid=1000 &&     useradd -r -g influxdb --uid=1000 --create-home --home-dir=/home/influxdb --shell=/bin/bash influxdb # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUXDB_VERSION=2.10.3
# Tue, 08 Dec 2026 21:04:40 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"                          "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     tar xzf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz" &&     cp "influxdb2-${INFLUXDB_VERSION}/influxd" /usr/local/bin/influxd &&     rm -rf "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz"            "influxdb2-${INFLUXDB_VERSION}_linux_${arch}.tar.gz.asc"            "influxdb2-${INFLUXDB_VERSION}" &&     influxd version # buildkit
# Tue, 08 Dec 2026 21:04:40 GMT
ENV INFLUX_CLI_VERSION=2.9.1
# Tue, 08 Dec 2026 21:04:42 GMT
RUN case "$(dpkg --print-architecture)" in       *amd64) arch=amd64 ;;       *arm64) arch=arm64 ;;       *) echo 'Unsupported architecture' && exit 1 ;;     esac &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys       24C975CBA61A024EE1B631787C3D57159FC2F927 &&     curl -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"          -fLO "https://dl.influxdata.com/influxdb/releases/influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     gpg --batch --verify "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc"                          "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" &&     tar xzf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz" -C /usr/local/bin ./influx &&     rm -rf "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz"            "influxdb2-client-${INFLUX_CLI_VERSION}-linux-${arch}.tar.gz.asc" &&     influx version # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
RUN mkdir /docker-entrypoint-initdb.d &&     mkdir -p /var/lib/influxdb2 &&     chown -R influxdb:influxdb /var/lib/influxdb2 &&     mkdir -p /etc/influxdb2 &&     chown -R influxdb:influxdb /etc/influxdb2 # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
VOLUME [/var/lib/influxdb2 /etc/influxdb2]
# Tue, 08 Dec 2026 21:04:42 GMT
COPY default-config.yml /etc/defaults/influxdb2/config.yml # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 08 Dec 2026 21:04:42 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 08 Dec 2026 21:04:42 GMT
CMD ["influxd"]
# Tue, 08 Dec 2026 21:04:42 GMT
EXPOSE map[8086/tcp:{}]
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUX_CONFIGS_PATH=/etc/influxdb2/influx-configs
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PORT=9999
# Tue, 08 Dec 2026 21:04:42 GMT
ENV INFLUXD_INIT_PING_ATTEMPTS=600
# Tue, 08 Dec 2026 21:04:42 GMT
ENV DOCKER_INFLUXDB_INIT_CLI_CONFIG_NAME=default
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d7461af8d083e11c9741c694775468b83b954c31dc0a78a10e0d3bc1ee640ce`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 9.4 MB (9449028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7815da4638f9827d4eb9a6729d61196b61812545db092dc1b1be984fd7a7c833`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.5 MB (3459166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a92d00933020e98b53dcc5ceb1ffcd95ebd56be94eb97283d8a781db3b44d31`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.2 KB (3230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a51353e2fcb6f82badb2c9fee2013986d672e3e226cd16bdad17aa6536b7a92`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 54.7 MB (54675406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c9ff3f4500a5e566525663f790f569b092a6bcacde6fa7079c44d10b1632bf`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 12.4 MB (12380905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d2e5f431eec3630210ecdc26e5b45075fb3241e5eba3bfb94a1c94a81c38e8a`  
		Last Modified: Tue, 08 Dec 2026 21:04:55 GMT  
		Size: 208.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ec5bc90cb6ad51c8165da07e337343695d0f4ce9c81b0ea82523ff4045a666`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 234.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ca4d2c590779d17b4e46d7ecbfbc534e85675482afc9301416a91e0c48ddc09`  
		Last Modified: Tue, 08 Dec 2026 21:04:56 GMT  
		Size: 6.8 KB (6800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:latest` - unknown; unknown

```console
$ docker pull influxdb@sha256:29bcb506a54564b07720d6d4e374fcc29d173eb3417f49a9e48b10a7531ecd02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2995741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f312edc3b9c341a3cab8d5fab9d92be670ac039f94574551b85f737fc964d4f`

```dockerfile
```

-	Layers:
	-	`sha256:e54f63f9d01145a6b25044ce04798508f23bf6bb6794e446f5740801f250ef29`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 3.0 MB (2966938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa916a935bfea3b108dee5820cbbc6c425b5d5152ec721c72badffb8329bfc1`  
		Last Modified: Tue, 08 Dec 2026 21:04:54 GMT  
		Size: 28.8 KB (28803 bytes)  
		MIME: application/vnd.in-toto+json
