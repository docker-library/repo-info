## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:b9cd87f594f259d0c06b0cc019285d5fa87e2833d9ed93fe7abc8e4fb45b03d2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-enterprise` - linux; amd64

```console
$ docker pull influxdb@sha256:8420a1f369f041dd17e5d846a4bb84767ffcd0aa558b8abe0d5087407b4c2530
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.1 MB (207065779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4b71fb57d524a6aeaf266f2286a84cffe29d3b62af55273774fb9678d6f8a6`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:05 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:05 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:16 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:16 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:16 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:16 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef416177e0ec7527665901986b1026395a74313f9b0ec71e49d3db55844d34a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 9.0 MB (9028611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26777ee32346301f59084435de9aafbf4e2f400b226580c15f9754f08e7ffe42`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc98c2dff63e4630033d64a636892f9bc15b9d116eca10feedc1c0f4458f5376`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 168.2 MB (168239028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1a6712068ef5f2197548e05c53dd3d0c35aa91deb0998abe9658938176b0de`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 520.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c377acdc776fec5328b82827e68cb26d0d4bfcbcb744d0b4f46b7ccf629d4c0a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 148.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:83343216b739e5fc50507a79cad53b290d06cfd2d94761f69cef13675cb18195
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af9bd4ec96587e998606617999c1dac86a3547ebfbd52055931761983fdedeb2`

```dockerfile
```

-	Layers:
	-	`sha256:bec80fe78f7252c71d3ea6f1a962fbde9ffc958f6410a1a314bad144a8d94ca0`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 2.3 MB (2303524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e98b23bbbf4643e90e1e1f1de9163921815c9df654e318ad0f0a3b246f549e5c`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 17.8 KB (17821 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-enterprise` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:f5e6d693e7a55762e165a4fe01e697919a473a6591cba1d87529be6d534e5b71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.3 MB (194288932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3901aa4aae8180e63fdbf09cff1f3cf5dfe5504fe0174f75d2aa0986e65f815c`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:17 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:17 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:17 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:17 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff220faaf8740b4daf457af6ff01f90ea04d126c9dd5ffc7c5b6f0d1b2a2056f`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 8.9 MB (8897780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7bf19b5f6b9af999770a736790f85fab95ed87606dddbbc72d06ccbe7e3c92`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 3.6 KB (3650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85eee001e377a8691d21feb8ab165d83aa5b37309f6a2296ff6501caf6a19385`  
		Last Modified: Wed, 02 Dec 2026 05:16:42 GMT  
		Size: 156.4 MB (156422457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36acf43c91318e75a1ffbe056452617302c2dca0d0eb27075f628e9bccc178d5`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 517.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bba347296e0cd33f6831d43a7c915555bc8da1243d3daab3e4dbe5c0fc8b58b`  
		Last Modified: Wed, 02 Dec 2026 05:16:39 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:4fbf6fe8bd47f4cb7f55e8be34f7d08c3969ce18189af67cdc7a0daa19bcb8ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6341641908f3b7f3948c22f69ff2d2c7acab3d3ad2fe75342f045c6f1317f36b`

```dockerfile
```

-	Layers:
	-	`sha256:b79f07d8547e0b3d13427f4a629da9947875fd320fd9219126ebc3838fcaed05`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 2.3 MB (2304606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab801446ef8b80389af659eedce1f967bd929c85932c72dc0e1fd6b06c03ee6d`  
		Last Modified: Wed, 02 Dec 2026 05:16:38 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json
