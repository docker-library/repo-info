## `influxdb:3-core`

```console
$ docker pull influxdb@sha256:83e8e621f4dcbc3b34281dd9cc2af152476229071e0f0ee2d1ee5b55bb4c8abd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `influxdb:3-core` - linux; amd64

```console
$ docker pull influxdb@sha256:9788c9100e0b53a6510214f8891648a6e71b7e088810ba4aa7fda89e0cfc6004
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.7 MB (158748703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e152306936322fe91ba3cbd493cbbe8ffda984fb36c3cf908614fe1a8badfaf`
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
# Wed, 02 Dec 2026 05:16:01 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:07 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:07 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:07 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:07 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7510148516f448cf9596176bafda5b46b39a0c1eb744307d0bf7fce80002f15c`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 9.0 MB (9028608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891e6e2b1af31f941a9a46fb6a2f9d358d725a8827ca72ab3bb9469f36776924`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 3.7 KB (3651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0bfb520693e295fe41ee99bad1b858046c688fee02bbb38ed5f792cd9f1ae67`  
		Last Modified: Wed, 02 Dec 2026 05:16:29 GMT  
		Size: 119.9 MB (119921954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e96a11bf0cc53eb4010ba88550675d20cf61a87a3ae50a9dc17551013e30f3`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1854e89b93f6228168a88ecf8c3158d5fef5cdd9b18a36954e249233be9676`  
		Last Modified: Wed, 02 Dec 2026 05:16:27 GMT  
		Size: 150.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:2e7a46befc444a372d8a4212a5c0d1d2ff06109906c4232cde34bb3a2ccb8109
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55a6bd9ade8c84bfa5fb66f511c31b44b5f8ddb3040a0c7886e6efa1476d8a3`

```dockerfile
```

-	Layers:
	-	`sha256:89ca30b16176f5583c18aaf174d7982b8811e6e3be765faf0ebe433cdad68e98`  
		Last Modified: Wed, 02 Dec 2026 05:16:26 GMT  
		Size: 2.3 MB (2303476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed00f7912d90ec36c10fdf23e0ea28664cf5a3eb242ca21ec40c626665861396`  
		Last Modified: Wed, 02 Dec 2026 05:16:25 GMT  
		Size: 17.6 KB (17641 bytes)  
		MIME: application/vnd.in-toto+json

### `influxdb:3-core` - linux; arm64 variant v8

```console
$ docker pull influxdb@sha256:c71a9c14bcfb6a6a08164126a4bf458903083a3b7dbe082a480fdb230f043662
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.9 MB (145949415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb7dfc3b0ace764b78774a0ab594bf33fbb2626b6ae1bc0be25f5f7f6d7e33c6`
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
# Wed, 16 Dec 2026 02:43:59 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 16 Dec 2026 02:43:59 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 16 Dec 2026 02:45:06 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
USER influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 16 Dec 2026 02:45:06 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 16 Dec 2026 02:45:06 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 16 Dec 2026 02:45:06 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:06 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2d286738286288435f25dc25e5f7948db2b9d90673cc42a0ea98bed0cab9b5f`  
		Last Modified: Wed, 16 Dec 2026 02:44:51 GMT  
		Size: 6.6 MB (6633910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7709c3b5bd0a0312b2b90879e38953de5067f9eb02125f8f99063db1c3fca240`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 3.6 KB (3646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:453440a0a63ca41971eaab5902bca90816b2a30372e5a425599476e6671b1005`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 110.3 MB (110343475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5995bb7ef3921e33d79b8e0f0a92d47c3d15f52f1b15f82b898d4e6ebe7f05e6`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 519.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dee7e032c4fbf5a8950f53144d43e8e86351278c855e12534352764f402f061`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:6024996ad1aa58ce093f0626012771bd50a2d10f683e76f8beab701cc44bfe44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2348175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fca52b1cfec9212c76c2bf8d3dc77c689ff96e75e1358b3934d6969cae77306b`

```dockerfile
```

-	Layers:
	-	`sha256:16d208b32a5f6198ce985a729089da8a89d0ab4e4679440397a8d4211b167e9a`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 2.3 MB (2330385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a9d27dc44fcf1a09eb9b48e37c489092b2e22c27bdadcdf9ee1cdd6be8ee4a5d`  
		Last Modified: Wed, 16 Dec 2026 02:46:06 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json
