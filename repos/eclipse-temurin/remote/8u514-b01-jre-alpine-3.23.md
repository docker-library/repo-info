## `eclipse-temurin:8u514-b01-jre-alpine-3.23`

```console
$ docker pull eclipse-temurin@sha256:539fad2fc0a37c0fb05b53de11e2d06d89ae409ab69538653c443b5af6d995c6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-alpine-3.23` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:d68e46367662b809702486cfc903967523907ea3bc64eb393b7fca60a5ac23bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.5 MB (65507537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8af5dee5fb6669d94b0c02a0ae8a38c2bb8d59d902ce450ecf8e1468f1e4d37`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:44:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:44:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:44:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:44:04 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:44:04 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:44:06 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='85338c0a957a6865e3c13d7b7a2181fc21c90193d3828f42bf38988b8dff9e75';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:44:06 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:44:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:44:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c0323f681723b2dd49afbf6c806451cd0ee9cf43711b23db6b9764c9f9b481`  
		Last Modified: Mon, 30 Nov 2026 19:44:17 GMT  
		Size: 19.4 MB (19351979 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2293fd265e1aa6829c76f0079ab72e15118cd054fb083528d4e67623b9903b9`  
		Last Modified: Mon, 30 Nov 2026 19:44:17 GMT  
		Size: 42.3 MB (42300380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b626f83443e1e9ee1e5347b74e022a8bb2ab00b1e5adffc13407e6ca1a05797`  
		Last Modified: Mon, 30 Nov 2026 19:44:16 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74e0d8dd732f5ca253424d3663e70dafd69512218a5f9f16fb399791ac4b42d7`  
		Last Modified: Mon, 30 Nov 2026 19:44:16 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-alpine-3.23` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b20401977270d671d6bed11ac1859855c966966dcfbf04dfd2bd3a31cfb64091
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **933.3 KB (933346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:441d0dfe23da209bd8ba22b1809a0e540cdb99d15b318860aedce459f9fa7000`

```dockerfile
```

-	Layers:
	-	`sha256:d3d97bbd5459213fb42438022d1a2f5bc78e5c1f900d640b90ca74397bef83e0`  
		Last Modified: Mon, 30 Nov 2026 19:44:16 GMT  
		Size: 915.2 KB (915159 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7ad562ef33d5fbe5ab8fd5ff7f4c6e7c03b299727ae958c94822e91fae65602`  
		Last Modified: Mon, 30 Nov 2026 19:44:16 GMT  
		Size: 18.2 KB (18187 bytes)  
		MIME: application/vnd.in-toto+json
