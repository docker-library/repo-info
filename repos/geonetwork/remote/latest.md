## `geonetwork:latest`

```console
$ docker pull geonetwork@sha256:b5fb4d95556e09aa3e09dd0c8fded48d4fa9d9e29c81281d7988aae2a20d659d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `geonetwork:latest` - linux; amd64

```console
$ docker pull geonetwork@sha256:47815d9ec77395d133993d28930f4f3a5ddd8e389e4b69ed5cf420ccd8546f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **380.1 MB (380084363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dab915c3f0625361f62ccda69cc1de7910902051c3f34e8c7668b6b9d53bea44`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:33:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:33:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:33:02 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:33:02 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:33:02 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 16 Dec 2026 02:33:06 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:33:06 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:55:19 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:55:19 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:19 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:55:19 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:55:19 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:19 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:19 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 04:55:19 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 04:55:19 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 04:55:20 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:55:23 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:55:24 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:55:24 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:55:24 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:55:24 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 05:26:26 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 16 Dec 2026 05:26:26 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 16 Dec 2026 05:26:26 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 16 Dec 2026 05:26:26 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 16 Dec 2026 05:26:26 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 16 Dec 2026 05:26:26 GMT
ENV GN_FILE=geonetwork.war
# Wed, 16 Dec 2026 05:26:26 GMT
ENV GN_VERSION=4.4.13
# Wed, 16 Dec 2026 05:26:26 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 16 Dec 2026 05:26:50 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 16 Dec 2026 05:26:50 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 16 Dec 2026 05:26:50 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 16 Dec 2026 05:26:50 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 05:26:50 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 16 Dec 2026 05:26:50 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 05:26:50 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4335c011abb8db989eed9f6fd617f7ac51eee9df8a4defc1ecc8ba69468c93e8`  
		Last Modified: Wed, 16 Dec 2026 02:33:45 GMT  
		Size: 17.0 MB (16963252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c9360001516b061eb5edd5ce32d7b669765eebf20d825b129237ffabb70230d`  
		Last Modified: Wed, 16 Dec 2026 02:33:46 GMT  
		Size: 47.4 MB (47362174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7055c71a0ae3a0fae6b5b3b52839d99c8de68b43afd692da4276056382ab6af6`  
		Last Modified: Wed, 16 Dec 2026 02:33:44 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2303359dc585a0cd1d9f1542be70222939aab6df1e8150c9338853d1be7590f9`  
		Last Modified: Wed, 16 Dec 2026 02:33:44 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451b0f11ff62476ab38e36f7d9722955eaf80f8fe9fae78302a45e1bb613a6fd`  
		Last Modified: Wed, 16 Dec 2026 04:56:02 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c1d8f8f3c855616ec3ac27a93e1847f8d6c9169eaafc9395e8e6c200fb1985d`  
		Last Modified: Wed, 16 Dec 2026 04:56:02 GMT  
		Size: 14.2 MB (14241147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29148bbf5f6bacd44839e31c6d99d98c27e50831a5c28819c0d9cc3de950d7d1`  
		Last Modified: Wed, 16 Dec 2026 04:56:02 GMT  
		Size: 225.4 KB (225369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:615e512ce580f329c8eb5889c990da2dc28ee68b21942a125d2d8f45e42f7742`  
		Last Modified: Wed, 16 Dec 2026 05:27:57 GMT  
		Size: 239.7 KB (239696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a8150dc358a91ae3d9ff324707de9c3d1c8a1619eca307cfca77b89fceb7b3`  
		Last Modified: Wed, 16 Dec 2026 05:28:02 GMT  
		Size: 271.3 MB (271250044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc4b2080b40d26cac0cd74226eaeab36ed80d266cf1ef78dc6c9aefd48ecc0b0`  
		Last Modified: Wed, 16 Dec 2026 05:27:57 GMT  
		Size: 320.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1403f3e1446be35dc17649967ee5209637c08b4699f3244ddd1e124aae99e54d`  
		Last Modified: Wed, 16 Dec 2026 05:27:57 GMT  
		Size: 3.0 KB (3013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c846d0b56e27aae244103b666b97b2ae712a5ab936707c4a1d4c3c0d2ab2862`  
		Last Modified: Wed, 16 Dec 2026 05:27:58 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:a179284e490ab62f8ec752c3195730d9e71976abb7e2f71850d2ad74594ab097
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4560294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f784cece72ffb9345076c42d36bd0888082f695bd3114cf86541d5c24ee84ff`

```dockerfile
```

-	Layers:
	-	`sha256:d2e3974a481a16ab841134cb1a0ca1310ec347d4a666e3e8c098653ac4fc5a86`  
		Last Modified: Wed, 16 Dec 2026 05:27:57 GMT  
		Size: 4.5 MB (4534736 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d29b008a39634321b83e5f4f1576d442f6228d7d57792423dacffdbcef6393`  
		Last Modified: Wed, 16 Dec 2026 05:27:57 GMT  
		Size: 25.6 KB (25558 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; arm variant v7

```console
$ docker pull geonetwork@sha256:41147cf14b663d2b5bd814b30006e3e3d26ef3b63990243b278cdc736282fa3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **374.5 MB (374543838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc9b58910412cbab1cdb9cf572f375c1e99560cc07a59c3989b2344046ae999f`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:18 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:18 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:18 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:22 GMT
ADD file:f03edd0fb3aac1877f2f30a3079a66c72aa2997df018b355455eb4616350a0aa in / 
# Mon, 14 Dec 2026 21:29:22 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:39:09 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:39:09 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:39:09 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:39:09 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:39:09 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 16 Dec 2026 02:39:14 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:39:14 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:39:14 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:39:14 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:28:41 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:28:41 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:28:41 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:28:41 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:28:41 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:28:41 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:28:41 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 04:28:41 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 04:28:41 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 04:28:42 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:28:46 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:28:47 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:28:47 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:28:47 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:28:47 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 05:11:52 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 16 Dec 2026 05:11:52 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 16 Dec 2026 05:11:52 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 16 Dec 2026 05:11:52 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 16 Dec 2026 05:11:52 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 16 Dec 2026 05:11:52 GMT
ENV GN_FILE=geonetwork.war
# Wed, 16 Dec 2026 05:11:52 GMT
ENV GN_VERSION=4.4.13
# Wed, 16 Dec 2026 05:11:52 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 16 Dec 2026 05:12:35 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 16 Dec 2026 05:12:35 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 16 Dec 2026 05:12:35 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 16 Dec 2026 05:12:35 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 05:12:35 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 16 Dec 2026 05:12:35 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 05:12:35 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:04dc5182560ae1d69a7fcc5fefba124b1afed7511eafd95cd4abd859fb2d8178`  
		Last Modified: Mon, 14 Dec 2026 22:16:11 GMT  
		Size: 26.9 MB (26932608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e809a8526153890126ba8047e113a7dfc205b6448f8a9dc71105eb1acec4aa1`  
		Last Modified: Wed, 16 Dec 2026 02:40:01 GMT  
		Size: 16.3 MB (16286763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10e9fc2f257f48c4c26118bac1f0ce98fbc810f96d9b3ed1a1ab29c9cf944efb`  
		Last Modified: Wed, 16 Dec 2026 02:40:02 GMT  
		Size: 45.5 MB (45470818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ddc7eda9faed4b9a9cefffeba70cfa79311940b675d58642591599ef289ee40`  
		Last Modified: Wed, 16 Dec 2026 02:40:00 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef53dfb36846a6f8c7606e3d7f89375f12177124e61c627941b8faef90e5a9d6`  
		Last Modified: Wed, 16 Dec 2026 02:40:00 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f51fe0dd58882c75a7886794179b65a3c7427b8ba501cd1da7d5b17962917d`  
		Last Modified: Wed, 16 Dec 2026 04:29:25 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78932d1226ac7b7bb09aa224de4ea7f5c69362736e02d792a4969c0468de2935`  
		Last Modified: Wed, 16 Dec 2026 04:29:26 GMT  
		Size: 14.2 MB (14172884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca94f15376abea15c243398a4f948e2efab82b7a422e152e1711cc68fd4e41af`  
		Last Modified: Wed, 16 Dec 2026 04:29:25 GMT  
		Size: 196.9 KB (196939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a896a861a705d673404eb7a95b6e1d28ddcda255645c5e0f20173805bc4d4784`  
		Last Modified: Wed, 16 Dec 2026 05:13:47 GMT  
		Size: 226.8 KB (226828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3c8fd3251d5249f017f3de0448ff030f46840e115d1f4afe34415ce0e44aec3`  
		Last Modified: Wed, 16 Dec 2026 05:13:52 GMT  
		Size: 271.3 MB (271250145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4e402584930b7b7f1e3ac5d100ff9cc6b55320592d5578c31e94a4659deb87a`  
		Last Modified: Wed, 16 Dec 2026 05:13:47 GMT  
		Size: 317.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6afb828de12e2f4e05b47b2d40caf559a8e143b011e47c30465d532c3f9c9ae1`  
		Last Modified: Wed, 16 Dec 2026 05:13:47 GMT  
		Size: 3.0 KB (3010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb8a54386c82f63447945ef46f31928101c8db5a586235240365bb4345fe7830`  
		Last Modified: Wed, 16 Dec 2026 05:13:48 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:a761266e0ab38fc5967f05f9d63053e4d4cdfb6eaac851680ae39be5f1454b8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4563990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:920ed814e34d4cbd346b36fb5cfd8eb5c67bb5f00e75c250fe53aa3c71b4e013`

```dockerfile
```

-	Layers:
	-	`sha256:9ea84cc601cf06f6dd108c3e145e9c3147d32daa45392d0f4b1c87ccc28a257f`  
		Last Modified: Wed, 16 Dec 2026 05:13:47 GMT  
		Size: 4.5 MB (4538339 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8544414bb456336a56094775d4fa503c9d6b0a22e067deb3e6b7f9a870ea28bd`  
		Last Modified: Wed, 16 Dec 2026 05:13:47 GMT  
		Size: 25.7 KB (25651 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; arm64 variant v8

```console
$ docker pull geonetwork@sha256:92ee5f27602a3e870027a7136ea0364b40512d1c70107510e2e06eaf3c8d7332
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **377.6 MB (377594497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:765706f9e36db50b507d77abee2376bd6729bdc1ad58badb6f03188691cc4b36`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:33:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:33:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:33:59 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:33:59 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:33:59 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 16 Dec 2026 02:34:02 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:02 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:02 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:02 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 05:32:36 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 05:32:36 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:32:36 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 05:32:38 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 05:32:38 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:38 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:38 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 05:32:38 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 05:32:38 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 05:32:38 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 05:32:42 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:32:43 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 05:32:43 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 05:32:43 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 05:32:43 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 06:11:31 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 16 Dec 2026 06:11:31 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 16 Dec 2026 06:11:31 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 16 Dec 2026 06:11:31 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 16 Dec 2026 06:11:31 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 16 Dec 2026 06:11:31 GMT
ENV GN_FILE=geonetwork.war
# Wed, 16 Dec 2026 06:11:31 GMT
ENV GN_VERSION=4.4.13
# Wed, 16 Dec 2026 06:11:31 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 16 Dec 2026 06:11:40 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 16 Dec 2026 06:11:40 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 16 Dec 2026 06:11:40 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 16 Dec 2026 06:11:40 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:11:40 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 16 Dec 2026 06:11:40 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 06:11:40 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9069401cfd940695adb0c61734a7caec5b904ab34ff79990fbf8d3a3b21a80e`  
		Last Modified: Wed, 16 Dec 2026 02:34:45 GMT  
		Size: 17.0 MB (16978291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adedc26ac9b22793d2d808ff776da355d1b4743265876c23a5e83f150db52f6c`  
		Last Modified: Wed, 16 Dec 2026 02:34:45 GMT  
		Size: 45.7 MB (45678843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ee1eef378e70d1b2ccec7da6c38b4da291a6003b996d74f0005c2c269ada9f6`  
		Last Modified: Wed, 16 Dec 2026 02:34:44 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21375517cbfc56ff91588d72f30aaae3ea107946dae62b1b6485bfca17d2227`  
		Last Modified: Wed, 16 Dec 2026 02:34:44 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57d4101056a025106a30e6c5b88001ba8ea8475e9e8e3fb6e8ec4bf0c6952c0`  
		Last Modified: Wed, 16 Dec 2026 05:33:20 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b0019b743438d34584de1fd85dc1fd7d5afea5f6a39c830802f54bfc259d7c`  
		Last Modified: Wed, 16 Dec 2026 05:33:21 GMT  
		Size: 14.2 MB (14248106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c08874f9cad66be6a07e7716892a87b1cab064f70872b08737984fc7f9888776`  
		Last Modified: Wed, 16 Dec 2026 05:33:20 GMT  
		Size: 225.8 KB (225799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9218296b506a7b7326a5b6251393c98d6a6dfad12fbf3b58d60c1156eb5a7795`  
		Last Modified: Wed, 16 Dec 2026 06:12:50 GMT  
		Size: 238.8 KB (238814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04842001f60ef76828bd434f4f44aa45db9519d9e861464c4d8cfa1aae03f692`  
		Last Modified: Wed, 16 Dec 2026 06:12:55 GMT  
		Size: 271.3 MB (271250088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1652867149e47674dffa8fdea524c3faf1b87c9e55e203a83f3c9ee5a5f10dd0`  
		Last Modified: Wed, 16 Dec 2026 06:12:50 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb0e47ae392d2d4dece58eb3a096af2fc6f94697fc3a10fd6c359674850b835`  
		Last Modified: Wed, 16 Dec 2026 06:12:50 GMT  
		Size: 3.0 KB (3006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b98e1878b6f05ed80710b43f1e6277105b332ce4d339692c0e89ae8b0c3525ad`  
		Last Modified: Wed, 16 Dec 2026 06:12:51 GMT  
		Size: 697.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:a608c1ed987cb0ec1d2a9f4c9d12474831935a2878b920f60c24b5571dfc1c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4561503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fc9df90a22a3407a444eaca3cfad366f3b26ab3532f05bc4d653f75178491de`

```dockerfile
```

-	Layers:
	-	`sha256:0ad430c4d7a64d364be449b895fb6d608a2eeb37a4752f7e0db0ecbe9c8c1696`  
		Last Modified: Wed, 16 Dec 2026 06:12:50 GMT  
		Size: 4.5 MB (4535826 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a1d4db2a7d1f1bc7c880966e6e675f5108b3ff708b381eab493725628faec38`  
		Last Modified: Wed, 16 Dec 2026 06:12:50 GMT  
		Size: 25.7 KB (25677 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; ppc64le

```console
$ docker pull geonetwork@sha256:103c4ef81fe4af87b29d5e3626cb1591ec125f068a0e1f5af5893c18b2504c2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.7 MB (402659152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed3a7a967297fbb8a3663724901a0e380e02c08db45411fd627a33355fb81ef8`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 02 Dec 2026 05:07:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:07:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:07:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:07:14 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:07:14 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:08:50 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:08:51 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:08:52 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:08:52 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 08:58:03 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 08:58:03 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:58:03 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 08:58:04 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 08:58:04 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 08:58:04 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 08:58:04 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 08:58:04 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 02 Dec 2026 08:58:04 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 09 Dec 2026 02:22:51 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 09 Dec 2026 02:23:32 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 02:23:36 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 09 Dec 2026 02:23:36 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 02:23:36 GMT
ENTRYPOINT []
# Wed, 09 Dec 2026 02:23:36 GMT
CMD ["catalina.sh" "run"]
# Wed, 09 Dec 2026 03:08:49 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 09 Dec 2026 03:08:49 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 09 Dec 2026 03:08:49 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 09 Dec 2026 03:08:49 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 09 Dec 2026 03:08:49 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 09 Dec 2026 03:08:49 GMT
ENV GN_FILE=geonetwork.war
# Wed, 09 Dec 2026 03:08:49 GMT
ENV GN_VERSION=4.4.13
# Wed, 09 Dec 2026 03:08:49 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 09 Dec 2026 03:09:02 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 09 Dec 2026 03:09:02 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 09 Dec 2026 03:09:02 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 09 Dec 2026 03:09:02 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 03:09:02 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 09 Dec 2026 03:09:02 GMT
CMD ["catalina.sh" "run"]
# Wed, 09 Dec 2026 03:09:02 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67cea2d5e2f875110e73bfcfc81165601a01fc60325cc24fdba86d5cc77a3091`  
		Last Modified: Wed, 02 Dec 2026 05:08:07 GMT  
		Size: 21.5 MB (21466765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08b86c1cb7cf3d8e63682d0becf99bc04bd68682867c57b23f407dc6ce18c74d`  
		Last Modified: Wed, 02 Dec 2026 05:09:23 GMT  
		Size: 42.4 MB (42392352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef2d0111c702d2aad116be67d739a00676434c0f6f861247dd63d0091fa1e11`  
		Last Modified: Wed, 02 Dec 2026 05:09:22 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8334c1112ad27db22ff983f5828b5fa3206a6287f3448c18cf076608d29c38f1`  
		Last Modified: Wed, 02 Dec 2026 05:09:22 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df369e3eb9ab67f6763e20e45d4c1ed20b792fa6506719b51897d56aa2f2e19a`  
		Last Modified: Wed, 02 Dec 2026 08:58:41 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:869d70856e449eb2124d03897164f6c29bb002ec87d40206734cc4b0dad88ae4`  
		Last Modified: Wed, 09 Dec 2026 02:24:00 GMT  
		Size: 14.3 MB (14274721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08e7929c26ea01355d3eb05c357397dbddbf1da41508d47edd03eb821a71c01`  
		Last Modified: Wed, 09 Dec 2026 02:24:00 GMT  
		Size: 18.6 MB (18587116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ced7277ee4a2637901f776561ef9448c178592cad11743358e759173c5a388a1`  
		Last Modified: Wed, 09 Dec 2026 03:09:52 GMT  
		Size: 271.4 KB (271426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1050b53da8250d528a83d97c2d7695c2054436aae524ed2be510a7487bb220ae`  
		Last Modified: Wed, 09 Dec 2026 03:09:58 GMT  
		Size: 271.3 MB (271250127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0e468a109e81693579cbc2ef5bccd56ca6263f2f2e3c84994bb1102e282d017`  
		Last Modified: Wed, 09 Dec 2026 03:09:52 GMT  
		Size: 322.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:391137f7665171912ae2e87e8b3b5417fab374b30c79d7d17f5fd6d269fd9fae`  
		Last Modified: Wed, 09 Dec 2026 03:09:52 GMT  
		Size: 3.0 KB (3014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69fc7392c599ea45ea3a6c4930c3bc5123336575e2bf3218f0956ce32b28e91`  
		Last Modified: Wed, 09 Dec 2026 03:09:53 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:afb57d34d5939abb3339e26abedfee9645e106cc9d61524a8877e0b92e3a2ee7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4108932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53aec46f3a7f741646262e24a54b4ada299cd8bd3850e8b9a65a80cdc0c16f0b`

```dockerfile
```

-	Layers:
	-	`sha256:b6f10273d6891eea07c2abc068a7cc884847e8ee998b8948a7c270465b5ae1a9`  
		Last Modified: Wed, 09 Dec 2026 03:09:52 GMT  
		Size: 4.1 MB (4083317 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df34b651e633093f0ccbff884fa19c4c779994f5b83696b21313f1dcd6c2739e`  
		Last Modified: Wed, 09 Dec 2026 03:09:52 GMT  
		Size: 25.6 KB (25615 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; s390x

```console
$ docker pull geonetwork@sha256:d51fe59e0eabba0209776623fb9624c276e43d82e8decf02f063f2b246707cdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **374.6 MB (374566732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ebb7f8e012b9d7146bf8a714d0b7d6c308822add000206e068431c965bbc093`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:00:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:00:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:00:49 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:00:49 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:00:49 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 16 Dec 2026 04:00:51 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:00:51 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:00:51 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:00:51 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 06:33:49 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 06:33:49 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 06:33:49 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 06:33:49 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 06:33:49 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 06:33:49 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 06:33:49 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 06:33:49 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 06:33:49 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 06:35:59 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 06:36:02 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:36:03 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 06:36:03 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 06:36:03 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 06:36:03 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 07:54:53 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 16 Dec 2026 07:54:53 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 16 Dec 2026 07:54:53 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 16 Dec 2026 07:54:53 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 16 Dec 2026 07:54:53 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 16 Dec 2026 07:54:53 GMT
ENV GN_FILE=geonetwork.war
# Wed, 16 Dec 2026 07:54:53 GMT
ENV GN_VERSION=4.4.13
# Wed, 16 Dec 2026 07:54:53 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 16 Dec 2026 07:55:04 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 16 Dec 2026 07:55:04 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 16 Dec 2026 07:55:04 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 16 Dec 2026 07:55:04 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 07:55:04 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 16 Dec 2026 07:55:04 GMT
CMD ["catalina.sh" "run"]
# Wed, 16 Dec 2026 07:55:04 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0a2bc14e786a48fe19bc65641b966047bc110e42127d3aa8415777030d69a31`  
		Last Modified: Wed, 16 Dec 2026 04:01:41 GMT  
		Size: 17.6 MB (17560338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5044bf0633ca148c7db1e94d27ff596db505db6a21c78a9002b203760748524`  
		Last Modified: Wed, 16 Dec 2026 04:01:41 GMT  
		Size: 41.0 MB (41041016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5173a8d14bde309239ea9b94eee6544006210d9d6c30776da42637537ff8acdc`  
		Last Modified: Wed, 16 Dec 2026 04:01:41 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d5b7b08f1ed8db504fdc43b866812bc7c31c94bc5b1fb9dabf1552dfc595946`  
		Last Modified: Wed, 16 Dec 2026 04:01:41 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20adcc0c88d52f75b0b552e063fbb30180eb52f7851765140877dcc95231047d`  
		Last Modified: Wed, 16 Dec 2026 06:34:34 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd3721b0e6d53556af574bc8bd79cdd7672f551513462fd3dcaedf2780d661c`  
		Last Modified: Wed, 16 Dec 2026 06:36:41 GMT  
		Size: 14.2 MB (14247031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51d88ecbdd864519c32223ed905186c4ab0d562d4181c30278606895053b6628`  
		Last Modified: Wed, 16 Dec 2026 06:36:40 GMT  
		Size: 233.4 KB (233438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:299fe25e300692b9dd0336fa8b346c7e5a4a036f73078ada234a5c01538ff1b3`  
		Last Modified: Wed, 16 Dec 2026 07:56:24 GMT  
		Size: 250.8 KB (250802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59b8a7b60fa3570787e25d115bd242cb293accca841d85596e64f82287053557`  
		Last Modified: Wed, 16 Dec 2026 07:56:28 GMT  
		Size: 271.3 MB (271250089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25959999d8775ca240f8b760d039320f0c4692ee91cdcd5f6b16efbc6e1ea11e`  
		Last Modified: Wed, 16 Dec 2026 07:56:24 GMT  
		Size: 317.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aba84ca2e06b8b9aae0746c46bb02b3b893eb16336fe925fa3333249f777018`  
		Last Modified: Wed, 16 Dec 2026 07:56:24 GMT  
		Size: 3.0 KB (3010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d51ddf13997de1cea398a765d0f10510536d22deaeaad6040f98ab3accb73a`  
		Last Modified: Wed, 16 Dec 2026 07:56:25 GMT  
		Size: 698.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:37f71c9601f86128651788b5d6672c599146e63a059310f280b3a60970652ca4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4561252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08c3966a1d5b7a5495718ea7f706ccc687012b69c72f4b37a999c20e24a47628`

```dockerfile
```

-	Layers:
	-	`sha256:4f2116492c6ffa3ce0d1d40d0e1875a9e0df115a9de3cfd972de32380ef7c8de`  
		Last Modified: Wed, 16 Dec 2026 07:56:24 GMT  
		Size: 4.5 MB (4535695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:800742ab8b713133b529290ba9d1f72d08b2ce42901874d741c0b0cc59d8a152`  
		Last Modified: Wed, 16 Dec 2026 07:56:24 GMT  
		Size: 25.6 KB (25557 bytes)  
		MIME: application/vnd.in-toto+json
