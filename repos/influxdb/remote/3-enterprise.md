## `influxdb:3-enterprise`

```console
$ docker pull influxdb@sha256:34698324591ed3c0fb671a1c91516e1b52ee8d7aa155718440ef9e827762baa0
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
$ docker pull influxdb@sha256:37dd7ee6d75bca32eb26dbcd60f58127abcedf4ceb8b37d79d7067df193cca9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.0 MB (192028463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35a2e861481321381c05fb4e56821c020190ab22088fec9ed75d0fc2f2a03bd7`
-	Entrypoint: `["\/usr\/bin\/entrypoint.sh"]`
-	Default Command: `["influxdb3","serve"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:07 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:44:07 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:45:23 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-enterprise-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:45:23 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:45:23 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:45:23 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:23 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a4f5691c028ddc4e317955753655d79c79194e047f62c78945382ac5de02e15`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 6.6 MB (6633976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b83100eb766438ab320d1dd645a69d6c3ddb564db8bff46e7a07c98dcd80f6a`  
		Last Modified: Wed, 16 Dec 2026 02:45:05 GMT  
		Size: 3.6 KB (3647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50010d1ccacd0d0359aad70c62098a3f1b375e62585b1091130723edf353621a`  
		Last Modified: Wed, 16 Dec 2026 02:46:16 GMT  
		Size: 156.4 MB (156422456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4bd5c69a0a7c69b43d996b1fbb9e0e3b7083acb7f55e41786a914c8e6ca04bd`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 518.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f0d1960f2238c6eb4eda40e1184426c0d357ccb3784e631000007c7897d3ec3`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-enterprise` - unknown; unknown

```console
$ docker pull influxdb@sha256:9593c6cd7e13a3fb12fb26e3a11eb07ed27539b4eea9ccee95acc26f54428a83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecadff889c430ff912c51a9df912d5cd0f0eb3851cb88017b178d7ba9f5ee21c`

```dockerfile
```

-	Layers:
	-	`sha256:b378425adac53c1310c179e74865e8563403a430f1ad6b0725e321e13b68d244`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 2.3 MB (2330433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2af1f9dfde926c08e82117f68e037878662012516f1d2ea95ad0699d8718c44`  
		Last Modified: Wed, 16 Dec 2026 02:46:12 GMT  
		Size: 18.0 KB (17970 bytes)  
		MIME: application/vnd.in-toto+json
