## `eclipse-temurin:11-jre-alpine-3.24`

```console
$ docker pull eclipse-temurin@sha256:d289d89758025c4b32e9e4da9ab7d1446a487f0f186a4c1088a0473841641771
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `eclipse-temurin:11-jre-alpine-3.24` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:dae94ed2b9d287dedf7fb6a6b786c1023bacf4e244929405f182cc0ce4f5509a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.0 MB (67001602 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:347ab5b14e5f3c4f415cefc1e7fa080835cb57a4b9571c75dd759a1055d29c49`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:46:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:46:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:46:55 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:46:55 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:46:55 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:46:58 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='6cb33b6a9b5f89e73c843eca7d588ba17187c3a2443a36992c55669b1115a3d3';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 30 Nov 2026 19:46:58 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:46:58 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:46:58 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d968fcd4cf150e4ba9838f1905a26d058dc09057968a3936a3edb1136578a7e4`  
		Last Modified: Mon, 30 Nov 2026 19:47:09 GMT  
		Size: 19.4 MB (19425475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a32418ffcaf161fb1259403b664cc2005e02636f1e8680043565fdc51d32b78e`  
		Last Modified: Mon, 30 Nov 2026 19:47:10 GMT  
		Size: 43.7 MB (43719866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a6de379f4093f6c747d9f975867ab0dc7994c0123513c9af434371ab0a01596`  
		Last Modified: Mon, 30 Nov 2026 19:47:08 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5dea13b5808d966358bfd254440d3598b38e37b4b6df2df2e18a7ba687dc697`  
		Last Modified: Mon, 30 Nov 2026 19:47:08 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-alpine-3.24` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b6b071c4fc0b7df5905636703f5b496291a7a7d9cff991342dd970a388e50e0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **916.5 KB (916490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2fc52d0d166b393d63743de2081482fc56cffd1b77ee57c8a20097332042ec9b`

```dockerfile
```

-	Layers:
	-	`sha256:cbb492165e2807612f3655b588b7c5bf09d23fa91463f1c551dd89173b77e301`  
		Last Modified: Mon, 30 Nov 2026 19:47:08 GMT  
		Size: 897.6 KB (897578 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00754b0ea7cc97b4e7cd98719f3ea08e8e5a59c2c278ee8b29befa8f530c061c`  
		Last Modified: Mon, 30 Nov 2026 19:47:08 GMT  
		Size: 18.9 KB (18912 bytes)  
		MIME: application/vnd.in-toto+json
