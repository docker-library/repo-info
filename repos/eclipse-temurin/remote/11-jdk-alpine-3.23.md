## `eclipse-temurin:11-jdk-alpine-3.23`

```console
$ docker pull eclipse-temurin@sha256:b66cc7e3f40c4a97191c2630403f0be728c1c583433cc0e396694d34fa422deb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:11-jdk-alpine-3.23` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:2771a9512410bcd41c7ccafdec524f5dd2b7d0cdcb0a2281b1b5b0226a7bbb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **164.3 MB (164334421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14640024dc5fc4b2cc1317ef89e705717dbe8c6c190ad713e021f041da405e0c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:45:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:45:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:45:08 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:45:08 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:45:08 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:45:15 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='9c178fe99090ae4fe67f2af3642f053757b54008ad1d538d8e871156050145d7';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 19:45:16 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f31bb6c647c5f1146adb98be3261288e4c631f1c87749f6c6fdef7a46ba4343a`  
		Last Modified: Mon, 30 Nov 2026 19:45:30 GMT  
		Size: 19.4 MB (19352029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4292a1f54ed354de14049f13fbbd434f0c4159b940508dec78f06d41d3576439`  
		Last Modified: Mon, 30 Nov 2026 19:45:33 GMT  
		Size: 141.1 MB (141127213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10cba8db909427039fa3ca87e6a76fb97e8a657efed08d7e8be087cac432fce6`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e5b8105bf505d4a48942365243bf68d616b272c78ddb701a49dffaf49d23d71`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-alpine-3.23` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:3b27e811e5bee42a8b591b29d70ff7036a4ce86286e57a4e0079606549208b81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.0 MB (1007626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1cfa47ded401d03de9936ebd7da3f4f1877d43434977c7e9cb9c1dda90e7323`

```dockerfile
```

-	Layers:
	-	`sha256:3d37a1516f9f25bf3a80f990825f8592d555662822f6c6116a9b93906c5ec1cc`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 988.4 KB (988436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67010faf7025c76fff74140635928dd12a659b915a0d24f6b3f1990bad23ac48`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 19.2 KB (19190 bytes)  
		MIME: application/vnd.in-toto+json
