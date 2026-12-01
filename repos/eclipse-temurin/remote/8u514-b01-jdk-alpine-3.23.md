## `eclipse-temurin:8u514-b01-jdk-alpine-3.23`

```console
$ docker pull eclipse-temurin@sha256:d77f4deba6c294db58db54ae0eba6224b307da8138aafcad213d2255030a0209
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-alpine-3.23` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:33072bbcd1e5249f92398d22bb6f3903c3b68ec73e34cd1981a51eb48b675766
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.3 MB (76319542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a66ed5ceea13b027567fb3d3d3cb7fa1c32cde72a59768ad2ad4cebe81fc9e6`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:42:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:42:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:42:35 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:42:35 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:42:35 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:38 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='f2eacf6b06e56b4014888b07b7e72d37011d5e2da97cee5ba4d22451a97e9550';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 30 Nov 2026 19:42:39 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b066be063fa76dc1d0cb32aaf066caf0bd071aa583daab766ed92c94d4a86945`  
		Last Modified: Mon, 30 Nov 2026 19:42:49 GMT  
		Size: 19.4 MB (19352010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40a6341f60270d42a0279773d464d6c93723a442de5ed78e4dba2edbf110a8da`  
		Last Modified: Mon, 30 Nov 2026 19:42:50 GMT  
		Size: 53.1 MB (53112334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c976aa528be57d32478bfaf7a67132bdb7e6c0d98f83a3d3dd141632a6418f5`  
		Last Modified: Mon, 30 Nov 2026 19:42:48 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10505b21af2b816241eb10af6341d29feb90403a82947f8c81f74f40c239302c`  
		Last Modified: Mon, 30 Nov 2026 19:42:48 GMT  
		Size: 2.5 KB (2482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-alpine-3.23` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ac8bbca43de700851165e5ad51eb857ec6de3c9733bbd8a224f78e875f013d98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1107832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ad5227df15a07308aa78c965d33699b184a72673a3041d3f61f48603eeec192`

```dockerfile
```

-	Layers:
	-	`sha256:69732386f7f8ccf259cbe74d61bee7ca40679f40123ced5204ec4aaed7f19439`  
		Last Modified: Mon, 30 Nov 2026 19:42:49 GMT  
		Size: 1.1 MB (1089121 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c503a389617a505a31dbce41d5e076033e7ec79779b1d8ef1b2396e8daae2ea4`  
		Last Modified: Mon, 30 Nov 2026 19:42:48 GMT  
		Size: 18.7 KB (18711 bytes)  
		MIME: application/vnd.in-toto+json
