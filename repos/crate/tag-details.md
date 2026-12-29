<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `crate`

-	[`crate:6.2`](#crate62)
-	[`crate:6.2.12`](#crate6212)
-	[`crate:6.3`](#crate63)
-	[`crate:6.3.8`](#crate638)
-	[`crate:6.4`](#crate64)
-	[`crate:6.4.8`](#crate648)
-	[`crate:6.5`](#crate65)
-	[`crate:6.5.4`](#crate654)
-	[`crate:latest`](#cratelatest)

## `crate:6.2`

```console
$ docker pull crate@sha256:17c3ecd13dcd7b3d1c778863fd86b2f2466735b741bf0206df1387f99addc2c4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.2` - linux; amd64

```console
$ docker pull crate@sha256:1e7cb805166b3107a4e1b9bd5877721889122e9c2f30b7ea0ec350fd495a7c7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.0 MB (250008807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776a8f79dd70ee758a84100c8baf1cf7c45179311b6c462c1a31f38c0ca4e97`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:51 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:48 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.2.12.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.2.12.tar.gz.asc crate-6.2.12.tar.gz     && rm -rf "$GNUPGHOME" crate-6.2.12.tar.gz.asc     && tar -xf crate-6.2.12.tar.gz -C /crate --strip-components=1     && rm crate-6.2.12.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:51 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:51 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:51 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:51 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:51 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:40:36.199929+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.2.12
# Mon, 30 Nov 2026 19:40:51 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:51 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff814a56845144a98753a767498c52dfb08e7ef1904f63d01cf828c081e69cfb`  
		Last Modified: Mon, 30 Nov 2026 19:40:23 GMT  
		Size: 19.0 MB (18994683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:192435dcfb446cfd7276e40ddc54db10472e55b7f36250e5eb26500f5ab0ebeb`  
		Last Modified: Mon, 30 Nov 2026 19:41:13 GMT  
		Size: 151.6 MB (151576921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258dad2ad5b08732529139aae70a4fe21e3a9aefbcc0ae0e2b6e48f31b58aa80`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 10.0 MB (10041080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f2c371ee878e6985cf70a02bab31d464a2f8a3a05dc8388b592d609bff278a`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc085d69297cbabc60afa03db5f8529df4400726d383b1aadb2c9d63de86956`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 264.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3785ffffce1766a8d24a287bf3778d2e657242c7952c0a63311daef7a888df9`  
		Last Modified: Mon, 30 Nov 2026 19:41:10 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e8f653f1d66752d6a28d241eddb22760db84a4ccfeab1537c7bf0a4c7dd1acf`  
		Last Modified: Mon, 30 Nov 2026 19:41:10 GMT  
		Size: 504.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.2` - unknown; unknown

```console
$ docker pull crate@sha256:474c31dbe65d104aa11fdb3292944aa3d71a1b520c88ad9dc0cdd05383fbc162
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6664889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:316332bb53710c85e3ebedf14280619b612dadffe8e084c8ff515ca889e56b29`

```dockerfile
```

-	Layers:
	-	`sha256:8634927ec5720914a80a659a2b542cdbcb71512862cc6d7d6012fd6f32f54bd0`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 6.6 MB (6643523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104f0647a833506d2df59f3671b2f5a34316ce4d8e4bf457e17c47092e7402ae`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 21.4 KB (21366 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.2` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:a0843b46fe923f6ba73e9d5686d11b2636469e09bf28c7c6f29d0bc036992b52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.5 MB (246545353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74dc7f651c67d15943a5dfe117a85cb0849cf91c79b7b7c0f9b2400b03211e23`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:22 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:29 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.2.12.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.2.12.tar.gz.asc crate-6.2.12.tar.gz     && rm -rf "$GNUPGHOME" crate-6.2.12.tar.gz.asc     && tar -xf crate-6.2.12.tar.gz -C /crate --strip-components=1     && rm crate-6.2.12.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:32 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:32 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:32 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:32 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:32 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:40:36.199929+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.2.12
# Mon, 30 Nov 2026 19:40:32 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:32 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:800e42c648538b71a756971064c83cd2be916015ac3e9de25ba0c77fe42ab5e6`  
		Last Modified: Mon, 30 Nov 2026 19:40:04 GMT  
		Size: 19.0 MB (19030455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57e6cd249cef29943ebc778f030c1219842b08d0ab3f9d3640bdc32eb09f377`  
		Last Modified: Mon, 30 Nov 2026 19:40:54 GMT  
		Size: 149.5 MB (149501906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856e1960cb1e2d21b83862885afe823a580cbebd7f82b6c0588db19ed99f74aa`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 10.0 MB (10040644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d70f49cab9600a17ed304caefefaeef0ee3a2a3e31f7222f278c6f2d9c4f79`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c882fe8934dcecf9919475f6ff638be5593cdef0d73ae5275a1d4b2fdbee59c`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:407a1cac32945191a02a48b99f19f3a0d08621663e8b7d11db83790106c145d6`  
		Last Modified: Mon, 30 Nov 2026 19:40:52 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf445fc8a9f8deee839d799cf0b1deef1f7ca811ca534de68ccd642c0ac1d05`  
		Last Modified: Mon, 30 Nov 2026 19:40:52 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.2` - unknown; unknown

```console
$ docker pull crate@sha256:e69f25ae4ee43c083ace8dc9936213009aa3b17ac3eda924a427e664b726b6ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6662926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e29d353de4e3090c7927581c80c72aadce28817c7c8ae9fb84904a63bfb456eb`

```dockerfile
```

-	Layers:
	-	`sha256:9dbb8d6fd111c4eca5e040d392da2a1c2c0e3444c13263ce3ffeed055ebbf241`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 6.6 MB (6641435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6dd5cbd6aec83ba7928cfd57af40b2495cbbc898f5c4ac274b20c6bfa704bd`  
		Last Modified: Mon, 30 Nov 2026 19:40:50 GMT  
		Size: 21.5 KB (21491 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.2.12`

```console
$ docker pull crate@sha256:17c3ecd13dcd7b3d1c778863fd86b2f2466735b741bf0206df1387f99addc2c4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.2.12` - linux; amd64

```console
$ docker pull crate@sha256:1e7cb805166b3107a4e1b9bd5877721889122e9c2f30b7ea0ec350fd495a7c7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.0 MB (250008807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776a8f79dd70ee758a84100c8baf1cf7c45179311b6c462c1a31f38c0ca4e97`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:51 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:48 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.2.12.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.2.12.tar.gz.asc crate-6.2.12.tar.gz     && rm -rf "$GNUPGHOME" crate-6.2.12.tar.gz.asc     && tar -xf crate-6.2.12.tar.gz -C /crate --strip-components=1     && rm crate-6.2.12.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:51 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:51 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:51 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:51 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:51 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:40:36.199929+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.2.12
# Mon, 30 Nov 2026 19:40:51 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:51 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:51 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff814a56845144a98753a767498c52dfb08e7ef1904f63d01cf828c081e69cfb`  
		Last Modified: Mon, 30 Nov 2026 19:40:23 GMT  
		Size: 19.0 MB (18994683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:192435dcfb446cfd7276e40ddc54db10472e55b7f36250e5eb26500f5ab0ebeb`  
		Last Modified: Mon, 30 Nov 2026 19:41:13 GMT  
		Size: 151.6 MB (151576921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258dad2ad5b08732529139aae70a4fe21e3a9aefbcc0ae0e2b6e48f31b58aa80`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 10.0 MB (10041080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f2c371ee878e6985cf70a02bab31d464a2f8a3a05dc8388b592d609bff278a`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc085d69297cbabc60afa03db5f8529df4400726d383b1aadb2c9d63de86956`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 264.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3785ffffce1766a8d24a287bf3778d2e657242c7952c0a63311daef7a888df9`  
		Last Modified: Mon, 30 Nov 2026 19:41:10 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e8f653f1d66752d6a28d241eddb22760db84a4ccfeab1537c7bf0a4c7dd1acf`  
		Last Modified: Mon, 30 Nov 2026 19:41:10 GMT  
		Size: 504.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.2.12` - unknown; unknown

```console
$ docker pull crate@sha256:474c31dbe65d104aa11fdb3292944aa3d71a1b520c88ad9dc0cdd05383fbc162
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6664889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:316332bb53710c85e3ebedf14280619b612dadffe8e084c8ff515ca889e56b29`

```dockerfile
```

-	Layers:
	-	`sha256:8634927ec5720914a80a659a2b542cdbcb71512862cc6d7d6012fd6f32f54bd0`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 6.6 MB (6643523 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104f0647a833506d2df59f3671b2f5a34316ce4d8e4bf457e17c47092e7402ae`  
		Last Modified: Mon, 30 Nov 2026 19:41:09 GMT  
		Size: 21.4 KB (21366 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.2.12` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:a0843b46fe923f6ba73e9d5686d11b2636469e09bf28c7c6f29d0bc036992b52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.5 MB (246545353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74dc7f651c67d15943a5dfe117a85cb0849cf91c79b7b7c0f9b2400b03211e23`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:22 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:29 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.2.12.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.2.12.tar.gz.asc crate-6.2.12.tar.gz     && rm -rf "$GNUPGHOME" crate-6.2.12.tar.gz.asc     && tar -xf crate-6.2.12.tar.gz -C /crate --strip-components=1     && rm crate-6.2.12.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:32 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:32 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:32 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:32 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:32 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:40:36.199929+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.2.12
# Mon, 30 Nov 2026 19:40:32 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:32 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:32 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:800e42c648538b71a756971064c83cd2be916015ac3e9de25ba0c77fe42ab5e6`  
		Last Modified: Mon, 30 Nov 2026 19:40:04 GMT  
		Size: 19.0 MB (19030455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57e6cd249cef29943ebc778f030c1219842b08d0ab3f9d3640bdc32eb09f377`  
		Last Modified: Mon, 30 Nov 2026 19:40:54 GMT  
		Size: 149.5 MB (149501906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:856e1960cb1e2d21b83862885afe823a580cbebd7f82b6c0588db19ed99f74aa`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 10.0 MB (10040644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d70f49cab9600a17ed304caefefaeef0ee3a2a3e31f7222f278c6f2d9c4f79`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c882fe8934dcecf9919475f6ff638be5593cdef0d73ae5275a1d4b2fdbee59c`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:407a1cac32945191a02a48b99f19f3a0d08621663e8b7d11db83790106c145d6`  
		Last Modified: Mon, 30 Nov 2026 19:40:52 GMT  
		Size: 954.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf445fc8a9f8deee839d799cf0b1deef1f7ca811ca534de68ccd642c0ac1d05`  
		Last Modified: Mon, 30 Nov 2026 19:40:52 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.2.12` - unknown; unknown

```console
$ docker pull crate@sha256:e69f25ae4ee43c083ace8dc9936213009aa3b17ac3eda924a427e664b726b6ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6662926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e29d353de4e3090c7927581c80c72aadce28817c7c8ae9fb84904a63bfb456eb`

```dockerfile
```

-	Layers:
	-	`sha256:9dbb8d6fd111c4eca5e040d392da2a1c2c0e3444c13263ce3ffeed055ebbf241`  
		Last Modified: Mon, 30 Nov 2026 19:40:51 GMT  
		Size: 6.6 MB (6641435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6dd5cbd6aec83ba7928cfd57af40b2495cbbc898f5c4ac274b20c6bfa704bd`  
		Last Modified: Mon, 30 Nov 2026 19:40:50 GMT  
		Size: 21.5 KB (21491 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.3`

```console
$ docker pull crate@sha256:76d0938c012ffff7056e32c243c240a92741f2105f53150342175f3e20251328
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.3` - linux; amd64

```console
$ docker pull crate@sha256:932816b8255ed9a22b19a8d758cdd103e76718ca6d50f673dbd913f38cc1547d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.4 MB (247427945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c0b14b519d9adece0a9fd036c42d8d4bde480519c217de51d5ff316ef505aef`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:31 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:41:47 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.3.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.3.8.tar.gz.asc crate-6.3.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.3.8.tar.gz.asc     && tar -xf crate-6.3.8.tar.gz -C /crate --strip-components=1     && rm crate-6.3.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:50 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:41:50 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:41:50 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:41:50 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:00:19.939300+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.3.8
# Mon, 30 Nov 2026 19:41:50 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:41:50 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e651c16e2d68872e42704a5023ab11340e7aba0840b8a689ac76b1512c465861`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 19.0 MB (18994870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cab034847ec57a0d993299763f7272f04f0eedfebd88e2ae0946aab23d133d6f`  
		Last Modified: Mon, 30 Nov 2026 19:42:10 GMT  
		Size: 149.0 MB (148995799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8878fefee59185f5e3ddfe0f2e69bcb1381a9c6b28a222219537f6b97c4e3528`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 10.0 MB (10041151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:181f2ea1f502e6965893c1cc3b72f0a9d127c5c4aae9a46614d92ea7dbbc7e46`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e91ddf4b1a038011de5668866b51ab037992640bfba004c4056164f2462d1bd9`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3967d7ac7e909060e5f5ae6f9f164597983123b168f4ea113896881a020d9809`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7accef7d81fdbcca5ced7accc9f3c95c4e4228368d19e5088a576820dce92e`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.3` - unknown; unknown

```console
$ docker pull crate@sha256:ebb7d40153c584659fffd81bdc2b741c18c12a4139b7604d73aa34c05404f22b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6614289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe361b208dcadac098e2a9674123c3ecaa317c3d1a195e950786b7c1e5f7c6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c623f214ba2d5e254f1f61cda8435ab2e58d54554fee6442de45031d90ff8c26`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 6.6 MB (6592940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c617c041c478bc78651e1134b808f158e7269ef799b330ee5987a453e6b219f9`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 21.3 KB (21349 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.3` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:46a22fa51268356211219cfa150c122f65bfcb0d41343f9073f8aadb3c73ac7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243681722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ec93f15e55c16adb86c85c739365dcb50aefb5c557639ae64147e34b5db2b5e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:22 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:39 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.3.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.3.8.tar.gz.asc crate-6.3.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.3.8.tar.gz.asc     && tar -xf crate-6.3.8.tar.gz -C /crate --strip-components=1     && rm crate-6.3.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:43 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:43 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:43 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:43 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:43 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:00:19.939300+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.3.8
# Mon, 30 Nov 2026 19:40:43 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:43 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ae2eb4d01f1984f09388cf9d4f40fea750b58a3ee4928d17fcbc91ccb74974b`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 19.0 MB (19030474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1492a30c961b60dd2423972d6331f4db7339a39af8ff0c6d4d8919a56f36ae`  
		Last Modified: Mon, 30 Nov 2026 19:41:05 GMT  
		Size: 146.6 MB (146638307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fe32365abf6c9809372d05d5fe3542cfddf5705d4a44d17d66600276a9ef284`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 10.0 MB (10040598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49fe01da54d12798e3744ac50a70c271fabb7044c13b8c8a42c2e6dcff2ad9ec`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dca6f0a5c32087559c16bfbb34ec02add117cd62ae2f77004c13c9c0bf2ccd5`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbc367b5f5e42262b21ccbd75d862eef566e3589b822dde23b8706c95e2efe55`  
		Last Modified: Mon, 30 Nov 2026 19:41:04 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0b5524b4411e1fb8971771809db18530e6b256eaa1c89af08eafc147ce83bb`  
		Last Modified: Mon, 30 Nov 2026 19:41:04 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.3` - unknown; unknown

```console
$ docker pull crate@sha256:901cb96e5508be1feed92737eec493d83676fab1a30b6f7b4c822e2ee8c75961
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6612326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:320a78e5bc274e552c3a8a8f9b9829704907d17be14fc976bcc6e9bb5a4cdc06`

```dockerfile
```

-	Layers:
	-	`sha256:0cea828f29ce1b9e97b3eb8e47424bc3ad79194de8fca92736e540cf6eb83e0d`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 6.6 MB (6590852 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c5b98ea2dbc3be60b16766074c27c940164599bb5fb6da5af76095114405d98`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 21.5 KB (21474 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.3.8`

```console
$ docker pull crate@sha256:76d0938c012ffff7056e32c243c240a92741f2105f53150342175f3e20251328
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.3.8` - linux; amd64

```console
$ docker pull crate@sha256:932816b8255ed9a22b19a8d758cdd103e76718ca6d50f673dbd913f38cc1547d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.4 MB (247427945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c0b14b519d9adece0a9fd036c42d8d4bde480519c217de51d5ff316ef505aef`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:31 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:41:47 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.3.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.3.8.tar.gz.asc crate-6.3.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.3.8.tar.gz.asc     && tar -xf crate-6.3.8.tar.gz -C /crate --strip-components=1     && rm crate-6.3.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:50 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:41:50 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:41:50 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:41:50 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:00:19.939300+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.3.8
# Mon, 30 Nov 2026 19:41:50 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:41:50 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e651c16e2d68872e42704a5023ab11340e7aba0840b8a689ac76b1512c465861`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 19.0 MB (18994870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cab034847ec57a0d993299763f7272f04f0eedfebd88e2ae0946aab23d133d6f`  
		Last Modified: Mon, 30 Nov 2026 19:42:10 GMT  
		Size: 149.0 MB (148995799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8878fefee59185f5e3ddfe0f2e69bcb1381a9c6b28a222219537f6b97c4e3528`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 10.0 MB (10041151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:181f2ea1f502e6965893c1cc3b72f0a9d127c5c4aae9a46614d92ea7dbbc7e46`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e91ddf4b1a038011de5668866b51ab037992640bfba004c4056164f2462d1bd9`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3967d7ac7e909060e5f5ae6f9f164597983123b168f4ea113896881a020d9809`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7accef7d81fdbcca5ced7accc9f3c95c4e4228368d19e5088a576820dce92e`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.3.8` - unknown; unknown

```console
$ docker pull crate@sha256:ebb7d40153c584659fffd81bdc2b741c18c12a4139b7604d73aa34c05404f22b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6614289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe361b208dcadac098e2a9674123c3ecaa317c3d1a195e950786b7c1e5f7c6c2`

```dockerfile
```

-	Layers:
	-	`sha256:c623f214ba2d5e254f1f61cda8435ab2e58d54554fee6442de45031d90ff8c26`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 6.6 MB (6592940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c617c041c478bc78651e1134b808f158e7269ef799b330ee5987a453e6b219f9`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 21.3 KB (21349 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.3.8` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:46a22fa51268356211219cfa150c122f65bfcb0d41343f9073f8aadb3c73ac7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243681722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ec93f15e55c16adb86c85c739365dcb50aefb5c557639ae64147e34b5db2b5e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:22 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:39 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.3.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.3.8.tar.gz.asc crate-6.3.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.3.8.tar.gz.asc     && tar -xf crate-6.3.8.tar.gz -C /crate --strip-components=1     && rm crate-6.3.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:43 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:43 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:43 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:43 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:43 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T17:00:19.939300+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.3.8
# Mon, 30 Nov 2026 19:40:43 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:43 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:43 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ae2eb4d01f1984f09388cf9d4f40fea750b58a3ee4928d17fcbc91ccb74974b`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 19.0 MB (19030474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1492a30c961b60dd2423972d6331f4db7339a39af8ff0c6d4d8919a56f36ae`  
		Last Modified: Mon, 30 Nov 2026 19:41:05 GMT  
		Size: 146.6 MB (146638307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fe32365abf6c9809372d05d5fe3542cfddf5705d4a44d17d66600276a9ef284`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 10.0 MB (10040598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49fe01da54d12798e3744ac50a70c271fabb7044c13b8c8a42c2e6dcff2ad9ec`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dca6f0a5c32087559c16bfbb34ec02add117cd62ae2f77004c13c9c0bf2ccd5`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbc367b5f5e42262b21ccbd75d862eef566e3589b822dde23b8706c95e2efe55`  
		Last Modified: Mon, 30 Nov 2026 19:41:04 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d0b5524b4411e1fb8971771809db18530e6b256eaa1c89af08eafc147ce83bb`  
		Last Modified: Mon, 30 Nov 2026 19:41:04 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.3.8` - unknown; unknown

```console
$ docker pull crate@sha256:901cb96e5508be1feed92737eec493d83676fab1a30b6f7b4c822e2ee8c75961
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6612326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:320a78e5bc274e552c3a8a8f9b9829704907d17be14fc976bcc6e9bb5a4cdc06`

```dockerfile
```

-	Layers:
	-	`sha256:0cea828f29ce1b9e97b3eb8e47424bc3ad79194de8fca92736e540cf6eb83e0d`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 6.6 MB (6590852 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c5b98ea2dbc3be60b16766074c27c940164599bb5fb6da5af76095114405d98`  
		Last Modified: Mon, 30 Nov 2026 19:41:02 GMT  
		Size: 21.5 KB (21474 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.4`

```console
$ docker pull crate@sha256:d6dc58f62283ea39817f9cf04ef96e94d868236cc761248ec0b9152cc9897bf9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.4` - linux; amd64

```console
$ docker pull crate@sha256:28dd2b3dd2b50b060a0cab6903e5bb4eb206240cca3f7e6840534f02c3ac17c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.7 MB (247706303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5c201214a80fb00f3b2b411a60561cadab3e358f736810f30dfc0d511426b50`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:32 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:41:47 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.4.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.4.8.tar.gz.asc crate-6.4.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.4.8.tar.gz.asc     && tar -xf crate-6.4.8.tar.gz -C /crate --strip-components=1     && rm crate-6.4.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:50 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:41:50 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:41:50 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:41:50 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T15:43:29.091284+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.4.8
# Mon, 30 Nov 2026 19:41:51 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:41:51 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:41:51 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78f1a545a2a7709fa13640a5c66b327b3d73bd496bb640526fc195f457fca908`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 19.0 MB (18994717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb0b877d63459b976138f770229c0df270183b221ff2bc97cc9dd5f659b98bd`  
		Last Modified: Mon, 30 Nov 2026 19:42:12 GMT  
		Size: 149.3 MB (149274324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b615ea341124b79b6b8721493b5095cf2a604c45f499564856ec579e39568b0`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 10.0 MB (10041137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:181f2ea1f502e6965893c1cc3b72f0a9d127c5c4aae9a46614d92ea7dbbc7e46`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e661ae228ee47eb7edb0bdc8a16251d0924c6d147bdaa073788863f3d8b55f`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:657871243dd200cf598305ef2431398b4e8d8243cef65d08bf1acc849a11ba1e`  
		Last Modified: Mon, 30 Nov 2026 19:42:10 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7accef7d81fdbcca5ced7accc9f3c95c4e4228368d19e5088a576820dce92e`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.4` - unknown; unknown

```console
$ docker pull crate@sha256:e3f1187a1e8e4b8aa50332c03132346978ff4725b286e50ed14cebec7b1261bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6615801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d815d127be10818715c46e7ae5aa72f838b9e3aeee0c20243901151f1363682`

```dockerfile
```

-	Layers:
	-	`sha256:a17fdf2d9e7facfe8409c9ea930c2f2cdea6ccf9a18d29e630c7b04eac98ae87`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 6.6 MB (6594451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4601737afb720754f36eb08b85fa20b525069d2a6898a1ea3209dc848e0c6870`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 21.4 KB (21350 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.4` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:3d8091d22c311a28bea65d3a5e445d1371b02d16101683b5340b41c09f9006c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.0 MB (243960897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49a94c8c7c78a4f9daf2b13f1acb86768c47ee006c3a8f9a77e9a62ea756bc35`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:21 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:37 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.4.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.4.8.tar.gz.asc crate-6.4.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.4.8.tar.gz.asc     && tar -xf crate-6.4.8.tar.gz -C /crate --strip-components=1     && rm crate-6.4.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:40 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:40 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:40 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:40 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:40 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T15:43:29.091284+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.4.8
# Mon, 30 Nov 2026 19:40:40 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:40 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d3bbd282176d0194e41967d43f236e6beb8ee401087ad566f65a738b7d07c3`  
		Last Modified: Mon, 30 Nov 2026 19:41:00 GMT  
		Size: 19.0 MB (19030390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0774f0f551555f9f92be89ddd6832126e8c944b5adb44da27d2dfb3817bfd668`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 146.9 MB (146917657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3e6f035f8d2c99cd60dd0512ae712d2e053237c66fc9b6f0ad2906cd992666`  
		Last Modified: Mon, 30 Nov 2026 19:41:00 GMT  
		Size: 10.0 MB (10040505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8d4e417d4ef858f29cb69feb8f61691dcc5c91defc18e9278ea4279b18d22e`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a03ecc423e7ebbd24234b85bf70683f028512def2acded2cae2812672520a2d`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b1842206a0eae532e150f18a6349248305cb549f7718ef910b692980aec3055`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74143bc58f50dd8552975753456e5e7fc273289ac21e652b849c97113e0a3dcd`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.4` - unknown; unknown

```console
$ docker pull crate@sha256:dd1a5a98951f9886685a9b7250f18bc03252701e94c15c71983a9ae5a94b0cb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6613838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9d1c3679d49fea3a1df440541b474604774b0214e47ca3de62506e9928727dc`

```dockerfile
```

-	Layers:
	-	`sha256:dc3f29a3381803f7b2ff798e04ce9a7e7d6c3208dd43178a7d9b0e172bd1c2c5`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 6.6 MB (6592363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a32464dd51df19a6db12cbf7696b7b9b636b481c3f4391f8bb25ceb1c3cb6bf`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 21.5 KB (21475 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.4.8`

```console
$ docker pull crate@sha256:d6dc58f62283ea39817f9cf04ef96e94d868236cc761248ec0b9152cc9897bf9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.4.8` - linux; amd64

```console
$ docker pull crate@sha256:28dd2b3dd2b50b060a0cab6903e5bb4eb206240cca3f7e6840534f02c3ac17c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **247.7 MB (247706303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5c201214a80fb00f3b2b411a60561cadab3e358f736810f30dfc0d511426b50`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:32 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:41:47 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.4.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.4.8.tar.gz.asc crate-6.4.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.4.8.tar.gz.asc     && tar -xf crate-6.4.8.tar.gz -C /crate --strip-components=1     && rm crate-6.4.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:50 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:41:50 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:41:50 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:41:50 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:41:50 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T15:43:29.091284+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.4.8
# Mon, 30 Nov 2026 19:41:51 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:41:51 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:41:51 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:9e958ed8e511d2f9d2c9c7fe64d7300ea92a292244ec8702df311ba1c7647e00`  
		Last Modified: Mon, 16 Nov 2026 17:36:51 GMT  
		Size: 69.4 MB (69394245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78f1a545a2a7709fa13640a5c66b327b3d73bd496bb640526fc195f457fca908`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 19.0 MB (18994717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edb0b877d63459b976138f770229c0df270183b221ff2bc97cc9dd5f659b98bd`  
		Last Modified: Mon, 30 Nov 2026 19:42:12 GMT  
		Size: 149.3 MB (149274324 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b615ea341124b79b6b8721493b5095cf2a604c45f499564856ec579e39568b0`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 10.0 MB (10041137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:181f2ea1f502e6965893c1cc3b72f0a9d127c5c4aae9a46614d92ea7dbbc7e46`  
		Last Modified: Mon, 30 Nov 2026 19:42:07 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e661ae228ee47eb7edb0bdc8a16251d0924c6d147bdaa073788863f3d8b55f`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:657871243dd200cf598305ef2431398b4e8d8243cef65d08bf1acc849a11ba1e`  
		Last Modified: Mon, 30 Nov 2026 19:42:10 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7accef7d81fdbcca5ced7accc9f3c95c4e4228368d19e5088a576820dce92e`  
		Last Modified: Mon, 30 Nov 2026 19:42:09 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.4.8` - unknown; unknown

```console
$ docker pull crate@sha256:e3f1187a1e8e4b8aa50332c03132346978ff4725b286e50ed14cebec7b1261bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6615801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d815d127be10818715c46e7ae5aa72f838b9e3aeee0c20243901151f1363682`

```dockerfile
```

-	Layers:
	-	`sha256:a17fdf2d9e7facfe8409c9ea930c2f2cdea6ccf9a18d29e630c7b04eac98ae87`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 6.6 MB (6594451 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4601737afb720754f36eb08b85fa20b525069d2a6898a1ea3209dc848e0c6870`  
		Last Modified: Mon, 30 Nov 2026 19:42:08 GMT  
		Size: 21.4 KB (21350 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:6.4.8` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:3d8091d22c311a28bea65d3a5e445d1371b02d16101683b5340b41c09f9006c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.0 MB (243960897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49a94c8c7c78a4f9daf2b13f1acb86768c47ee006c3a8f9a77e9a62ea756bc35`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:21 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:40:37 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.4.8.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.4.8.tar.gz.asc crate-6.4.8.tar.gz     && rm -rf "$GNUPGHOME" crate-6.4.8.tar.gz.asc     && tar -xf crate-6.4.8.tar.gz -C /crate --strip-components=1     && rm crate-6.4.8.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:40 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:40 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:40 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:40 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:40 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T15:43:29.091284+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.4.8
# Mon, 30 Nov 2026 19:40:40 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:40 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:40 GMT
CMD ["crate"]
```

-	Layers:
	-	`sha256:31989d1c8aef0e5abdf91d088487aa9591087c7261c72f10511cbe27660133c8`  
		Last Modified: Mon, 16 Nov 2026 17:37:10 GMT  
		Size: 68.0 MB (67970468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d3bbd282176d0194e41967d43f236e6beb8ee401087ad566f65a738b7d07c3`  
		Last Modified: Mon, 30 Nov 2026 19:41:00 GMT  
		Size: 19.0 MB (19030390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0774f0f551555f9f92be89ddd6832126e8c944b5adb44da27d2dfb3817bfd668`  
		Last Modified: Mon, 30 Nov 2026 19:41:03 GMT  
		Size: 146.9 MB (146917657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3e6f035f8d2c99cd60dd0512ae712d2e053237c66fc9b6f0ad2906cd992666`  
		Last Modified: Mon, 30 Nov 2026 19:41:00 GMT  
		Size: 10.0 MB (10040505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8d4e417d4ef858f29cb69feb8f61691dcc5c91defc18e9278ea4279b18d22e`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a03ecc423e7ebbd24234b85bf70683f028512def2acded2cae2812672520a2d`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b1842206a0eae532e150f18a6349248305cb549f7718ef910b692980aec3055`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74143bc58f50dd8552975753456e5e7fc273289ac21e652b849c97113e0a3dcd`  
		Last Modified: Mon, 30 Nov 2026 19:41:01 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:6.4.8` - unknown; unknown

```console
$ docker pull crate@sha256:dd1a5a98951f9886685a9b7250f18bc03252701e94c15c71983a9ae5a94b0cb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6613838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9d1c3679d49fea3a1df440541b474604774b0214e47ca3de62506e9928727dc`

```dockerfile
```

-	Layers:
	-	`sha256:dc3f29a3381803f7b2ff798e04ce9a7e7d6c3208dd43178a7d9b0e172bd1c2c5`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 6.6 MB (6592363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a32464dd51df19a6db12cbf7696b7b9b636b481c3f4391f8bb25ceb1c3cb6bf`  
		Last Modified: Mon, 30 Nov 2026 19:40:59 GMT  
		Size: 21.5 KB (21475 bytes)  
		MIME: application/vnd.in-toto+json

## `crate:6.5`

```console
$ docker pull crate@sha256:7cdd9c4134db19e51ef846d8fb064b0b942663859d92ccb8ec618e1be209fda8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.5` - linux; amd64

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

### `crate:6.5` - unknown; unknown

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

### `crate:6.5` - linux; arm64 variant v8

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

### `crate:6.5` - unknown; unknown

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

## `crate:6.5.4`

```console
$ docker pull crate@sha256:7cdd9c4134db19e51ef846d8fb064b0b942663859d92ccb8ec618e1be209fda8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:6.5.4` - linux; amd64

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

### `crate:6.5.4` - unknown; unknown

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

### `crate:6.5.4` - linux; arm64 variant v8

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

### `crate:6.5.4` - unknown; unknown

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
