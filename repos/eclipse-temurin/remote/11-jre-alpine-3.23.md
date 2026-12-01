## `eclipse-temurin:11-jre-alpine-3.23`

```console
$ docker pull eclipse-temurin@sha256:1894aded41d7a26eba609e492ca123c20a0c196758b18028f1905d90416032d9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:11-jre-alpine-3.23` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:00dddbbd3101a71985866e3e9b2232cde063c0f48e1ac2e72cd000f69833e8ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.9 MB (66927120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:612375f9a18655a7740d2ac00ccd359e384024553d971a64d9ed7460b0801f17`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:46:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:46:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:46:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:46:57 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:46:57 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:46:59 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='6cb33b6a9b5f89e73c843eca7d588ba17187c3a2443a36992c55669b1115a3d3';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:47:00 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:47:00 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:47:00 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:331c9dc480c0f1b74ec4f3dbf132e03cb25cc2e881fcb8ef8cf3ae89d9ef50a2`  
		Last Modified: Mon, 30 Nov 2026 19:47:10 GMT  
		Size: 19.4 MB (19352074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa262203b6a1b99229fffec4c84e982f755b493f75782771cb6ae9369f8cebda`  
		Last Modified: Mon, 30 Nov 2026 19:47:11 GMT  
		Size: 43.7 MB (43719866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bd0bae46b0f4e93a1ad5c9575301b64c425ff68c3b2ff5a40e498ad9bc7e4de`  
		Last Modified: Mon, 30 Nov 2026 19:47:09 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4646b6dee427a39598da949b9282ede04fe9704aac1b729f4161de2208bf2ec`  
		Last Modified: Mon, 30 Nov 2026 19:47:09 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-alpine-3.23` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:36ac680d420e81acfc68ceef2b8be4aa04f3de3e80ed9fd24c9b018deaa5cdf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **915.2 KB (915164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c7d130d85c5b21de83b341e4f48127fb61e68986fbf259b6b00021a56b9c27b`

```dockerfile
```

-	Layers:
	-	`sha256:b7bab7eee1967678c828e8a07a4054e29be151c0ad3aed64c5ea45bb0a0029a0`  
		Last Modified: Mon, 30 Nov 2026 19:47:09 GMT  
		Size: 896.9 KB (896930 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:767408d46d51bf6a5ec8cf120767c7db3868fdee3de11497ecfc600a41644487`  
		Last Modified: Mon, 30 Nov 2026 19:47:09 GMT  
		Size: 18.2 KB (18234 bytes)  
		MIME: application/vnd.in-toto+json
