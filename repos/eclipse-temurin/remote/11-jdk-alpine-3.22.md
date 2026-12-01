## `eclipse-temurin:11-jdk-alpine-3.22`

```console
$ docker pull eclipse-temurin@sha256:62aa5e30eb37ccc67a77771cda3c49a708caa231170101ccfcf7736755e7dce5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:11-jdk-alpine-3.22` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:ea44a6d4471f01ef3b223c1a2e498445fdcbb313a69b0f8c1debcf38b521c213
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.8 MB (163769167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c016bdc10f08c9948a8c9fc56bf9d52ddbb96e2d0dfb8d364ffffb10da04e88c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:42:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:42:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:42:37 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:42:37 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:45:38 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='9c178fe99090ae4fe67f2af3642f053757b54008ad1d538d8e871156050145d7';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 30 Nov 2026 19:45:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 19:45:39 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee63f3c86029ea908fd595da94e7c0c17bf1ed76bb2073d8ac118ed14141afc9`  
		Last Modified: Mon, 30 Nov 2026 19:42:52 GMT  
		Size: 18.8 MB (18845010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92fbdceca1a80669162e9f4412c7c28c398ff98a87ca3d0e13bf399cd85a5c54`  
		Last Modified: Mon, 30 Nov 2026 19:45:57 GMT  
		Size: 141.1 MB (141127190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bd773e86964d1d255debbaad9b1971494f5ec9ef7a5692866a6985c810a784`  
		Last Modified: Mon, 30 Nov 2026 19:45:53 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec6c451eb247a13a53f26a24314d36b3272591e38eec77abfc9bc01e38c8c52`  
		Last Modified: Mon, 30 Nov 2026 19:45:53 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-alpine-3.22` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:2cc08da262c44201a65756d0f1168f0eec9b541ef4bc45d04106dd45b2c3a52d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1003288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4452d5a69026021cd4a9c4fe338ecfe01638f2a893a959f40e7d4449522e5cce`

```dockerfile
```

-	Layers:
	-	`sha256:49bcc163397653bf0e129d9a71b1b3c9bad8c63acbde518d05421377d918183f`  
		Last Modified: Mon, 30 Nov 2026 19:45:53 GMT  
		Size: 984.1 KB (984098 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f555579ec48d14f46f41465f03ef4d1a0c915529d28c81f8d79e0dbfc3ddbc3`  
		Last Modified: Mon, 30 Nov 2026 19:45:53 GMT  
		Size: 19.2 KB (19190 bytes)  
		MIME: application/vnd.in-toto+json
