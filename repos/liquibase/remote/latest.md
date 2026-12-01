## `liquibase:latest`

```console
$ docker pull liquibase@sha256:d855d69a6962ea66a3a75aed1ccacfd26067962ec94689603ac6e6c27d951c89
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `liquibase:latest` - linux; amd64

```console
$ docker pull liquibase@sha256:f41244a8dac5a0a9d2c14b96c3da0d1a5bcd8fc898521e6a2e2b13d51931b5f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.9 MB (111864773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4c294d760f956ff95582ac823868ddad7779b0084f169d40ee5fba83496eabb`
-	Entrypoint: `["\/liquibase\/docker-entrypoint.sh"]`
-	Default Command: `["--help"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:48:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:48:27 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:27 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:48:30 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:48:30 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:48:31 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:31 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:00:08 GMT
RUN groupadd --gid 1001 liquibase &&     useradd --uid 1001 --gid liquibase --create-home --home-dir /liquibase liquibase &&     chown liquibase /liquibase # buildkit
# Mon, 30 Nov 2026 20:00:08 GMT
WORKDIR /liquibase
# Mon, 30 Nov 2026 20:00:09 GMT
ARG LIQUIBASE_VERSION=5.0.1
# Mon, 30 Nov 2026 20:00:09 GMT
ARG LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449
# Mon, 30 Nov 2026 20:00:09 GMT
# ARGS: LIQUIBASE_VERSION=5.0.1 LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449
RUN wget -q -O liquibase-${LIQUIBASE_VERSION}.tar.gz "https://package.liquibase.com/downloads/dockerhub/official/liquibase-${LIQUIBASE_VERSION}.tar.gz" &&     echo "$LB_SHA256 *liquibase-${LIQUIBASE_VERSION}.tar.gz" | sha256sum -c - &&     tar -xzf liquibase-${LIQUIBASE_VERSION}.tar.gz &&     rm liquibase-${LIQUIBASE_VERSION}.tar.gz &&     ln -s /liquibase/liquibase /usr/local/bin/liquibase &&     ln -s /liquibase/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh &&     liquibase --version # buildkit
# Mon, 30 Nov 2026 20:00:09 GMT
ARG LPM_VERSION=0.2.14
# Mon, 30 Nov 2026 20:00:09 GMT
ARG LPM_SHA256=28750d84bf76d32ba3a2d51674a1b4e14205523c87e4655b2cd8de68b916758e
# Mon, 30 Nov 2026 20:00:09 GMT
ARG LPM_SHA256_ARM=541a220aa3c3227cc0fb40b15976b11011568a06a6499af090258bf604f45cc0
# Mon, 30 Nov 2026 20:00:09 GMT
LABEL org.opencontainers.image.description=Liquibase Container Image
# Mon, 30 Nov 2026 20:00:09 GMT
LABEL org.opencontainers.image.licenses=FSL-1.1-ALv2
# Mon, 30 Nov 2026 20:00:09 GMT
LABEL org.opencontainers.image.vendor=Liquibase
# Mon, 30 Nov 2026 20:00:09 GMT
LABEL org.opencontainers.image.version=5.0.1
# Mon, 30 Nov 2026 20:00:09 GMT
LABEL org.opencontainers.image.documentation=https://docs.liquibase.com
# Mon, 30 Nov 2026 20:00:14 GMT
# ARGS: LIQUIBASE_VERSION=5.0.1 LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449 LPM_VERSION=0.2.14 LPM_SHA256=28750d84bf76d32ba3a2d51674a1b4e14205523c87e4655b2cd8de68b916758e LPM_SHA256_ARM=541a220aa3c3227cc0fb40b15976b11011568a06a6499af090258bf604f45cc0
RUN apt-get update &&     apt-get -yqq install unzip --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     mkdir /liquibase/bin &&     arch="$(dpkg --print-architecture)" &&     case "$arch" in     amd64)  DOWNLOAD_ARCH=""  ;;     arm64)  DOWNLOAD_ARCH="-arm64" && LPM_SHA256=$LPM_SHA256_ARM ;;     *) echo >&2 "error: unsupported architecture '$arch'" && exit 1 ;;     esac && wget -q -O lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip "https://github.com/liquibase/liquibase-package-manager/releases/download/v${LPM_VERSION}/lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip" &&     echo "$LPM_SHA256 *lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip" | sha256sum -c - &&     unzip lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip -d bin/ &&     rm lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip &&     apt-get purge -y --auto-remove unzip &&     ln -s /liquibase/bin/lpm /usr/local/bin/lpm &&     lpm --version # buildkit
# Mon, 30 Nov 2026 20:00:14 GMT
ENV LIQUIBASE_HOME=/liquibase
# Mon, 30 Nov 2026 20:00:14 GMT
ENV DOCKER_LIQUIBASE=true
# Mon, 30 Nov 2026 20:00:14 GMT
COPY docker-entrypoint.sh ./ # buildkit
# Mon, 30 Nov 2026 20:00:14 GMT
COPY liquibase.docker.properties ./ # buildkit
# Mon, 30 Nov 2026 20:00:14 GMT
USER liquibase:liquibase
# Mon, 30 Nov 2026 20:00:14 GMT
ENTRYPOINT ["/liquibase/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 20:00:14 GMT
CMD ["--help"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50dab4226804d325b94a3bcea69be8a2d0241a6f8de3f79c3a14df45da56d594`  
		Last Modified: Mon, 30 Nov 2026 19:48:44 GMT  
		Size: 16.1 MB (16128473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68f657798055abe586051d26fadd8a6c8e3156eb624fb696da94f4a1603dca7d`  
		Last Modified: Mon, 30 Nov 2026 19:48:45 GMT  
		Size: 53.2 MB (53226873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:749e502be718823daf5192e189cf1380aa5a146a59eac9dd3a9d8196f980ca37`  
		Last Modified: Mon, 30 Nov 2026 19:48:43 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9cd575e7f89de95cc5a36183dc40a21f687cb5c9f603ca630b305dd3b9e8c4b`  
		Last Modified: Mon, 30 Nov 2026 19:48:43 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666170f2c317a44d999ee61de03c78c11d2e0f12ee3e280c4e8bd1ee03769aee`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 4.3 KB (4308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7adb22a9c0c926a3408e5785eb9c01f0e945d453be98447a39311e7d6b891e93`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 8.7 MB (8665797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28c9daf6f9e5d3b3787d79a47b8e76c49f1714de01a9fa1ed457d3ef76f74e05`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 3.8 MB (3765249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9fc6eb7e04964a0aede02c9dcd168690e37feaf8cabaa3339ec48c0bee426a5`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 1.4 KB (1431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce8247503f12b5290d4e752d475d23c1c1b17d136899897ef1359fd1968f1fc2`  
		Last Modified: Mon, 30 Nov 2026 20:00:24 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `liquibase:latest` - unknown; unknown

```console
$ docker pull liquibase@sha256:259ae71e16c5008fd0466a3501316e9b225c59a7929e8a293fc98b0b273fbbb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3906503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dba8491578300e2e43522380b89ce439b3ffbb2b85979164ef703783a49f8677`

```dockerfile
```

-	Layers:
	-	`sha256:5360f3f504710c8ec28b2296cc7d260ffba8f154dc770bf0c5abcc29d18681ae`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 3.9 MB (3882174 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48f3bb4ec999bce66c768e7cf1b6b05efa72f52f1f17b6501e5e75c5066518fc`  
		Last Modified: Mon, 30 Nov 2026 20:00:23 GMT  
		Size: 24.3 KB (24329 bytes)  
		MIME: application/vnd.in-toto+json

### `liquibase:latest` - linux; arm64 variant v8

```console
$ docker pull liquibase@sha256:542ad5216750860039dc9250818a39908e01e797bb8b0cf8ed3e603b3f59e6ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.6 MB (108593154 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86a695af290a70142ab2fa4d7e54dabc81756e0268f593c82ddac89391a4fae8`
-	Entrypoint: `["\/liquibase\/docker-entrypoint.sh"]`
-	Default Command: `["--help"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:45:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:45:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:45:45 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:45:45 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:45:45 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:45:49 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 19:55:44 GMT
RUN groupadd --gid 1001 liquibase &&     useradd --uid 1001 --gid liquibase --create-home --home-dir /liquibase liquibase &&     chown liquibase /liquibase # buildkit
# Mon, 30 Nov 2026 19:55:44 GMT
WORKDIR /liquibase
# Mon, 30 Nov 2026 19:55:45 GMT
ARG LIQUIBASE_VERSION=5.0.1
# Mon, 30 Nov 2026 19:55:45 GMT
ARG LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449
# Mon, 30 Nov 2026 19:55:45 GMT
# ARGS: LIQUIBASE_VERSION=5.0.1 LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449
RUN wget -q -O liquibase-${LIQUIBASE_VERSION}.tar.gz "https://package.liquibase.com/downloads/dockerhub/official/liquibase-${LIQUIBASE_VERSION}.tar.gz" &&     echo "$LB_SHA256 *liquibase-${LIQUIBASE_VERSION}.tar.gz" | sha256sum -c - &&     tar -xzf liquibase-${LIQUIBASE_VERSION}.tar.gz &&     rm liquibase-${LIQUIBASE_VERSION}.tar.gz &&     ln -s /liquibase/liquibase /usr/local/bin/liquibase &&     ln -s /liquibase/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh &&     liquibase --version # buildkit
# Mon, 30 Nov 2026 19:55:45 GMT
ARG LPM_VERSION=0.2.14
# Mon, 30 Nov 2026 19:55:45 GMT
ARG LPM_SHA256=28750d84bf76d32ba3a2d51674a1b4e14205523c87e4655b2cd8de68b916758e
# Mon, 30 Nov 2026 19:55:45 GMT
ARG LPM_SHA256_ARM=541a220aa3c3227cc0fb40b15976b11011568a06a6499af090258bf604f45cc0
# Mon, 30 Nov 2026 19:55:45 GMT
LABEL org.opencontainers.image.description=Liquibase Container Image
# Mon, 30 Nov 2026 19:55:45 GMT
LABEL org.opencontainers.image.licenses=FSL-1.1-ALv2
# Mon, 30 Nov 2026 19:55:45 GMT
LABEL org.opencontainers.image.vendor=Liquibase
# Mon, 30 Nov 2026 19:55:45 GMT
LABEL org.opencontainers.image.version=5.0.1
# Mon, 30 Nov 2026 19:55:45 GMT
LABEL org.opencontainers.image.documentation=https://docs.liquibase.com
# Mon, 30 Nov 2026 19:55:51 GMT
# ARGS: LIQUIBASE_VERSION=5.0.1 LB_SHA256=3ae11ccdcd4c080e421e5fd043bdbd624d56fcfc9b294d5d9d898cb8b074e449 LPM_VERSION=0.2.14 LPM_SHA256=28750d84bf76d32ba3a2d51674a1b4e14205523c87e4655b2cd8de68b916758e LPM_SHA256_ARM=541a220aa3c3227cc0fb40b15976b11011568a06a6499af090258bf604f45cc0
RUN apt-get update &&     apt-get -yqq install unzip --no-install-recommends &&     rm -rf /var/lib/apt/lists/* &&     mkdir /liquibase/bin &&     arch="$(dpkg --print-architecture)" &&     case "$arch" in     amd64)  DOWNLOAD_ARCH=""  ;;     arm64)  DOWNLOAD_ARCH="-arm64" && LPM_SHA256=$LPM_SHA256_ARM ;;     *) echo >&2 "error: unsupported architecture '$arch'" && exit 1 ;;     esac && wget -q -O lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip "https://github.com/liquibase/liquibase-package-manager/releases/download/v${LPM_VERSION}/lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip" &&     echo "$LPM_SHA256 *lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip" | sha256sum -c - &&     unzip lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip -d bin/ &&     rm lpm-${LPM_VERSION}-linux${DOWNLOAD_ARCH}.zip &&     apt-get purge -y --auto-remove unzip &&     ln -s /liquibase/bin/lpm /usr/local/bin/lpm &&     lpm --version # buildkit
# Mon, 30 Nov 2026 19:55:51 GMT
ENV LIQUIBASE_HOME=/liquibase
# Mon, 30 Nov 2026 19:55:51 GMT
ENV DOCKER_LIQUIBASE=true
# Mon, 30 Nov 2026 19:55:51 GMT
COPY docker-entrypoint.sh ./ # buildkit
# Mon, 30 Nov 2026 19:55:51 GMT
COPY liquibase.docker.properties ./ # buildkit
# Mon, 30 Nov 2026 19:55:51 GMT
USER liquibase:liquibase
# Mon, 30 Nov 2026 19:55:51 GMT
ENTRYPOINT ["/liquibase/docker-entrypoint.sh"]
# Mon, 30 Nov 2026 19:55:51 GMT
CMD ["--help"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20b3667d799d78749a8c8755934d9e6641cac25e74a5675269bd342a29dd48e7`  
		Last Modified: Mon, 30 Nov 2026 19:46:02 GMT  
		Size: 16.1 MB (16063599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:139254a0d5479e1b4cc915035e1d8013375a24de242a4477fb8c0f356952fee0`  
		Last Modified: Mon, 30 Nov 2026 19:46:03 GMT  
		Size: 52.4 MB (52411858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62bb978c88feaf32275795577fdb94e7c9d593431fa53bcf663c0ac8976663f1`  
		Last Modified: Mon, 30 Nov 2026 19:46:02 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:563b2afb92ab81c3a0a0af014758c96d94af1ca7558334c008984d346b2fdec4`  
		Last Modified: Mon, 30 Nov 2026 19:46:02 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4565f2a85c10531efe6f27ad286e144b955a5cd830f328147d3e9ffb81269d64`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 4.3 KB (4313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:351b0228734742f7acbeb9b54fba3e304a90f7a0a28a3cba5f7491ab19e2ecf2`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 8.7 MB (8665790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4f06a69489e69ab886bb77425dc55366d3608ac7c915dd258c2c81aa91664e3`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 3.4 MB (3441937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e172940596d688c15ef721b28136f99bbb19b86eb7a424652af4d57b63db24bb`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 1.4 KB (1431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba5428adace6f7a4f5e3d9954409a0524200b77563f19149d6448c394ce5528`  
		Last Modified: Mon, 30 Nov 2026 19:56:00 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `liquibase:latest` - unknown; unknown

```console
$ docker pull liquibase@sha256:b2fc1826f03cac3ef8a09bfd75fad7b7d5cfc56650b66a350caaa15a90aa10e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3906293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00ffd10f0227902f4704a8cb1b8979e41c659f05c6d0f83b6c2d34835605da3c`

```dockerfile
```

-	Layers:
	-	`sha256:0b115aada38e647c4752a5a6ba0abd439517eb3e6d512a1f9fcc159d1d6f1f9f`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 3.9 MB (3881842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb8941cca579c0eb28202542d3e99f851f5638250ad2715a802fadd8ab00421b`  
		Last Modified: Mon, 30 Nov 2026 19:55:59 GMT  
		Size: 24.5 KB (24451 bytes)  
		MIME: application/vnd.in-toto+json
