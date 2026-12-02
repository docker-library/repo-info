## `influxdb:3-core`

```console
$ docker pull influxdb@sha256:f8cd424eff20b584ce41b1ee72959261c4d1b700d2a97c0d21ff1b173b9b1b81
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
$ docker pull influxdb@sha256:d8547395d634f1146a7a031877853c6550ba05035f6305022c98af4ea3898a8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.2 MB (148209945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b357684b866b72215e7080111b65e32a7cd35b259e13cb38056b1e8c113716d3`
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
# Wed, 02 Dec 2026 05:15:54 GMT
RUN export DEBIAN_FRONTEND=noninteractive &&     apt-get update &&     apt-get install --no-install-recommends -y         ca-certificates         curl         gettext-base         gnupg         libssl3 &&     rm -rf /var/lib/apt/lists* # buildkit
# Wed, 02 Dec 2026 05:15:54 GMT
RUN groupadd --gid 1500 influxdb3 &&     useradd  --uid 1500 --gid influxdb3 --shell /bin/bash --create-home influxdb3 &&     mkdir -p /var/lib/influxdb3              /usr/lib/influxdb3              /plugins # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_VERSION=3.12.3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN case "$(dpkg --print-architecture)" in         amd64) ARCH=amd64 ;;         arm64) ARCH=arm64 ;;         *) echo 'Unsupported Architecture' ; exit 1 ;;     esac &&     curl -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"          -fsSLO "https://dl.influxdata.com/influxdb/releases/influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys         24C975CBA61A024EE1B631787C3D57159FC2F927 &&     gpg --batch --verify         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     tar --strip-components 1 -C /usr/lib/influxdb3 -xvf "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" &&     mv /usr/lib/influxdb3/influxdb3 /usr/bin/influxdb3 &&     chown -R influxdb3:influxdb3 /var/lib/influxdb3 /plugins &&     chown -R root:root /usr/lib/influxdb3 &&     rm  "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz.asc"         "influxdb3-core-${INFLUXDB_VERSION}_linux_${ARCH}.tar.gz" # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
COPY entrypoint.sh /usr/bin/entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
USER influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
RUN mkdir ~/.influxdb3 # buildkit
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_PLUGIN_DIR=/plugins
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_DATA_DIR=/home/influxdb3/.influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_SERVE_INVOCATION_METHOD=docker-hub
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB_IOX_DB_DIR=/var/lib/influxdb3
# Wed, 02 Dec 2026 05:16:01 GMT
ENV INFLUXDB3_LOG_FILTER=info
# Wed, 02 Dec 2026 05:16:01 GMT
EXPOSE map[8181/tcp:{}]
# Wed, 02 Dec 2026 05:16:01 GMT
ENTRYPOINT ["/usr/bin/entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:01 GMT
CMD ["influxdb3" "serve"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91feeb04cc7ead04eb70c7d42532e1bd6df99c158c659b6969c09ffa5ed1ffd6`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 8.9 MB (8897786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599e7d5aace1fe183ed1618ad3ae9bf23cfe49fa864c7ecc61c75e116e2d28af`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 3.7 KB (3652 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86f525d84b087666de4712c7971f36cbcbbfb983d1ce4916831440a28b18a3c5`  
		Last Modified: Wed, 02 Dec 2026 05:16:21 GMT  
		Size: 110.3 MB (110343463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c54ae4efe65f54fab1664a609165971c19af5d490d5d049d06d206fe4799308`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 516.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:211cb845a8c6b7b4b0eb93b8972d9fa392172ea0b023899b45d6aad83af740ce`  
		Last Modified: Wed, 02 Dec 2026 05:16:20 GMT  
		Size: 149.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `influxdb:3-core` - unknown; unknown

```console
$ docker pull influxdb@sha256:1028768b5e56a00ce229027cea90fd2206ea2c6a26f27b17e1ea2160290e9e6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2322348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ca70f51cf6018daab35c3acf9a541faf3b1eaf159246614a68f9d735ed01c2b`

```dockerfile
```

-	Layers:
	-	`sha256:0d7b6bcd967f8a24f9d0cb5647287e5adbeeb3828f9f3aecf46d227be391efc5`  
		Last Modified: Wed, 02 Dec 2026 05:16:19 GMT  
		Size: 2.3 MB (2304558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:909be11a0534968009ab6abe230aaa54fdf2ed46ff7503d49e8e1c0d65bfc297`  
		Last Modified: Wed, 02 Dec 2026 05:16:18 GMT  
		Size: 17.8 KB (17790 bytes)  
		MIME: application/vnd.in-toto+json
