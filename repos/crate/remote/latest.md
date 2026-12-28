## `crate:latest`

```console
$ docker pull crate@sha256:a12f2f611533df936fb8deb4ae24891716eee6f9c4dba3d707cada6365d4dd16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:latest` - linux; amd64

```console
$ docker pull crate@sha256:fde0901bc468ccdf0f77e046bcc6522570624ab8ab17bd0bab745563e5727377
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **267.0 MB (266961485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99e355f2898df05da582b83cb99125e252493bfd498e2d04a745ae9d2fc2bf0f`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 28 Dec 2026 22:02:24 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 28 Dec 2026 22:02:39 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.4.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.4.tar.gz.asc crate-6.5.4.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.4.tar.gz.asc     && tar -xf crate-6.5.4.tar.gz -C /crate --strip-components=1     && rm crate-6.5.4.tar.gz # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 22:02:42 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 28 Dec 2026 22:02:42 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
VOLUME [/data]
# Mon, 28 Dec 2026 22:02:42 GMT
WORKDIR /data
# Mon, 28 Dec 2026 22:02:42 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 28 Dec 2026 22:02:42 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-12-23T11:06:46.180832+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.4
# Mon, 28 Dec 2026 22:02:42 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:02:42 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:753628974c055b35402ae54121f48997eeb81564ec5e2fff3dd18a8c40f820dc`  
		Last Modified: Mon, 28 Dec 2026 22:03:33 GMT  
		Size: 34.7 MB (34671284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f30529af0e44bba4d35404a08a2974a8398562c4db1bfe122c2638ba6b8b67a`  
		Last Modified: Mon, 28 Dec 2026 22:03:36 GMT  
		Size: 153.4 MB (153364755 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d96376a6b9c336cc2fb613af3c24e80c64818f46b401d00228aa6011b5872879`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 9.5 MB (9529321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec75730911c35771f5e8ae4c5ca76611c6462594703d331c0054d8eb5f366302`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad470d0f21bd7915f437effe5649a3e66152000377afb4561279f9e08d5f0f93`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 264.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c08769943fa49fc27832e9320deebc070a15df951955b7f88c3c58337813e57`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ff5ab6d42cc4cf405368e903da1eec74e1c3d1a765c0364d0518afedd8767a5`  
		Last Modified: Mon, 28 Dec 2026 22:03:35 GMT  
		Size: 504.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:1ada2f119483ada29415eda6ec4d8b0dd01965fae7bc2f4e2032618308968367
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6753907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bb9becf21a4470107778d3a1abad312fc0f8c6c5a9b454b08dfa14db2f8cea9`

```dockerfile
```

-	Layers:
	-	`sha256:6c855b976daccd0a45e56ee968a5d70cab1b2ce05734eb8c16e9ff2b719e4ad3`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 6.7 MB (6732267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6012e3e158fb71a05ef4a2cfc04bfe9a07f43e3af01fb0ee05b67ec822da4b74`  
		Last Modified: Mon, 28 Dec 2026 22:03:32 GMT  
		Size: 21.6 KB (21640 bytes)  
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
