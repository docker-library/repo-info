## `eclipse-temurin:11-jre-alpine-3.22`

```console
$ docker pull eclipse-temurin@sha256:847e3866f6dddc15e52ebc039b6026da034f4b9efaa8bd3820d69976340a55f2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:11-jre-alpine-3.22` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:dd50f0f682547385fe58a0ca94f5e4d9620c5f5bd3f4279b977471f154018ce8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.4 MB (66361891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50d8d2358bd8174c88e28afa99dce0fc50803fe3a18dfc453ede5573df303c61`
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
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:46:26 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='6cb33b6a9b5f89e73c843eca7d588ba17187c3a2443a36992c55669b1115a3d3';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:46:26 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:46:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:46:26 GMT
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
	-	`sha256:31bcf5deeab862ab6020b4083d5c3a20335677ac41879418c84f5ee2c0ff658c`  
		Last Modified: Mon, 30 Nov 2026 19:46:36 GMT  
		Size: 43.7 MB (43719892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d17ab2e0f6e97281ad4ced404350c8ee4ddd76a6ba6407d60ae1cc2efd38fa1f`  
		Last Modified: Mon, 30 Nov 2026 19:46:35 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1065dcc2413fa1d00b3ab0efb6248805089d49b2aa27ca604c6094af55cbee98`  
		Last Modified: Mon, 30 Nov 2026 19:46:35 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-alpine-3.22` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:1b63991515c97f232f4db317fe0517d92226862f0bec508ad9a8113fd6fe44a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **910.8 KB (910826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d88b98d21f11448a19c215db0ae6e410578dd88607dcafdb4ace79772239eb3`

```dockerfile
```

-	Layers:
	-	`sha256:9ad17068c4470dd5f4234305a8899e783805ea4a47c82ba8e34ced66a4845825`  
		Last Modified: Mon, 30 Nov 2026 19:46:35 GMT  
		Size: 892.6 KB (892592 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:488fc0ad4c08af8e2e618e62b303c732eee383143fc0b28aa875ec1dd23534d4`  
		Last Modified: Mon, 30 Nov 2026 19:46:35 GMT  
		Size: 18.2 KB (18234 bytes)  
		MIME: application/vnd.in-toto+json
