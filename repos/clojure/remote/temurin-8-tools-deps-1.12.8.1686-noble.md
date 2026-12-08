## `clojure:temurin-8-tools-deps-1.12.8.1686-noble`

```console
$ docker pull clojure@sha256:451f91dc861f0ed50828890687885f021fd9b770e0dc9122cabbe7c8dc2d430f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - linux; amd64

```console
$ docker pull clojure@sha256:417b50eb4b40a791a49cf7e29f057bcdb0789d314ad2c805134017bca320b5a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.5 MB (156495959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:622001d6fc95c6c40bca0b33a81b57b1b4f535c071104495638a90fb23142b9b`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:09:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:05 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:05 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:05 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:09:09 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:09:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 07 Dec 2026 21:28:37 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:37 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:13 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Mon, 07 Dec 2026 21:29:13 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:13 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de15fccc8945ce4a30132bf516bd6557da09c39e2329b7a94c5fbeae56ad88c`  
		Last Modified: Wed, 02 Dec 2026 05:09:21 GMT  
		Size: 19.4 MB (19365104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1475267e32b77ded72a812b1b49e4cc7a3b3859d20316b2cc7b1fa8f0ed5e5d4`  
		Last Modified: Wed, 02 Dec 2026 05:09:22 GMT  
		Size: 55.2 MB (55212674 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e64d2780689d668f3bcf61c32bc6812b40133c17421db432c9d58b26c8f603b`  
		Last Modified: Wed, 02 Dec 2026 05:09:20 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a255fcfd02e6363d5927893a1cca16093c265be1bf06650f84d5cc4a60f317ef`  
		Last Modified: Wed, 02 Dec 2026 05:09:20 GMT  
		Size: 2.5 KB (2486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afebd4dd93d2804b6c9a141644ba2fc7223b68be59a56d7b000201d774b403eb`  
		Last Modified: Mon, 07 Dec 2026 21:29:28 GMT  
		Size: 52.1 MB (52121098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7429088ab156a60775eb64a508ca84e1f61e2e4b009ec29ce6a74e4d485cb6`  
		Last Modified: Mon, 07 Dec 2026 21:29:26 GMT  
		Size: 616.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:4779ebf82eb95b7821537aa2ae8a46f9ef3f69bd66195399b3ffa2edc457642e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5866369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8acc6106719a6ae00d7eb7b6381f0f6e7cf9c370ea0bc2c56af99aca115345d`

```dockerfile
```

-	Layers:
	-	`sha256:eeaae6ca5f62bd92584fa784549d217fc2ceb00f6a5780c2e72dacc51c789901`  
		Last Modified: Mon, 07 Dec 2026 21:29:26 GMT  
		Size: 5.9 MB (5852197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba2390c40241015846d56706f6618aa80c555a77f391c7b048177560ad4d3eec`  
		Last Modified: Mon, 07 Dec 2026 21:29:26 GMT  
		Size: 14.2 KB (14172 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - linux; arm64 variant v8

```console
$ docker pull clojure@sha256:1cfb91138dcad6940e8fb6f9de78015c66eac1a505a2cd92ab3ad6fdd58299dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.6 MB (154586082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7d8c319b7f70e6454fd5f7835f2122854a0e456d64b7bf95a15fa5f759c931`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:08:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:08:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:08:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:08:50 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:08:50 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:08:56 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:08:56 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:08:56 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:08:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 07 Dec 2026 21:28:19 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Mon, 07 Dec 2026 21:28:19 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:29:02 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Mon, 07 Dec 2026 21:29:02 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:29:02 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf717b32abc65c9e2c301c0d335032882171eeef65dfa93a81ba061f2e060b3d`  
		Last Modified: Wed, 02 Dec 2026 05:09:09 GMT  
		Size: 19.2 MB (19241240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e55a366c56211bc6c1d15ddb9895f8ee1d750dc3cae1b3650dfea5d3f01fb1c`  
		Last Modified: Wed, 02 Dec 2026 05:09:10 GMT  
		Size: 54.3 MB (54309406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f0818d3b9fe7c4714579d6ff50596bf7108b6b853892a9fa33d0f7eeee7b6da`  
		Last Modified: Wed, 02 Dec 2026 05:09:08 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ff5201409110e645020545a6bd80b9f071919ff913d9454521abf54042fd28f`  
		Last Modified: Wed, 02 Dec 2026 05:09:08 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c30c140abadc8460535611a639235e2f512134790b418894b9f652e3f886d97`  
		Last Modified: Mon, 07 Dec 2026 21:29:17 GMT  
		Size: 52.1 MB (52067802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d5e5278e70824adc327e5ab92e718b5fddfd9bc2c1f91795063cd31b831513`  
		Last Modified: Mon, 07 Dec 2026 21:29:16 GMT  
		Size: 611.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:3bce016f551e79a89156df74e19774a8c926a6fd3124a90d031021a67efba484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5873773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f74ab483dcaa00efd63ed8b52096fd2350d35e596e6efebd051829068780e1`

```dockerfile
```

-	Layers:
	-	`sha256:540b0d0d28ffe76c5fd51176ab5599a48038ec386873aa967ef730e885a3b0a5`  
		Last Modified: Mon, 07 Dec 2026 21:29:16 GMT  
		Size: 5.9 MB (5859485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c358188ff1a146547b56562229419befb55e72efdd6d27c2d4de0c204ab69c6e`  
		Last Modified: Mon, 07 Dec 2026 21:29:16 GMT  
		Size: 14.3 KB (14288 bytes)  
		MIME: application/vnd.in-toto+json

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - linux; ppc64le

```console
$ docker pull clojure@sha256:e838a07c0a2e52390b06b54acdffd70d9bce886c9688e4d0c9910dfef9b6b951
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.4 MB (165354736 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92d1b4e165c4c035cf043e79b60d9bbbf4658a1b58be9c666f22f5b709e6542f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["clj"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:05:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:05:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:05:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:05:04 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:05:04 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:05:10 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:05:12 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:13 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:13 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 07:51:05 GMT
ENV CLOJURE_VERSION=1.12.8.1686
# Wed, 02 Dec 2026 07:51:05 GMT
WORKDIR /tmp
# Mon, 07 Dec 2026 21:30:58 GMT
RUN apt-get update && apt-get install -y curl make git rlwrap && rm -rf /var/lib/apt/lists/* && curl -fsSLO https://download.clojure.org/install/linux-install-$CLOJURE_VERSION.sh && sha256sum linux-install-$CLOJURE_VERSION.sh && echo "c688df4b6a1308e9361d04592ccca57b4c206c1bf9cb77e65fc814954ecdf86e *linux-install-$CLOJURE_VERSION.sh" | sha256sum -c - && chmod +x linux-install-$CLOJURE_VERSION.sh && ./linux-install-$CLOJURE_VERSION.sh && rm linux-install-$CLOJURE_VERSION.sh && clojure -e "(clojure-version)" # buildkit
# Mon, 07 Dec 2026 21:30:59 GMT
COPY rlwrap.retry /usr/local/bin/rlwrap # buildkit
# Mon, 07 Dec 2026 21:30:59 GMT
CMD ["clj"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7881e9b8ff1d530847f572f6a18f40c2389f320aabce5a284d92db500d7eb7`  
		Last Modified: Wed, 02 Dec 2026 05:05:43 GMT  
		Size: 21.5 MB (21466762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:967a06c1e947e006587cdb1afde1bbd9a947aaba1486c1ceb43bd8ff2913ccc7`  
		Last Modified: Wed, 02 Dec 2026 05:05:44 GMT  
		Size: 52.7 MB (52712934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46ee414b1195ba56fccf79a8136bead9bd095ec54d03736ccff660beb6ca457`  
		Last Modified: Wed, 02 Dec 2026 05:05:42 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de64b614c41471ab6293866c777804939c5a65b2c507878ab5b07c2ac28f876a`  
		Last Modified: Wed, 02 Dec 2026 05:05:42 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac37d06883d4e643a6df9acf00bff4cb8fa28d82a06806209b150f3634b9d878`  
		Last Modified: Mon, 07 Dec 2026 21:31:33 GMT  
		Size: 56.8 MB (56761995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34937c34c70c530206b41a5f292d62e0680a049f1c88430b21729f82ec2f00e8`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 615.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clojure:temurin-8-tools-deps-1.12.8.1686-noble` - unknown; unknown

```console
$ docker pull clojure@sha256:645991fc53a0e67cf9de68bbd3ad2263d3f24476d38878c578e7b0ca9c8e975a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5872259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:967aad7d54c7a0c57ec9ed9cd82255087a7ef32c352b8b25504a6474b51bd5be`

```dockerfile
```

-	Layers:
	-	`sha256:0e77c696fb18aebee84641903688860993dc22915b980f45c3a515107b859507`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 5.9 MB (5858037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3d79486caa0d60d29913155056d981556a5d1f56521582290469e20ddabfcf5`  
		Last Modified: Mon, 07 Dec 2026 21:31:31 GMT  
		Size: 14.2 KB (14222 bytes)  
		MIME: application/vnd.in-toto+json
