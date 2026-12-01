## `eclipse-temurin:8u514-b01-jdk-alpine-3.22`

```console
$ docker pull eclipse-temurin@sha256:ea446e631be0f9685c06e52ca3834a4c4aa730c3386f46857aa4ee8a4e5bd786
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-alpine-3.22` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:808cdf10475fb6c67c4acdcb38126d875e69d732489fcec85a853b38bf76c30b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.8 MB (75754548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:084c03b5fbb94989b8dcb35612f45016e6cc5dbcc7550b6fea9e7b136eeb4ae3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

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
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:41 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='f2eacf6b06e56b4014888b07b7e72d37011d5e2da97cee5ba4d22451a97e9550';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 30 Nov 2026 19:42:41 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:41 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:41 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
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
	-	`sha256:b211f236f936c38d892a0444bacfed25c701d65f99f46395112301653426d9e3`  
		Last Modified: Mon, 30 Nov 2026 19:42:53 GMT  
		Size: 53.1 MB (53112554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16972f73e8dd77ea89d86cd39576809adb9a2e2f52d53ef04457031252a17e7c`  
		Last Modified: Mon, 30 Nov 2026 19:42:51 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc165ae938012e55db23abec3dda786515b1a65b875372429d4d11d4c4f89456`  
		Last Modified: Mon, 30 Nov 2026 19:42:51 GMT  
		Size: 2.5 KB (2482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-alpine-3.22` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:9edccf3f2bf5e199708f5b6d4272861ed566b7a5d89fb1a70dc6682adac3a99c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1103494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41eadf90892665132c81a3e9fbb43bc17efd4a2decce6d6e2420388789c8f43e`

```dockerfile
```

-	Layers:
	-	`sha256:6ccc9ecf4496a35b6e4bbdc29008f0b249312d59cefc373c16fdb94b97217e2f`  
		Last Modified: Mon, 30 Nov 2026 19:42:51 GMT  
		Size: 1.1 MB (1084783 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2643679f9b7cfa23a032cdffb940de2b4c45f02348026e929b4944b41997185`  
		Last Modified: Mon, 30 Nov 2026 19:42:51 GMT  
		Size: 18.7 KB (18711 bytes)  
		MIME: application/vnd.in-toto+json
