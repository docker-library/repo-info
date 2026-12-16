## `eclipse-temurin:8u514-b01-jdk-jammy`

```console
$ docker pull eclipse-temurin@sha256:344241fcf1067fbe3ffd75292359fc2768732443c7065b0864c68d5bf89fb8cd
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

### `eclipse-temurin:8u514-b01-jdk-jammy` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:b6206e22eb7bfb3793bdd5e00986b6df0283d4e47f61321fa50e4120a41e3325
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.2 MB (101212995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f714beb76e5616b3ba7e91d46e91220314fa07a6dc5c29dad4432a6fbcd6964`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:32:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:14 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:14 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:18 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:18 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:18 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:18 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:454d9e4c23b8432a3963c08f3edaca76bf544db369f4a0de50e8b881a7e90f42`  
		Last Modified: Wed, 16 Dec 2026 02:32:56 GMT  
		Size: 16.1 MB (16120561 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e2f662e8d1e05caa5116d711d27d5bc7b8a8e46be903c7c172e09ed0cc61993`  
		Last Modified: Wed, 16 Dec 2026 02:32:57 GMT  
		Size: 55.2 MB (55212613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3732edfef4a5fc2087cfeff5e939c3d6bc78aca984416e892968f625777295fa`  
		Last Modified: Wed, 16 Dec 2026 02:32:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3364aefb9275c59d09c608722db545fa2056131352cb11465063463a2bf862f6`  
		Last Modified: Wed, 16 Dec 2026 02:32:56 GMT  
		Size: 2.5 KB (2486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-jammy` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:bd216bb743ba69f7f067e0e02b71e7192cfe4e1f2a3638b0e50f68898375538a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4131164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67633034db2b7bdf7b187270af407c2f409b89977c15db81bfee83e37477f1ae`

```dockerfile
```

-	Layers:
	-	`sha256:84a820c6f516e0386860a772304187c534f3e576433434380fba14c070531278`  
		Last Modified: Wed, 16 Dec 2026 02:32:56 GMT  
		Size: 4.1 MB (4108922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c0be2e01248896388d3135819c7ac142bb04310778cbf55e95ed967766e52a8`  
		Last Modified: Wed, 16 Dec 2026 02:32:56 GMT  
		Size: 22.2 KB (22242 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-jammy` - linux; arm variant v7

```console
$ docker pull eclipse-temurin@sha256:b67393b4dfbd71821717dbc585f592c165fbec9368e4fcb3fbd29dd32745bd8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.3 MB (93301640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6af25a80bb7b9c5262d7a14a2047439b36ebc80adb6089430b61466a6cfd0f1f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:00 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:00 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:00 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:03 GMT
ADD file:c3e76d47cdf0731070aabd70977b22b95be278a49017c519065084612e8c4d41 in / 
# Mon, 14 Dec 2026 20:15:04 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:37:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:37:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:37:49 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:37:49 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:37:49 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:37:55 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:37:55 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:37:55 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:37:55 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:1c713bb9af5e0b2b43d4a5e7f3d1ce38fa8088b249dee3a52de9fb19818a61e4`  
		Last Modified: Mon, 14 Dec 2026 21:35:45 GMT  
		Size: 27.0 MB (26984503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9ab8fb681ff554ce6d5b64931be5cfd4afa3f99b38214a532a60588a74dbecd`  
		Last Modified: Wed, 16 Dec 2026 02:38:42 GMT  
		Size: 15.9 MB (15853160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b488af554db27f4536d17bddd7fbbe9b2d75cf88c29a2165fe43710e2051f67`  
		Last Modified: Wed, 16 Dec 2026 02:38:43 GMT  
		Size: 50.5 MB (50461365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3760195987c183dfc2697f8d93c8944634306954c29c81969135aa76ceb121`  
		Last Modified: Wed, 16 Dec 2026 02:38:41 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f16dfca3d6a6bf3976ea73fe68b572759ffc2ec262e41fc24e222427f644630`  
		Last Modified: Wed, 16 Dec 2026 02:38:41 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-jammy` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:8c2f122b03126f096ad9c4df485c85f5e71ea9cbbd06ec5d68764cf561b27017
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4136305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c17feecb847c4be653cc4ad2e276c877c4eae6ed26d9540db875fe64986b0c5`

```dockerfile
```

-	Layers:
	-	`sha256:ce4a70ba95532fca0548feefeab932cd87977e30178bcd870a43a7adb87d134a`  
		Last Modified: Wed, 16 Dec 2026 02:38:41 GMT  
		Size: 4.1 MB (4113965 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ee781620a1095ca117e1637215f24c61f6e499cdc54b30a81d26fdee33cc36ae`  
		Last Modified: Wed, 16 Dec 2026 02:38:41 GMT  
		Size: 22.3 KB (22340 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-jammy` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:3af94653b4a00198b193b2359264914091e415345d0f6f4dd9e0540c608fb453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.2 MB (98173126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2398a6664c717ab900226d55044d53a6557d93cf38ae60ea94533aa7f32d2a14`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:33:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:33:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:33:03 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:33:03 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:33:03 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:33:08 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf30c732b2b46bd34343fd3685cfae286a041dd41b96067efd96a6ad7b974898`  
		Last Modified: Wed, 16 Dec 2026 02:33:54 GMT  
		Size: 16.1 MB (16050712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:759da1f2eda35f303c5fa1e1122a7a61472d3610b60a7eb7860d6667fb198a2f`  
		Last Modified: Wed, 16 Dec 2026 02:33:55 GMT  
		Size: 54.3 MB (54309434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:471636939bf9d68bb05f3e775aca2d4b9031ca753b5b3b92a1c27ee1ce9c96bb`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30b00eada3f5e6159327c8122a62045322db05583b4ff91160bea03499bdd0bb`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-jammy` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:08d038b92a270d0ebcbd6425af1b1277e6c0d1d6599cbcd9fabad6fc894f93cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4131654 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbd62485d8cc10f5e2f8e17ddb82f4fe1754adb785e7091a83c1f9f67e649a75`

```dockerfile
```

-	Layers:
	-	`sha256:e92a6c6db36244d8517246af810cb2c21b4bd02ad70bc87209e3f52949fcc3c9`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 4.1 MB (4109290 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04ffcaf6623185d2647b11e482578c5157822dd54f0d0142773cc87bf0a33497`  
		Last Modified: Wed, 16 Dec 2026 02:33:53 GMT  
		Size: 22.4 KB (22364 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-jammy` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:4b835de3482bced3100a61d7f66765e14efeec631235ba2a5d434b2f601079e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **105.1 MB (105126311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7ed6b45a2c1677113aa2711ba98985d54194c1697ffd45cf060b83bb4163986`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:01:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:01:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:01:09 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:01:09 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:01:09 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 04:01:16 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 04:01:17 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:01:17 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:01:17 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4636d189b8aa737af770f9b6e4f282376cf667eb10ad4ac8ef15643dae79916e`  
		Last Modified: Wed, 16 Dec 2026 04:02:16 GMT  
		Size: 17.6 MB (17579634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8509be3e8462abe45ab76bd898537bd5b7e5bfafacae215b6ba7deb98feb506a`  
		Last Modified: Wed, 16 Dec 2026 04:02:17 GMT  
		Size: 52.7 MB (52713070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b896ed4b2dbd11b12ecb84d36c38b92befeb794379424bb3fdf51e7bf2ef75b`  
		Last Modified: Wed, 16 Dec 2026 04:02:15 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84638d90cbfc15a7d21eebfcb33952d1852ec9ef4bcaf93f1c7b4c3871f5973`  
		Last Modified: Wed, 16 Dec 2026 04:02:15 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-jammy` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:39fb865c4a2eeca5c30de7fc2e591b06393bb296a84e163514f314f800fda048
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4133547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:186c046882bbbce4f3e38f0e170e1384d6000e0804e77db7859892281c6e418d`

```dockerfile
```

-	Layers:
	-	`sha256:e521009623334c05449d749dedd6b2c7444c4239a62604158e3563204aaa14f9`  
		Last Modified: Wed, 16 Dec 2026 04:02:15 GMT  
		Size: 4.1 MB (4111263 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8aa1695d74211fffe759fdf857f841192a7cf8efc767f24ea9283cbb0f3080d`  
		Last Modified: Wed, 16 Dec 2026 04:02:15 GMT  
		Size: 22.3 KB (22284 bytes)  
		MIME: application/vnd.in-toto+json
