## `crate:latest`

```console
$ docker pull crate@sha256:b8078f109e63aefa4aee6e462e226418f90c4fccc6dfdd45de7c454b05405af3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:latest` - linux; amd64

```console
$ docker pull crate@sha256:7b7dbf945304e16ea73bc2bacd2f26924042766edc3af26a60782f08ef6001a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **266.8 MB (266775347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb77b642d706ecfbaa2ea89464dc4dae89e414647bc4c1b7e186e83187e4a499`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 19:36:41 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 14 Dec 2026 19:36:47 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.3.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.3.tar.gz.asc crate-6.5.3.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.3.tar.gz.asc     && tar -xf crate-6.5.3.tar.gz -C /crate --strip-components=1     && rm crate-6.5.3.tar.gz # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 19:36:50 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 14 Dec 2026 19:36:50 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
VOLUME [/data]
# Mon, 14 Dec 2026 19:36:50 GMT
WORKDIR /data
# Mon, 14 Dec 2026 19:36:50 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 14 Dec 2026 19:36:50 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-12-09T12:10:09.918077+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.3
# Mon, 14 Dec 2026 19:36:50 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 14 Dec 2026 19:36:50 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 14 Dec 2026 19:36:50 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e8919895c2700a18936bb60e2d1effd154258feda7c309e2c1883be138e0c92`  
		Last Modified: Mon, 14 Dec 2026 19:37:14 GMT  
		Size: 34.0 MB (33953279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c502f4114e03c4e58746fbaacbc88338f3d2b0153457f881a76cd58ebcc448d`  
		Last Modified: Mon, 14 Dec 2026 19:37:17 GMT  
		Size: 153.4 MB (153364901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a550e8a4bd758077ea9af6ab06ee51708a02f18ed91305fe2f0ceceb3cceed`  
		Last Modified: Mon, 14 Dec 2026 19:37:12 GMT  
		Size: 10.1 MB (10061041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c680db648e796994bfcc89791de05451ef6716f652e719682783a08654b995`  
		Last Modified: Mon, 14 Dec 2026 19:37:11 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b386f2163fbfc5eae75187c4b2775f52a2849f91636bf15df1a0b972a58eea50`  
		Last Modified: Mon, 14 Dec 2026 19:37:13 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24d4d59329cb557c9641545a46d1901641781be79be8886387eb7ab8ad7a272e`  
		Last Modified: Mon, 14 Dec 2026 19:37:14 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174946ac24c63dc1e3fd366e491f553a5c90ca8388cadcab1260bd30b90bda91`  
		Last Modified: Mon, 14 Dec 2026 19:37:14 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:88aa49b44f9bb82338c2c41181ad03739ca6630bbbd714b5369836c5c2117e2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6613326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09d7c348bed80910612a6dd25a3a3fd2a586abadd3db241d5fe71fa67ffb6681`

```dockerfile
```

-	Layers:
	-	`sha256:7d95a7ae7dca73c35c21f4c4f76446e33e7fdb39bbf622ed242737e1b4a6488e`  
		Last Modified: Mon, 14 Dec 2026 19:37:12 GMT  
		Size: 6.6 MB (6591680 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c076f7039fe30e9021a6cfcbee60b807d700fdd631ea725e7e524cccff0bab0f`  
		Last Modified: Mon, 14 Dec 2026 19:37:11 GMT  
		Size: 21.6 KB (21646 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:latest` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:31945d2973e384b244908e142704700037c76b58d275a921dbf4207789a19036
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263415734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c50a34f238b53610220543dff9b0d16487d368a73a50e90d3da0732736476dc9`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 19:37:06 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 14 Dec 2026 19:37:21 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.3.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.3.tar.gz.asc crate-6.5.3.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.3.tar.gz.asc     && tar -xf crate-6.5.3.tar.gz -C /crate --strip-components=1     && rm crate-6.5.3.tar.gz # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 19:37:24 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 14 Dec 2026 19:37:24 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
VOLUME [/data]
# Mon, 14 Dec 2026 19:37:24 GMT
WORKDIR /data
# Mon, 14 Dec 2026 19:37:24 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 14 Dec 2026 19:37:24 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-12-09T12:10:09.918077+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.3
# Mon, 14 Dec 2026 19:37:24 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 14 Dec 2026 19:37:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 14 Dec 2026 19:37:24 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f73a32622ee879cdb55b414410b50a48891b362888cebb3761e29f0fab2a382`  
		Last Modified: Mon, 14 Dec 2026 19:37:46 GMT  
		Size: 33.9 MB (33854456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ec17360df3c09e22ec55cbb4e4ed1cf5694fd85665b6a85615911bafa7b91de`  
		Last Modified: Mon, 14 Dec 2026 19:37:49 GMT  
		Size: 151.5 MB (151525971 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f0713e02e6ace75173028a3f32e82d30ed56086d512bc8e0e5c479a69e3d49`  
		Last Modified: Mon, 14 Dec 2026 19:37:45 GMT  
		Size: 10.1 MB (10062959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b6af4d5d42e994a99647dbbf9a2fa2efb64a82382ee6b2ea26682447b9b65c`  
		Last Modified: Mon, 14 Dec 2026 19:37:45 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09dbff01feb66e1af3610e619289ac02b78cb0820bc8dd28be7c6d9abbc7cbc8`  
		Last Modified: Mon, 14 Dec 2026 19:37:46 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eb59518029cb38f86266970dee8349acd3032624812cbda136906fb14227c51`  
		Last Modified: Mon, 14 Dec 2026 19:37:47 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fdf86891ea6edcf0e18289152422c3f8ee343ac47f8b1b4963ecd47374548b`  
		Last Modified: Mon, 14 Dec 2026 19:37:47 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:704f755a592ce21bc37f610370b17b2bed47c82ea05ca696a6f2362105bc57d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6611385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35b5af3aa7678cf67d27d7de5a4aa288648c181fe34f6411ea152906aa357653`

```dockerfile
```

-	Layers:
	-	`sha256:5e56b43c51541b049179ec538fb2bb47c10918cd3fbef349771f0603bb399fac`  
		Last Modified: Mon, 14 Dec 2026 19:37:45 GMT  
		Size: 6.6 MB (6589602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00d634b6cf8a0e6637b104fbef819bb7741121ab551c077ed01e326c119326c6`  
		Last Modified: Mon, 14 Dec 2026 19:37:45 GMT  
		Size: 21.8 KB (21783 bytes)  
		MIME: application/vnd.in-toto+json
