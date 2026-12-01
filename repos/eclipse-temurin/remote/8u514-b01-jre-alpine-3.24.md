## `eclipse-temurin:8u514-b01-jre-alpine-3.24`

```console
$ docker pull eclipse-temurin@sha256:92c08da6dd529a45c4f1a215460ba77f9c8e788df118d79c998963f0440af06f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-alpine-3.24` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:32ed9f5980a607caf74605a1272696e3424445bb4b5ba97b92f6e5dfdc708eac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.6 MB (65582323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d126e38372abc80ba64dc472c7754f60ea325c8b42ca9f55d60e80900b6d783`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:43:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:43:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:43:41 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:43:41 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:43:41 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:43:44 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='85338c0a957a6865e3c13d7b7a2181fc21c90193d3828f42bf38988b8dff9e75';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:43:45 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:43:45 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:43:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e808cda6a4e46cd5652ff9b064b0b5ced14fd049dd7aa50603268a21f2ca6166`  
		Last Modified: Mon, 30 Nov 2026 19:43:55 GMT  
		Size: 19.4 MB (19425714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b79f67e95505d462e03c3c6db6bc6604525a98893708110ceeb190a3d49d9bf`  
		Last Modified: Mon, 30 Nov 2026 19:43:55 GMT  
		Size: 42.3 MB (42300347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb52d0bae4e3180707f2ca288a5b14fa7283950f4522e39ae8834015f95f0890`  
		Last Modified: Mon, 30 Nov 2026 19:43:54 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f409408b3f0a6e4b430c2776ffdcab9603b29719af6b93883a3bf58f4f96f81`  
		Last Modified: Mon, 30 Nov 2026 19:43:54 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-alpine-3.24` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:35b9cd096be26e4eb59b74e9c9bb8132cb2c3daf5b29e81f11e0cf454a0fdf77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **934.7 KB (934660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df4dff0bf7031c1955b06cb11576e1840b7c10c04f72091d0c8f0c34ff8bae8d`

```dockerfile
```

-	Layers:
	-	`sha256:769e5b1ab08ffd5ba7c3ecb61009685c6672305a1256c8a5ab33f83e097eaa9c`  
		Last Modified: Mon, 30 Nov 2026 19:43:54 GMT  
		Size: 915.8 KB (915801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d8e748d6c6b5156d451d3609aad5efd8bf7fd0d80da03394c56a6c4757fbfdf`  
		Last Modified: Mon, 30 Nov 2026 19:43:54 GMT  
		Size: 18.9 KB (18859 bytes)  
		MIME: application/vnd.in-toto+json
