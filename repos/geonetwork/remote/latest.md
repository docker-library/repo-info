## `geonetwork:latest`

```console
$ docker pull geonetwork@sha256:3cdaaf077979795a863e673ec2cc097f0e420fc3eb9f832e79df38706abee0dc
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
$ docker pull geonetwork@sha256:091b8bbeabe6942e9ef22dc6e1aaec8dbfc7ca33b2c2c8b0f48cbffe601b8afc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.4 MB (399428002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72074e7be17ec400cb520af88141ffd17583640d21d3734a1b56424bdf351084`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 02 Dec 2026 05:09:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:36 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:36 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:36 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:09:39 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 08 Dec 2026 21:56:20 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 08 Dec 2026 21:56:20 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:56:20 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 08 Dec 2026 21:56:20 GMT
WORKDIR /usr/local/tomcat
# Tue, 08 Dec 2026 21:56:20 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 21:56:20 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 21:56:20 GMT
ENV TOMCAT_MAJOR=9
# Tue, 08 Dec 2026 21:56:20 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 08 Dec 2026 21:56:20 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 21:56:20 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 21:56:32 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:56:32 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 21:56:32 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 21:56:32 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 21:56:32 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:03:02 GMT
ENV DATA_DIR=/catalogue-data
# Tue, 08 Dec 2026 22:03:02 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Tue, 08 Dec 2026 22:03:02 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Tue, 08 Dec 2026 22:03:02 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Tue, 08 Dec 2026 22:03:02 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Tue, 08 Dec 2026 22:03:02 GMT
ENV GN_FILE=geonetwork.war
# Tue, 08 Dec 2026 22:03:02 GMT
ENV GN_VERSION=4.4.13
# Tue, 08 Dec 2026 22:03:02 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Tue, 08 Dec 2026 22:03:11 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Tue, 08 Dec 2026 22:03:11 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Tue, 08 Dec 2026 22:03:11 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Tue, 08 Dec 2026 22:03:11 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Tue, 08 Dec 2026 22:03:11 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Tue, 08 Dec 2026 22:03:11 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:03:11 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd11aa3c52b23f6514c427e16180469197c9903b3a17c9ee41ab25d4d4c059a7`  
		Last Modified: Wed, 02 Dec 2026 05:09:52 GMT  
		Size: 19.4 MB (19365160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c4edeb0205f4c06bd146ae4e2ebdeb344bf5e0b4453792b0e2b9f636842731`  
		Last Modified: Wed, 02 Dec 2026 05:09:52 GMT  
		Size: 47.4 MB (47361762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ddcc57b44a157863c7be4a6a47c6c936b5c0ada40b1a4334cd3d40f49b0ddb8`  
		Last Modified: Wed, 02 Dec 2026 05:09:51 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e2e336093a9c456eef88334dfb820b677826a9c8926eed08e7724c616b044bf`  
		Last Modified: Wed, 02 Dec 2026 05:09:50 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e901eb509888debfb18888e4c2fa3277d0ab7cc9ba51dc70496609ed1001e4b1`  
		Last Modified: Tue, 08 Dec 2026 21:56:41 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3678feb873d3e7cbcf0e4f3f96fed8a785320a5e5d38dce69591d6e5e7153537`  
		Last Modified: Tue, 08 Dec 2026 21:56:42 GMT  
		Size: 14.2 MB (14241197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60531aeff0c097a3e728c2722860ca5c3ec19434255a0595f2d72d8fe48657d8`  
		Last Modified: Tue, 08 Dec 2026 21:56:42 GMT  
		Size: 17.2 MB (17168093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23cb59b6d2f3ab2bc32d85dc246dbeb494f1c4abf7e18cdf65293e600a8f358b`  
		Last Modified: Tue, 08 Dec 2026 22:03:34 GMT  
		Size: 241.0 KB (240971 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a2f38bcaf8b2981d8958cca2e4277589d71ac2788438873dde9a593ba41a523`  
		Last Modified: Tue, 08 Dec 2026 22:03:39 GMT  
		Size: 271.3 MB (271250152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0be116fad86c1f468c88e6a8aa0d70960f1b520844a13d197360f85b6ffaabe0`  
		Last Modified: Tue, 08 Dec 2026 22:03:34 GMT  
		Size: 319.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89848f7bf86fb0c73522c49b8cdc21d4651d0ccfa0917a47801d4cac76076655`  
		Last Modified: Tue, 08 Dec 2026 22:03:34 GMT  
		Size: 3.0 KB (3006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdb28441b6ba4c00c225a35f9961017348778d36147028dff4480dfdf2b306ed`  
		Last Modified: Tue, 08 Dec 2026 22:03:35 GMT  
		Size: 697.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:df06c4820b100e637f4e0db0ec1d37b90dd0e14740c86061a77373c05740de99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4106050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58b87f6641e1bb03dd864dfea66865d8fd357d18bb5309dfe1dd9bdabdb16811`

```dockerfile
```

-	Layers:
	-	`sha256:1050be782e89539946a3cf4a424c5073fc0bbcb0ec600c232fe1cfd319e7ca17`  
		Last Modified: Tue, 08 Dec 2026 22:03:34 GMT  
		Size: 4.1 MB (4080480 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51c42ef67f0e2aea42d1fd8d0ad8896f98dd4bb3b2b6ca7e0b87b8be08ae2590`  
		Last Modified: Tue, 08 Dec 2026 22:03:33 GMT  
		Size: 25.6 KB (25570 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; arm variant v7

```console
$ docker pull geonetwork@sha256:791f36c07539f80377b12c7337e53cfb399968a78db256b2f7c0d00b0cdfb4d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **392.2 MB (392178284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26f64517f0df618401b32f4e88229752ca9ea116928c97ac85f3250300edced6`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 02 Dec 2026 05:07:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:07:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:07:45 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:07:45 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:07:45 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:07:49 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:07:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:07:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:07:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 08 Dec 2026 22:08:58 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 08 Dec 2026 22:08:58 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:08:58 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 08 Dec 2026 22:08:58 GMT
WORKDIR /usr/local/tomcat
# Tue, 08 Dec 2026 22:08:58 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:08:58 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:08:58 GMT
ENV TOMCAT_MAJOR=9
# Tue, 08 Dec 2026 22:08:58 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 08 Dec 2026 22:08:58 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:08:59 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:09:16 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:09:17 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:09:17 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:09:17 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:09:17 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:45:50 GMT
ENV DATA_DIR=/catalogue-data
# Tue, 08 Dec 2026 22:45:50 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Tue, 08 Dec 2026 22:45:50 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Tue, 08 Dec 2026 22:45:50 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Tue, 08 Dec 2026 22:45:50 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Tue, 08 Dec 2026 22:45:50 GMT
ENV GN_FILE=geonetwork.war
# Tue, 08 Dec 2026 22:45:50 GMT
ENV GN_VERSION=4.4.13
# Tue, 08 Dec 2026 22:45:50 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Tue, 08 Dec 2026 22:45:59 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Tue, 08 Dec 2026 22:46:00 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Tue, 08 Dec 2026 22:46:00 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Tue, 08 Dec 2026 22:46:00 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Tue, 08 Dec 2026 22:46:00 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Tue, 08 Dec 2026 22:46:00 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:46:00 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a489f8a77bea1373c8f2d88de9e4028ee0412cd561c8021b3a7865171186df3`  
		Last Modified: Wed, 02 Dec 2026 05:08:01 GMT  
		Size: 18.1 MB (18070983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7de6e84941e36e921888b683b5ce89e17cfb3aeb52749e80e70e7a79ec949388`  
		Last Modified: Wed, 02 Dec 2026 05:08:02 GMT  
		Size: 45.5 MB (45470903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c5fb5eca144bb80d593be215ac19c421cda1584221c468fc76b2eb73444da87`  
		Last Modified: Wed, 02 Dec 2026 05:08:00 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a9f216a3bfb7e5a388e89448221c01a5711f8305fb5a1e061f9482b89ff0afa`  
		Last Modified: Wed, 02 Dec 2026 05:08:00 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2afc478c2d47f7188c646ec3cbbafb4861cd15bf41b0a2bb175750ee1400a5dc`  
		Last Modified: Tue, 08 Dec 2026 22:09:26 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22616030094f4e810ec1e7af26cc1a05ab90239c31197c236d89a2578b8f7d8c`  
		Last Modified: Tue, 08 Dec 2026 22:09:27 GMT  
		Size: 14.2 MB (14172882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddc62b3f4508f2d02708885aad277deaa80e073616230830541d3e84d882f719`  
		Last Modified: Tue, 08 Dec 2026 22:09:27 GMT  
		Size: 16.1 MB (16052258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be29631efc26dfe657954fa68d227dc2849964ae477c335655abfe7cf1214c4c`  
		Last Modified: Tue, 08 Dec 2026 22:46:24 GMT  
		Size: 228.2 KB (228168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:639e33c5317fed2ffb0d3573b4473977ea55e4a65c1da2d9292f55b3b6f04b8c`  
		Last Modified: Tue, 08 Dec 2026 22:46:31 GMT  
		Size: 271.3 MB (271250152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33a98e66b0483e19ae4fa4edd6db6383a1b7af6083da027ee1c5e93368338b6e`  
		Last Modified: Tue, 08 Dec 2026 22:46:24 GMT  
		Size: 319.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6850fd027e5a016b37994817b9c091b9112137a0e78154cfd95ccf8acdae8fc4`  
		Last Modified: Tue, 08 Dec 2026 22:46:24 GMT  
		Size: 3.0 KB (3010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6b8aa31fab3f9a3df518b9fe27e9bdc4fc6c358d5c538f0899061b41ac91305`  
		Last Modified: Tue, 08 Dec 2026 22:46:25 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:e781816546ff29041621d2ced06d86a29c67d367c4bc780233554fe9504e0d84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4109746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b82513bc44d6a31dc1fc3414cc2332a9c5a7e40b4564fcae403d3d800d29cb`

```dockerfile
```

-	Layers:
	-	`sha256:781c3023da8d543c5e652af6fe97ec9bcb6fd950644ba740b1e188bfbbec27cd`  
		Last Modified: Tue, 08 Dec 2026 22:46:24 GMT  
		Size: 4.1 MB (4084083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5d7cbcbc352611ee23aa2ebd40c8dfbf667e3cb35dd25d7b8bf1743edfb10ae`  
		Last Modified: Tue, 08 Dec 2026 22:46:23 GMT  
		Size: 25.7 KB (25663 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; arm64 variant v8

```console
$ docker pull geonetwork@sha256:8826caf81a7ddf902ea87297c8b31ecb808e1db2bdadffea65be711248bc24c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **396.5 MB (396474593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d842aa8da25c01cbd382605530b5b06e1aad1251ceb73558807bb7268cd0829`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 02 Dec 2026 05:09:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:33 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:33 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:33 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:09:39 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 08 Dec 2026 22:03:42 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 08 Dec 2026 22:03:42 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:03:42 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 08 Dec 2026 22:03:42 GMT
WORKDIR /usr/local/tomcat
# Tue, 08 Dec 2026 22:03:42 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:03:42 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:03:42 GMT
ENV TOMCAT_MAJOR=9
# Tue, 08 Dec 2026 22:03:42 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 08 Dec 2026 22:03:42 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:03:42 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:03:54 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:03:55 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:03:55 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:03:55 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:03:55 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:18:44 GMT
ENV DATA_DIR=/catalogue-data
# Tue, 08 Dec 2026 22:18:44 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Tue, 08 Dec 2026 22:18:44 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Tue, 08 Dec 2026 22:18:44 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Tue, 08 Dec 2026 22:18:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Tue, 08 Dec 2026 22:18:44 GMT
ENV GN_FILE=geonetwork.war
# Tue, 08 Dec 2026 22:18:44 GMT
ENV GN_VERSION=4.4.13
# Tue, 08 Dec 2026 22:18:44 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Tue, 08 Dec 2026 22:18:53 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Tue, 08 Dec 2026 22:18:53 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Tue, 08 Dec 2026 22:18:53 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Tue, 08 Dec 2026 22:18:53 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Tue, 08 Dec 2026 22:18:53 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Tue, 08 Dec 2026 22:18:53 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:18:53 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d2b81e68d0aba73511a1f24005889f189f7951041aff132afc4f04c4385003`  
		Last Modified: Wed, 02 Dec 2026 05:09:51 GMT  
		Size: 19.2 MB (19241336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6b4d0d1aecc106308b8ce3e2b03da5476660176038bfac3804c127bd252316f`  
		Last Modified: Wed, 02 Dec 2026 05:09:52 GMT  
		Size: 45.7 MB (45680178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ddcc57b44a157863c7be4a6a47c6c936b5c0ada40b1a4334cd3d40f49b0ddb8`  
		Last Modified: Wed, 02 Dec 2026 05:09:51 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f4ae69c17804da3b215c6c2d8a530e45d093b65ab3aa645040c0dc0ea0aef30`  
		Last Modified: Wed, 02 Dec 2026 05:09:50 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:530ff1442e4cbe69d9a6228d257e5990ba8d16d1eda949597f6cff14427fa3a8`  
		Last Modified: Tue, 08 Dec 2026 22:04:04 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14c79bd3451e3d92dc453a1c051d16660b80e8686e32e0e812dc37bed0a4ae1c`  
		Last Modified: Tue, 08 Dec 2026 22:04:05 GMT  
		Size: 14.2 MB (14248095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b035a02a8ef566b6aca8daac783b7d78c999729ce816b123d19b9d1432a91d2e`  
		Last Modified: Tue, 08 Dec 2026 22:04:05 GMT  
		Size: 16.8 MB (16843260 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32ab017beb62bf1a7f6750c6cdd5e16c5c8fe7692645a297c07eec8468bb4ace`  
		Last Modified: Tue, 08 Dec 2026 22:19:16 GMT  
		Size: 240.4 KB (240405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47a284a7a5692b39ba1ad1bdd0c1d4a42c1f9d1880de3104486207af2af7536f`  
		Last Modified: Tue, 08 Dec 2026 22:19:21 GMT  
		Size: 271.3 MB (271250092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d145ca1f5e28012578eea87661432eb750058b7a6de30b945c0cb2db6460abce`  
		Last Modified: Tue, 08 Dec 2026 22:19:16 GMT  
		Size: 318.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fed57c48f7bebc4d827ed6ad4a6dc7f3146e8d9260e869f83fe59b35184bea2c`  
		Last Modified: Tue, 08 Dec 2026 22:19:16 GMT  
		Size: 3.0 KB (3007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6abf9dbf6f01f8d2b52b5edc1af7d27b842f83632c790ea0e125a3dc7524f90`  
		Last Modified: Tue, 08 Dec 2026 22:19:17 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:b46d1c39b905c585030c1870e77ddbb094d01e1afa2141c1754c68e42698a7aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4107259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:823c6c3ff11e02d3b4588140603677c91935f616dccbbe2302a1acb6941acd0b`

```dockerfile
```

-	Layers:
	-	`sha256:1b5e8692590c64c409781b89a11e89fa5cc95151665b651b759b058a7c4c5537`  
		Last Modified: Tue, 08 Dec 2026 22:19:16 GMT  
		Size: 4.1 MB (4081570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31864c611142820bb312a272a7de34d2d9df8b8988d720dda44f0bfb30055188`  
		Last Modified: Tue, 08 Dec 2026 22:19:15 GMT  
		Size: 25.7 KB (25689 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; ppc64le

```console
$ docker pull geonetwork@sha256:ad15f0d2f5f26542d27f3da0cd085804650b5707b0579ac45cec0be755779efb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **384.2 MB (384247589 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5b6e7b4312d7d25d860b6a91a98d92fd99bf8c3fa7ee5cb56e268ca2c1c9f8f`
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
ENV TOMCAT_VERSION=9.0.124
# Wed, 02 Dec 2026 08:58:04 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Wed, 02 Dec 2026 09:01:29 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 02 Dec 2026 09:01:37 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 09:01:39 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 02 Dec 2026 09:01:39 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 02 Dec 2026 09:01:39 GMT
ENTRYPOINT []
# Wed, 02 Dec 2026 09:01:39 GMT
CMD ["catalina.sh" "run"]
# Wed, 02 Dec 2026 10:55:15 GMT
ENV DATA_DIR=/catalogue-data
# Wed, 02 Dec 2026 10:55:15 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Wed, 02 Dec 2026 10:55:15 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Wed, 02 Dec 2026 10:55:15 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Wed, 02 Dec 2026 10:55:15 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Wed, 02 Dec 2026 10:55:15 GMT
ENV GN_FILE=geonetwork.war
# Wed, 02 Dec 2026 10:55:15 GMT
ENV GN_VERSION=4.4.13
# Wed, 02 Dec 2026 10:55:15 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Wed, 02 Dec 2026 10:55:28 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Wed, 02 Dec 2026 10:55:29 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Wed, 02 Dec 2026 10:55:29 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Wed, 02 Dec 2026 10:55:30 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 10:55:30 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Wed, 02 Dec 2026 10:55:30 GMT
CMD ["catalina.sh" "run"]
# Wed, 02 Dec 2026 10:55:30 GMT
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
	-	`sha256:ad51adf63abe128f3de7b803f548e8953d083496c813f6718cec9fb42c45f592`  
		Last Modified: Wed, 02 Dec 2026 09:01:57 GMT  
		Size: 14.2 MB (14194571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed1b44cfd7acf9f4641fbc39584b4b7dab020ef5dbdc5b6b2b54239123d4eca9`  
		Last Modified: Wed, 02 Dec 2026 09:01:57 GMT  
		Size: 257.0 KB (257049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca9d83dac45ddc82e9e7bfb22d5261afa444bfc81b39e8fac307d869b2640ecd`  
		Last Modified: Wed, 02 Dec 2026 10:56:25 GMT  
		Size: 270.1 KB (270066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef35ce0b0570002fe1ae9290dbc2bc1efca08a08cc839ba38870e3ab95c27bb8`  
		Last Modified: Wed, 02 Dec 2026 10:56:31 GMT  
		Size: 271.3 MB (271250146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfd8c5ac9e9927e7f284a34c758162c402708267f18e00e510a599d22cb6fcb1`  
		Last Modified: Wed, 02 Dec 2026 10:56:25 GMT  
		Size: 318.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f53cc504c5ffa344293a8183a1c862986cd4138bf67d558c703e76ece78ec7d0`  
		Last Modified: Wed, 02 Dec 2026 10:56:25 GMT  
		Size: 3.0 KB (3013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f6403092962f8d3861ba6bf8384d356c18375cf5c5b2d790ba77b7a997e7aa7`  
		Last Modified: Wed, 02 Dec 2026 10:56:26 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:039446090140d7c043ddd85dcc066198be755fb506d1cc4ea3f39aee60e55a74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4108921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55ff77d78794a1c92dcd8378832e5b9c5544d780714c6859ca56a07be639f843`

```dockerfile
```

-	Layers:
	-	`sha256:e1a712c86a1d9eb7227ad6a5caa395f345822055dd366817b80732426b8d29bf`  
		Last Modified: Wed, 02 Dec 2026 10:56:25 GMT  
		Size: 4.1 MB (4083317 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bcd35d34932303090850163a34a04d849448433e1bf592b2dccdc2bfd651c386`  
		Last Modified: Wed, 02 Dec 2026 10:56:24 GMT  
		Size: 25.6 KB (25604 bytes)  
		MIME: application/vnd.in-toto+json

### `geonetwork:latest` - linux; s390x

```console
$ docker pull geonetwork@sha256:8c9596c37986df561c5ead122bca98373256d518d2e9739b4e7c6ea51db905f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **392.5 MB (392509916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef88a9d455ca6b380fdb12a5b31860839d78c95ce632114a88bfe48b8b8166c1`
-	Entrypoint: `["\/geonetwork-entrypoint.sh"]`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:25 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:25 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:25 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:26 GMT
ADD file:7f7afeaf9dcc91eb4ea279e527398d51b4ca403be49ee34714e4d5b3a2501b8e in / 
# Mon, 23 Nov 2026 10:51:26 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:04:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:04:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:04:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:04:13 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:13 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:04:15 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='858ea95a7f8090516365710e634823f72c99f41def60efc02d698a59b9c24005';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:04:16 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:04:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:04:16 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 06:28:20 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 06:28:20 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:28:20 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 06:28:20 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 06:28:20 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:28:20 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:28:20 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 06:28:20 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 02 Dec 2026 06:28:20 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:06:36 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:06:48 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:06:50 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:06:50 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:06:50 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:06:50 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:36:44 GMT
ENV DATA_DIR=/catalogue-data
# Tue, 08 Dec 2026 22:36:44 GMT
ENV WEBAPP_CONTEXT_PATH=/geonetwork
# Tue, 08 Dec 2026 22:36:44 GMT
ENV GN_CONFIG_PROPERTIES=-Dgeonetwork.dir=/catalogue-data         -Dgeonetwork.formatter.dir=/catalogue-data/data/formatter         -Dgeonetwork.schema.dir=/opt/geonetwork/WEB-INF/data/config/schema_plugins         -Dgeonetwork.indexConfig.dir=/opt/geonetwork/WEB-INF/data/config/index
# Tue, 08 Dec 2026 22:36:44 GMT
ENV JAVA_OPTS=-Djava.security.egd=file:/dev/./urandom -Djava.awt.headless=true         -Xms512M -Xss512M -Xmx2G -XX:+UseConcMarkSweepGC
# Tue, 08 Dec 2026 22:36:44 GMT
RUN set -eux;     apt-get update;     apt-get install -y --no-install-recommends         curl         unzip     ;     rm -rf /var/lib/apt/lists/*;     mkdir -p "${DATA_DIR}";     mkdir -p /opt/geonetwork;     mkdir -p /usr/local/tomcat/conf/Catalina/localhost # buildkit
# Tue, 08 Dec 2026 22:36:44 GMT
ENV GN_FILE=geonetwork.war
# Tue, 08 Dec 2026 22:36:44 GMT
ENV GN_VERSION=4.4.13
# Tue, 08 Dec 2026 22:36:44 GMT
ENV GN_DOWNLOAD_SHA256=2320f21e936dbe57b8160a554e8196734c1eaba787ed51eb421c47dc60c261ba
# Tue, 08 Dec 2026 22:36:59 GMT
RUN set -eux;     cd /opt/geonetwork/;     curl -fSL -o geonetwork.war         "https://sourceforge.net/projects/geonetwork/files/GeoNetwork_opensource/v${GN_VERSION}/${GN_FILE}/download";    echo "${GN_DOWNLOAD_SHA256} *geonetwork.war" | sha256sum -c;     unzip -q geonetwork.war;     rm geonetwork.war # buildkit
# Tue, 08 Dec 2026 22:37:00 GMT
COPY tomcat/geonetwork_context_template.xml /usr/local/share/geonetwork/geonetwork_context_template.xml # buildkit
# Tue, 08 Dec 2026 22:37:00 GMT
COPY tomcat/server.xml /usr/local/tomcat/conf/server.xml # buildkit
# Tue, 08 Dec 2026 22:37:00 GMT
COPY ./docker-entrypoint.sh /geonetwork-entrypoint.sh # buildkit
# Tue, 08 Dec 2026 22:37:00 GMT
ENTRYPOINT ["/geonetwork-entrypoint.sh"]
# Tue, 08 Dec 2026 22:37:00 GMT
CMD ["catalina.sh" "run"]
# Tue, 08 Dec 2026 22:37:00 GMT
VOLUME [/catalogue-data]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:414e2692417879d017ff11a8f5d0d61e35810cc75fc6bd0e086b4f6da669f493`  
		Last Modified: Wed, 02 Dec 2026 05:04:33 GMT  
		Size: 19.7 MB (19656332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7b0f944a371cf85670f4be01f3b0bc844b623290d455ba370e177b376ecb57a`  
		Last Modified: Wed, 02 Dec 2026 05:04:33 GMT  
		Size: 41.0 MB (41041064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffe523f89aa166b93a735f3044b935263ea9e5e593009555d995fd552dc6ec94`  
		Last Modified: Wed, 02 Dec 2026 05:04:32 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:365fa446bf8a71c068facc95c09b7e6a84976a5226ec32e6d1ec9a2555d39d04`  
		Last Modified: Wed, 02 Dec 2026 05:04:32 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25b14e4695fd01d4f8256fcd37b8ff15907f77ec03008d1c1a8d1f9f04405163`  
		Last Modified: Wed, 02 Dec 2026 06:28:36 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2ca5957d4280715d3aa112085ccdaa57757afa9d51377a1f365d3f7a1c474f4`  
		Last Modified: Tue, 08 Dec 2026 22:07:07 GMT  
		Size: 14.2 MB (14246795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2875ec965be2f4a190cf104c111cd44641414154c807bbe10324cc8b320b2729`  
		Last Modified: Tue, 08 Dec 2026 22:07:07 GMT  
		Size: 16.1 MB (16087202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c90b6d7d05c1f086443ecf6ec0c466e57ccbd459f9d323fdf0829710601b6e`  
		Last Modified: Tue, 08 Dec 2026 22:37:51 GMT  
		Size: 252.2 KB (252163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e7ff004c8b9b819c1196f49958fc917435b342fd209240ffa7bc754e1081ab8`  
		Last Modified: Tue, 08 Dec 2026 22:37:54 GMT  
		Size: 271.3 MB (271250134 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9faba2a78cba720278516de8b27a3e304aaea6db22cf8e0f74f3aeee795bcec`  
		Last Modified: Tue, 08 Dec 2026 22:37:50 GMT  
		Size: 321.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7beca5eaf4ff89905f3f1ac725e698a05047a854a1c57f4919d9be0b938fbbc`  
		Last Modified: Tue, 08 Dec 2026 22:37:50 GMT  
		Size: 3.0 KB (3014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a84cefd024b4d60ad67e7355067d06916636f2a21286a73810652a29dcee1527`  
		Last Modified: Tue, 08 Dec 2026 22:37:51 GMT  
		Size: 699.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `geonetwork:latest` - unknown; unknown

```console
$ docker pull geonetwork@sha256:365d86c4dc05f28f46d84f90fb4340a48f3a794d1c22b9b092f622bea0d6bf0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4107005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:271ec2ddab8bcd5e2071b57ec3dd516a2d77b2d950752a0a767498a11f6fb3c2`

```dockerfile
```

-	Layers:
	-	`sha256:2458f59d589c7cdcb7395acb434d6267ce5a8b42536f127345dcfcf820cc9e24`  
		Last Modified: Tue, 08 Dec 2026 22:37:50 GMT  
		Size: 4.1 MB (4081435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37e9c96d2a3e71fe50c819b59eece3b4ad1669ce6a1ef335b647d22882bf5e8d`  
		Last Modified: Tue, 08 Dec 2026 22:37:50 GMT  
		Size: 25.6 KB (25570 bytes)  
		MIME: application/vnd.in-toto+json
