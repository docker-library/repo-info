## `crate:latest`

```console
$ docker pull crate@sha256:9503ed5b7d09c585ddbf01b3b44622e31e5fe84c32b76561c65c29715b339401
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `crate:latest` - linux; amd64

```console
$ docker pull crate@sha256:b2944a9b08998553c055920bbc7931d255804d3cf57964a1c92715da1107d1b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251769594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8102f449c62a3d9a481efaa868aaaa21dfaa8fdb7452ba27332e6a7d7a17a9c`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:35 GMT
ADD almalinux-10-kitten-default-amd64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:35 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:51 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:39:57 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.2.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.2.tar.gz.asc crate-6.5.2.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.2.tar.gz.asc     && tar -xf crate-6.5.2.tar.gz -C /crate --strip-components=1     && rm crate-6.5.2.tar.gz # buildkit
# Mon, 30 Nov 2026 19:40:00 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:40:01 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:01 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:40:01 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:40:01 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:40:01 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:40:01 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:40:01 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:40:01 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:40:01 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T14:20:53.542355+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.2
# Mon, 30 Nov 2026 19:40:01 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:40:01 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:40:01 GMT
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
	-	`sha256:547b4b6264e2e0f6db2df0192d078ccd1c941f06f9f52a6c57813678334a00e6`  
		Last Modified: Mon, 30 Nov 2026 19:40:25 GMT  
		Size: 153.3 MB (153337676 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15462a93549e7cbabc02aff2d13a9236d2532cea6c477fb7e199b6076741dfe1`  
		Last Modified: Mon, 30 Nov 2026 19:40:22 GMT  
		Size: 10.0 MB (10041109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a64a8522783066b970ad011807ea1b2b60beb7e913e4a87dd0f1f4877eab8b4f`  
		Last Modified: Mon, 30 Nov 2026 19:40:22 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58b13fc3e813cc236eb15380ac6f7d06c8538002b1039328d68179c381f21b7d`  
		Last Modified: Mon, 30 Nov 2026 19:40:23 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bf8ef17941ece33cab237ac524a090af85879404a0130ddc150cc7ab77fcd8`  
		Last Modified: Mon, 30 Nov 2026 19:40:24 GMT  
		Size: 955.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92bf0bdfa37d0e7d365beea93a8eea354f687a32efd7abf1a00a1ee1325cc226`  
		Last Modified: Mon, 30 Nov 2026 19:40:24 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:3bfb7bf1c823f9ec983f13c83680db6520336ace345bead4fe12193d338ebcfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6613326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dab1d445b89e3ee33ba8e83cc10fdbc080bd047f0b87a5d92f7e22af3cb1a6a8`

```dockerfile
```

-	Layers:
	-	`sha256:bae5b943f338f5a37cf76b7efec94d5181b044b4c0dc03e3b87031363fdeea77`  
		Last Modified: Mon, 30 Nov 2026 19:40:23 GMT  
		Size: 6.6 MB (6591680 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:515489fa4ae3f9c8f6c1ed3237d2d5bd72e12f3f4609bad340d8a44bdc8b8ec2`  
		Last Modified: Mon, 30 Nov 2026 19:40:22 GMT  
		Size: 21.6 KB (21646 bytes)  
		MIME: application/vnd.in-toto+json

### `crate:latest` - linux; arm64 variant v8

```console
$ docker pull crate@sha256:b84b05818261c725ff8c5653bb1bb1288f78aa1d5f92c7890084cbb0a7579864
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **248.5 MB (248546172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1b5d17201f4795d96a8ef38475a97e0cf637b89f2e3efcbe38de8f126af6820`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["crate"]`

```dockerfile
# Mon, 16 Nov 2026 17:36:53 GMT
ADD almalinux-10-kitten-default-arm64.tar.xz / # buildkit
# Mon, 16 Nov 2026 17:36:53 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:39:22 GMT
RUN dnf install --nodocs --assumeyes gzip python3 python3-pip shadow-utils tar util-linux gnupg     && dnf clean all     && rm -rf /var/cache/yum # buildkit
# Mon, 30 Nov 2026 19:39:39 GMT
RUN groupadd crate     && useradd -u 1000 -g crate -d /crate crate     && export PLATFORM="$(         case $(uname --m) in             x86_64)  echo x64_linux ;;             aarch64) echo aarch64_linux ;;         esac)"     && export CRATE_URL=https://cdn.crate.io/downloads/releases/cratedb/${PLATFORM}/crate-6.5.2.tar.gz     && curl -fSL -O ${CRATE_URL}     && curl -fSL -O ${CRATE_URL}.asc     && export GNUPGHOME="$(mktemp -d)"     && gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 90C23FC6585BC0717F8FBFC37FAAE51A06F6EAEB     && gpg --batch --verify crate-6.5.2.tar.gz.asc crate-6.5.2.tar.gz     && rm -rf "$GNUPGHOME" crate-6.5.2.tar.gz.asc     && tar -xf crate-6.5.2.tar.gz -C /crate --strip-components=1     && rm crate-6.5.2.tar.gz # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
RUN python3 -m pip install 'crash==0.32.0' # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
ENV PATH=/crate/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:39:43 GMT
ENV CRATE_HEAP_SIZE=512M
# Mon, 30 Nov 2026 19:39:43 GMT
RUN mkdir -p /data/data /data/log # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
VOLUME [/data]
# Mon, 30 Nov 2026 19:39:43 GMT
WORKDIR /data
# Mon, 30 Nov 2026 19:39:43 GMT
EXPOSE map[4200/tcp:{} 4300/tcp:{} 5432/tcp:{}]
# Mon, 30 Nov 2026 19:39:43 GMT
COPY --chown=1000:0 config/crate.yml /crate/config/crate.yml # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
COPY --chown=1000:0 config/log4j2.properties /crate/config/log4j2.properties # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
LABEL maintainer=Crate.io <office@crate.io> org.opencontainers.image.created=2026-11-24T14:20:53.542355+00:00 org.opencontainers.image.title=crate org.opencontainers.image.description=CrateDB is a distributed SQL database that handles massive amounts of machine data in real-time. org.opencontainers.image.url=https://crate.io/products/cratedb/ org.opencontainers.image.source=https://github.com/crate/docker-crate org.opencontainers.image.vendor=Crate.io org.opencontainers.image.version=6.5.2
# Mon, 30 Nov 2026 19:39:43 GMT
COPY docker-entrypoint.sh / # buildkit
# Mon, 30 Nov 2026 19:39:43 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:39:43 GMT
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
	-	`sha256:5a23ea3877874d2dfa9a14dd2a29469d9cd1402e5ab8b2b069dd982811bcd6ac`  
		Last Modified: Mon, 30 Nov 2026 19:40:07 GMT  
		Size: 151.5 MB (151502519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8e1fcd88da90522094e1a641768352752d32094d6e50bbc0be3e7b294d5d75`  
		Last Modified: Mon, 30 Nov 2026 19:40:04 GMT  
		Size: 10.0 MB (10040857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c43a26a78107cb8999e65b5367fdf22871df080fdc2bd3ae4c097ebee40eb1b6`  
		Last Modified: Mon, 30 Nov 2026 19:40:03 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04e1522266cb0043d1eef81ab36317a53cb8072b7d0573ded956a0488d53c8f9`  
		Last Modified: Mon, 30 Nov 2026 19:40:05 GMT  
		Size: 261.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f0769b47a76320ead5db4c3409c550c5df27f84a53eba28c3ba5fc3c4b632f`  
		Last Modified: Mon, 30 Nov 2026 19:40:05 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48bc4b658c50c2a22abc49930ab662c65bb923ebaf7c309e8149b5c839d8ead6`  
		Last Modified: Mon, 30 Nov 2026 19:40:05 GMT  
		Size: 505.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `crate:latest` - unknown; unknown

```console
$ docker pull crate@sha256:44594a9bc191c8b453f169385d8f0fdecd7ac8b8c0ea76d568647c3e8549ec7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6611385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f7c923b558a004bf9d045eadf1ff954f67643b9bb632efbbfd0297be4215127`

```dockerfile
```

-	Layers:
	-	`sha256:ab63ec3d0810264f5d10f9bfff444080d921e105d9e9d3d04a52ad9a7320b9a0`  
		Last Modified: Mon, 30 Nov 2026 19:40:04 GMT  
		Size: 6.6 MB (6589602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4328194d73d74678cbd771ef3fdeb4f84b394caa21e440dd68633ef3860a32d`  
		Last Modified: Mon, 30 Nov 2026 19:40:03 GMT  
		Size: 21.8 KB (21783 bytes)  
		MIME: application/vnd.in-toto+json
