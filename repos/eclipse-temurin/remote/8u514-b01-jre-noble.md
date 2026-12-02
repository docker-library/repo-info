## `eclipse-temurin:8u514-b01-jre-noble`

```console
$ docker pull eclipse-temurin@sha256:1d3c626aa336f1315a40c9f2e9e60201007039f03c951f040c3a464fe7687eea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-noble` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:6b6f9ceb4651a6b5c86463fca6fc4f6b78e3b9a0f84ed066ea7f7c7b534e221d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.2 MB (95231072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9863415517a88ebf363d6aabe5c5ef48ff851b3320571501ee83fce229f0e00`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 10 Nov 2026 18:35:15 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:35:15 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:35:15 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:35:17 GMT
ADD file:54dafd97985c3ec227e2c96be9290657cf2ab456885b5fc8a24c9278bca65e60 in / 
# Tue, 10 Nov 2026 18:35:18 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:44:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:44:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:44:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:44:39 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:44:39 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:44:42 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:44:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:44:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:44:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:209cbd2c01cdc6ef026ddd9c52298fc88b193ff84d2d3a3de1da04724e1c8520`  
		Last Modified: Mon, 30 Nov 2026 19:44:54 GMT  
		Size: 23.1 MB (23077850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cac04fabb6307563442cfcf0def98d4e293a9dd747a55e31abc4a85ddc0e361`  
		Last Modified: Mon, 30 Nov 2026 19:44:55 GMT  
		Size: 42.4 MB (42357335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f3677844234f44cc82c72151995a901a7b7646b87e4f4bab0c7b8a9588b11f`  
		Last Modified: Mon, 30 Nov 2026 19:44:52 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eef7ce0c3a22faaa6adb5b213cd8fd69c7e60c42bc3a993db80a389bf61257e8`  
		Last Modified: Mon, 30 Nov 2026 19:44:53 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-noble` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c9114dec24cb6c72e1f62b06b536126191e92892b6f41faab3aee5cd83b92601
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3321022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b69bbb14de312b69a87e6d9bcec3f05ca8a13bcda1065be7a187b0d8bb1c6d4b`

```dockerfile
```

-	Layers:
	-	`sha256:e663febd115dcc7034a65a8cef44156ea58d4ec92607692030c590f70dc557f1`  
		Last Modified: Mon, 30 Nov 2026 19:44:53 GMT  
		Size: 3.3 MB (3299295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd734f58df849fedf03fa105f00a0dbd55656518d89e576e4e91612d6dc5c4ab`  
		Last Modified: Mon, 30 Nov 2026 19:44:53 GMT  
		Size: 21.7 KB (21727 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-noble` - linux; arm variant v7

```console
$ docker pull eclipse-temurin@sha256:e59c3006eb504a1985a4391cf5a89e2eb41bc2608999b138dc3dcd1d2bef853f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **84.7 MB (84703868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8daa61a836e20e934c7fa4f06a1b377f0ede91ad12ff779a211338513cd17b4b`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:44 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:44 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:44 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:55ff284776ed33939aec579ef2257a7d9c01246a36cdef404d05968a4321b9f9 in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:05:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:05:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:05:10 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:05:10 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:05:10 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:05:59 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:05:59 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:449d4899ffad5b514b1b7febf004e20e9e69c7e1f6589ba00b30a1028020ea80`  
		Last Modified: Wed, 02 Dec 2026 05:05:27 GMT  
		Size: 18.1 MB (18082570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8a623cef2710eb7e02d11e6e2a49120a917a246412137f74478d46d91b2beb9`  
		Last Modified: Wed, 02 Dec 2026 05:06:10 GMT  
		Size: 39.7 MB (39692620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcbd738f3d98e57b9b189e394cccdb7b9de1874199f98f55f15ecd8177079c49`  
		Last Modified: Wed, 02 Dec 2026 05:06:09 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdb9db6ca4425223332847e0c97ebf817be55ffbfa8e77db2c56a2ca7cf212f3`  
		Last Modified: Wed, 02 Dec 2026 05:06:09 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-noble` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:0ac15772a737cf0ff019ecc2cc7d98321255516fc88da5c091c5d4d5815de4a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3321943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3687c37d4a29128a8c1b453e76ed3c6b78db235699650538b04c18b5fe9b1b5d`

```dockerfile
```

-	Layers:
	-	`sha256:4c6d3a27ea789fb0eb2803344c75bf1b572ec6da08ab113b9fda02b21fa0cc19`  
		Last Modified: Wed, 02 Dec 2026 05:06:09 GMT  
		Size: 3.3 MB (3300126 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29f797b76f72318e8faf729f216f469411541f15e67a3e574fd42b2480ce5e0a`  
		Last Modified: Wed, 02 Dec 2026 05:06:09 GMT  
		Size: 21.8 KB (21817 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-noble` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:e48c9a992b0732f42144f727eb7d4d656a9c0204e7f58e5c2a40e5eea54e78e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.2 MB (93169989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:893252276fc51446ef7cc512dc80fbb242ea9dac0e7a574191cb1c4b538e72e1`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 10 Nov 2026 18:31:19 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:31:19 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:31:19 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:31:22 GMT
ADD file:2a6d7d3511af5b48de2ccdad66ef2aa7544bf264ce928935ad4469c76a66169b in / 
# Tue, 10 Nov 2026 18:31:22 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:42:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:42:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:42:42 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:42:42 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:42:42 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:45 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:42:45 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:45 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:251fcec2745bce9dd44f918fe206ccf2880b1273dd069f4d45a12f79240915e4`  
		Last Modified: Mon, 30 Nov 2026 19:42:56 GMT  
		Size: 22.9 MB (22856357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9d8b3e53f31ef1fe3353723508e16da7099a63371b72b30e23763f6cf6bf37`  
		Last Modified: Mon, 30 Nov 2026 19:42:57 GMT  
		Size: 41.3 MB (41345722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46943539720f9c06b90db2b6aa65c05cf9bf651a915934315968fd969a0253e`  
		Last Modified: Mon, 30 Nov 2026 19:42:56 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:255de48e01e7b6772a01441c5e875f887a54960a3cddb8afe4dd1cbffef30874`  
		Last Modified: Mon, 30 Nov 2026 19:42:55 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-noble` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c90b288dbfade4a211068f824ceaa8e4858c3236f87b3bbd3ba2a569187cf0b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3322272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9af9ba6cfcc4d0d0030ea95ed3d4fd23f87fb345eb248d3f246a65fc2a3ca5c`

```dockerfile
```

-	Layers:
	-	`sha256:233fb9fc2fb14db61b00df7b964211347b471a578cd48c115fc4e8d40ca51c4b`  
		Last Modified: Mon, 30 Nov 2026 19:42:56 GMT  
		Size: 3.3 MB (3300434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:889a9cb602f47f7a8dfa1d12b389927c45b5c05676c0c411fcd5848414bc131d`  
		Last Modified: Mon, 30 Nov 2026 19:42:56 GMT  
		Size: 21.8 KB (21838 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-noble` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:131594bfa49930f15f3dd34c78ba14daad8e57a9234449044c6200b7fd31e070
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.8 MB (101847364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81cbc06d6b708886b7bfbeece3af336855118a2d6c52e2d2067577decfbeeeec`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 10 Nov 2026 18:32:30 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:32:30 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:32:30 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:32:33 GMT
ADD file:9fc87f5d4993c1f29848a41be6f1c74d6ab81fed009749aa0f9d0206b6b19eb0 in / 
# Tue, 10 Nov 2026 18:32:34 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:40:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:40:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:40:44 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:40:44 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:43:53 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:43:53 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:43:54 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:43:54 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:6c769a4f95bc536aae313c2bf7fcbf46e8cc18ed65fefad2a8ccfc1b5b7a63b4`  
		Last Modified: Tue, 10 Nov 2026 20:09:39 GMT  
		Size: 34.4 MB (34406239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa83c7002be67811334a2c7e87da952a0d9a8dadfb9b7f41103f4d12e182c6e`  
		Last Modified: Mon, 30 Nov 2026 19:41:26 GMT  
		Size: 25.7 MB (25656401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:363dbf9f3b31b99a6a228f6017ade55a5db822b2f4dd22cbe5c51a25b11bfc45`  
		Last Modified: Mon, 30 Nov 2026 19:44:20 GMT  
		Size: 41.8 MB (41782132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bca4373d1928806cf8320e499983c78ff93f66738a4d497dd61dcc99ea24b34`  
		Last Modified: Mon, 30 Nov 2026 19:44:18 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cad8534c997f534038cffc86d5c718e050556a9a288e7f88de23c4dcc9e176f4`  
		Last Modified: Mon, 30 Nov 2026 19:44:18 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-noble` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c19d0d88b6074a02ff4e322f2f72742a10f3e8411135e38e1f65ad1a5b5403c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3325807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd9bcc8177d55c08064ebfeaa216fedb4ade1b8f0b9032272db5400864c66c6b`

```dockerfile
```

-	Layers:
	-	`sha256:e961f1be45ef51e673f65e9a497b507df774baa96b3fc77bd41545cefd989215`  
		Last Modified: Mon, 30 Nov 2026 19:44:19 GMT  
		Size: 3.3 MB (3304043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9337714ee40fca52a38e0dedf7f5fe260b64f72b635cb205ad2ac427fa85d758`  
		Last Modified: Mon, 30 Nov 2026 19:44:18 GMT  
		Size: 21.8 KB (21764 bytes)  
		MIME: application/vnd.in-toto+json
