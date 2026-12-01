## `eclipse-temurin:8u514-b01-jre-alpine-3.22`

```console
$ docker pull eclipse-temurin@sha256:169dc2aaf1fbdc8b76f2e54027b3b33e72cc22532263f8f642a3224389e656c1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-alpine-3.22` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:3480431d76ceff75edbd5d412303c90db5967c78c7653e36a38fba7667de14cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.9 MB (64942350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e48fea40aafd0974973ce6d4d56c77f53d84a277088a7f01db5918243032831`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:44:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:44:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:44:11 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:44:11 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:44:11 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:44:13 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='85338c0a957a6865e3c13d7b7a2181fc21c90193d3828f42bf38988b8dff9e75';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:44:13 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:44:13 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:44:13 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1753df3646624766ab4c6235fff30105d828c0b328cde2afb6bc28d296a36dcd`  
		Last Modified: Mon, 30 Nov 2026 19:44:23 GMT  
		Size: 18.8 MB (18845033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bae6321572530461279d38a4e8c4b7251ad102a732044f98bcf932f33bf7d04`  
		Last Modified: Mon, 30 Nov 2026 19:44:24 GMT  
		Size: 42.3 MB (42300354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c1faa18c66fd1ea6399b29b04fd2bd478cfff9db4755b5d9c9d50f71d10d227`  
		Last Modified: Mon, 30 Nov 2026 19:44:22 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:007bbdfd1b7f474e3960a9cac9a76b16b3f8bdb44aeb694646df137f78027835`  
		Last Modified: Mon, 30 Nov 2026 19:44:22 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-alpine-3.22` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:e54caaa6fbfd8d0dc6cc887f2cf9cf3de7308d00e9789b8064d9cb4ee7955949
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **929.0 KB (929007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:294e84d14d43506de7bd5b2aec1fcfb1126e8deac761e2fd59165ebf65ed7346`

```dockerfile
```

-	Layers:
	-	`sha256:85c32c51b13af9ec4d2d2471577c208e78d6a513bda70e45cb55185fa98e7de1`  
		Last Modified: Mon, 30 Nov 2026 19:44:22 GMT  
		Size: 910.8 KB (910821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91bf7e5dd676c2f3c247d95d3c2a8f9010d908ed6e342033487a3643a1f44c66`  
		Last Modified: Mon, 30 Nov 2026 19:44:22 GMT  
		Size: 18.2 KB (18186 bytes)  
		MIME: application/vnd.in-toto+json
