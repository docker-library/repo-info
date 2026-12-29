## `crate:latest`

```console
$ docker pull crate@sha256:7cdd9c4134db19e51ef846d8fb064b0b942663859d92ccb8ec618e1be209fda8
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
$ docker pull crate@sha256:811c9dec611f9e9c984763c12370a7add215a01619022f136a14a9b1d90c0a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.6 MB (263610818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c6f2df63d1c7c8e6a20906953811ead10422efcf462cf738fda453eabcaaf37`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 28 Dec 2026 22:05:39 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 28 Dec 2026 22:05:45 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.4.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.4.tar.gz.asc crate-6.5.4.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.4.tar.gz.asc     && tar -xf crate-6.5.4.tar.gz -C /crate --strip-components=1     && rm crate-6.5.4.tar.gz # buildkit
# Mon, 28 Dec 2026 22:05:48 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 28 Dec 2026 22:05:48 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 22:05:48 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 28 Dec 2026 22:05:48 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 28 Dec 2026 22:05:48 GMT
VOLUME [/data]
# Mon, 28 Dec 2026 22:05:49 GMT
WORKDIR /data
# Mon, 28 Dec 2026 22:05:49 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 28 Dec 2026 22:05:49 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 28 Dec 2026 22:05:49 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 28 Dec 2026 22:05:49 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-12-23T11:06:46.180832+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.4
# Mon, 28 Dec 2026 22:05:49 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 28 Dec 2026 22:05:49 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 28 Dec 2026 22:05:49 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b75a46df49d1311a6417c07bbd65f8b9321776f75d38bec3880d3e676825d5e6`  
		Last Modified: Mon, 28 Dec 2026 22:06:41 GMT  
		Size: 34.6 MB (34580718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74301653c524c1cbe699b8ae704470a346f65e50740e9ef7f983c7deb365dfcd`  
		Last Modified: Mon, 28 Dec 2026 22:06:43 GMT  
		Size: 151.5 MB (151531111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2633e9e35777058f860d087a97dbac21ec670aaaee228c6a1678e31b9efdb59`  
		Last Modified: Mon, 28 Dec 2026 22:06:40 GMT  
		Size: 9.5 MB (9526642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1784f71def7f5e99173cc8714563562ee8843452530cb3f7a90808ce6a7291ec`  
		Last Modified: Mon, 28 Dec 2026 22:06:39 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd740f84e5bd7c8d3bf741886793969b70c183773603516b356f5af5afc5bdcb`  
		Last Modified: Mon, 28 Dec 2026 22:06:40 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06b8e2e738160301a274de301114648cc25a9aa5343822e7594e17b19c3a914f`  
		Last Modified: Mon, 28 Dec 2026 22:06:41 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f7ed49e0eba14b0933b71b92420daabe52f31bf2a001f3e23e57f5b4d921205`  
		Last Modified: Mon, 28 Dec 2026 22:06:42 GMT  
		Size: 506.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:d9720516134ddf77e69b97b0f4a660ccbc888a22ec8113c627585dcaaaeae961
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6751966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9486608ca4c640e9637f37eadd49d4a5b8e251fd1d82d0692c5f1aa49b335524`

```dockerfile
```

-	Layers:
	-	`sha256:51e60c2675acc7866734d27a454d826336290613aa620bab7dfdc651d64db87a`  
		Last Modified: Mon, 28 Dec 2026 22:06:39 GMT  
		Size: 6.7 MB (6730189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d21af8d094e0617c024c5f0d27b88d841acd1d6952f73831d31d94b0ac85684`  
		Last Modified: Mon, 28 Dec 2026 22:06:39 GMT  
		Size: 21.8 KB (21777 bytes)  
		MIME: application/vnd.in-toto+json
