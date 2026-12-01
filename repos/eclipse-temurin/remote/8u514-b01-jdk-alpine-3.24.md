## `eclipse-temurin:8u514-b01-jdk-alpine-3.24`

```console
$ docker pull eclipse-temurin@sha256:517def13928e9845b7437bd3361b1d0be9579693b837f7cf1cb2c6047ccca065
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-alpine-3.24` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:0262f2951c54314958925e6dd6b3e82e29e5f65e4929bda190cfdd59ac938e5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **76.4 MB (76394298 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e349405b5622c4586dd6eed665c37b973b2cff5fcfc3dbe6dd979170969bef`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:42:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:42:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:42:31 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:42:31 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:42:31 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:36 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='f2eacf6b06e56b4014888b07b7e72d37011d5e2da97cee5ba4d22451a97e9550';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9140d307532d0640338d4c7be96cfad9eca7e89cf6da0a1de59e2f93c9318e0a`  
		Last Modified: Mon, 30 Nov 2026 19:42:48 GMT  
		Size: 19.4 MB (19425540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6166f9a3168bb28b91cc8921827ee067b4db6a6abb67c23e1e0ea7485786e4a3`  
		Last Modified: Mon, 30 Nov 2026 19:42:49 GMT  
		Size: 53.1 MB (53112474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935bd9fdfc477898c2bfc869bf3de7ba13c64be80f7a0ab706b9565eb0876d13`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a9fc96275d54583a96e16b6cbfaf84b411432067066a1a291230b97645a9512`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 2.5 KB (2483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-alpine-3.24` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:618059e9657160c836c535d59c6238e73ed9d090042ad9442e236f9fdb70f7a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1109786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:871b2e6690be89264c086d67437efb9b3e317a9facfa3c13103701882e409c15`

```dockerfile
```

-	Layers:
	-	`sha256:d543a069dc9a4718bef8a00b5862031f9cea59fd5f1d3c872e5651592e7ebae4`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 1.1 MB (1090083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9a29ca31f008e67503eb5629fb84e4fb8a28a642ec9c6f5b701a9800f956370`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 19.7 KB (19703 bytes)  
		MIME: application/vnd.in-toto+json
