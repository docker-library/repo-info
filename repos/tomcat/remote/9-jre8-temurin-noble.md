## `tomcat:9-jre8-temurin-noble`

```console
$ docker pull tomcat@sha256:186d4231cabe979feb411b70b5397a04636361ab0b262e111cadd3e818613695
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

### `tomcat:9-jre8-temurin-noble` - linux; amd64

```console
$ docker pull tomcat@sha256:1193df62aa2c6c96ce742b4407a1c65aab82df3214589502cbf7d2b35c0ee2b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.6 MB (103586279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3de211f6b91d68379f228c52e84c5cda6a0cdad9562eafcc7637229ea75bc31f`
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
# Wed, 16 Dec 2026 02:32:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:12 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:12 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:12 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:15 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:15 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:55:43 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:55:43 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:43 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:55:43 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:55:43 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:43 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:43 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 04:55:43 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 04:55:43 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 04:55:43 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:55:47 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:55:48 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:55:48 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:55:48 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:55:48 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccc18af959a5be51f56ab734b9f7a49b63ac1836f0d4add9e990a2e0db585d77`  
		Last Modified: Wed, 16 Dec 2026 02:33:02 GMT  
		Size: 17.0 MB (16963455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40d6b25cd7ba169521268d16d643df99a1e9e84ba5e4165a299e25ff926345e8`  
		Last Modified: Wed, 16 Dec 2026 02:33:03 GMT  
		Size: 42.4 MB (42357329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe7b9963d474aa17b52cbe609eea337520462171617c16d2a768abd005ed383d`  
		Last Modified: Wed, 16 Dec 2026 02:33:01 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71344abc3a3f68cb8f37d16c73087d4bbe882c7cd15473f480e2061ec9f755a9`  
		Last Modified: Wed, 16 Dec 2026 02:33:02 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b491d1ea2931098160de7cf242a922e311bfdcfa5e4191bc1b9eccca47dd30fa`  
		Last Modified: Wed, 16 Dec 2026 04:56:26 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cfd99006a9fedac0a612e788782c76de7dfddad02b3e2afcec07de66bb5821d`  
		Last Modified: Wed, 16 Dec 2026 04:56:27 GMT  
		Size: 14.2 MB (14241420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a87123dcdf977ff3599a3b3ec09ff9d9ec33fcb4bbbf940394a3ab98f8cf421`  
		Last Modified: Wed, 16 Dec 2026 04:56:26 GMT  
		Size: 225.5 KB (225457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:43e7bd51f4d5687381b318a17af06bce844cd6a50400baf9b719b48edd876cc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3446612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dd07f0f141cb515ce726d07eb2ec0727d72723fe377ebb1af8fce07e7249225`

```dockerfile
```

-	Layers:
	-	`sha256:a0cd62b81e6beeae39d347ae016f4ce33604a0ac5c48e69be55335200428eab2`  
		Last Modified: Wed, 16 Dec 2026 04:56:26 GMT  
		Size: 3.4 MB (3425418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e0642658c9b71b8edbbe6b14d1ad89dff639cb3375ef26cf30b6478657f670b`  
		Last Modified: Wed, 16 Dec 2026 04:56:26 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-noble` - linux; arm variant v7

```console
$ docker pull tomcat@sha256:f7cdf0d5dc917718caa8bfded0d6d0d0b1d9fb030ba6b2af0dac20bffbec34f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114929196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba1eae91ba37426089723fe99b9e3b5ca9ec113b0f91fdd6de44276b2029d710`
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
# Tue, 08 Dec 2026 22:09:35 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 08 Dec 2026 22:09:35 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:09:35 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 08 Dec 2026 22:09:35 GMT
WORKDIR /usr/local/tomcat
# Tue, 08 Dec 2026 22:09:35 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:09:35 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:09:35 GMT
ENV TOMCAT_MAJOR=9
# Tue, 08 Dec 2026 22:09:35 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 08 Dec 2026 22:09:35 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:09:35 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:09:47 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:09:49 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:09:49 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:09:49 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:09:49 GMT
CMD ["catalina.sh" "run"]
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
	-	`sha256:1c56c58081c9348eef20d5c567690bdf1e1faf18bad7b84c957f34179f89b10a`  
		Last Modified: Tue, 08 Dec 2026 22:09:58 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73368d69737ccd0f46064905f30fc4003f7dfcb0f8c51d723371b92d58558ab0`  
		Last Modified: Tue, 08 Dec 2026 22:09:59 GMT  
		Size: 14.2 MB (14172749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccacbe0cd2e1d577a2e9056710435444fb84864b68e5794eb909232820b34fac`  
		Last Modified: Tue, 08 Dec 2026 22:09:59 GMT  
		Size: 16.1 MB (16052379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:e73db0b8cf04d1fa64b7ed4aea11f2269ca9dfa89ac6330c42d99338d3c83b15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3379359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e5ec7ebb463e737874c09b31cd26f827b8daceb29c1c433433e0bb12a4d1896`

```dockerfile
```

-	Layers:
	-	`sha256:b33b5bc48785155c88011fbe2b8786eee9937374c23e7bb00481d25ece234b90`  
		Last Modified: Tue, 08 Dec 2026 22:09:58 GMT  
		Size: 3.4 MB (3358040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d15c4d2928d2f565183afe299a9c1e2211b046e562cb56b7846e6e559df9c229`  
		Last Modified: Tue, 08 Dec 2026 22:09:58 GMT  
		Size: 21.3 KB (21319 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-noble` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:22474b5e92fcda26cdb3aaa2769c0f45c04519d1ce5f2c1ca81d1e4f4b0a6be6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.8 MB (101768208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13ccb847b34e45dca7604b7d34ffa94d3843f759b5e8290e1043c582e7c3dd9f`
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
# Wed, 16 Dec 2026 02:32:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:57 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:57 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:33:00 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:33:00 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:00 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:00 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 05:32:52 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 05:32:52 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:32:52 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 05:32:52 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 05:32:52 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:52 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:52 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 05:32:52 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 05:32:52 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 05:32:53 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 05:32:57 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:32:58 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 05:32:58 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 05:32:58 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 05:32:58 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0beefcb30cabaddc98c3249280a97ac62ec9ea700af60e6a53f4a9e2fd04d484`  
		Last Modified: Wed, 16 Dec 2026 02:33:44 GMT  
		Size: 17.0 MB (16978371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75b1599456e7b7619ec60e43389962fdd2f9e664deac1ec7c7e9743af8c43bae`  
		Last Modified: Wed, 16 Dec 2026 02:33:45 GMT  
		Size: 41.3 MB (41345770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cfa7db6ad986c70743ebedf56c71776b6aed532faa4f5608f9bb055d3117a65`  
		Last Modified: Wed, 16 Dec 2026 02:33:44 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d62c65996cce069116fc9ea623923ce9cd2fd1f63142a32ceecf849c56e77b9`  
		Last Modified: Wed, 16 Dec 2026 02:33:44 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eabe1f80743a9810b82d8a7a75354a4a38012af5756f1125e5e394722e0bff97`  
		Last Modified: Wed, 16 Dec 2026 05:33:35 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be20c28f6a8a62bcaeee10c93241e2679a0036a3cbb46551c9cde7868be6b771`  
		Last Modified: Wed, 16 Dec 2026 05:33:36 GMT  
		Size: 14.2 MB (14247720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa04fa515153a31259dd7dd15a8fad39ebb69a391a9ed5ffd53f104bfb73edf5`  
		Last Modified: Wed, 16 Dec 2026 05:33:35 GMT  
		Size: 225.8 KB (225837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:0a26bca4e160dbc37ea890299487fec793e351cacf5967e20241d709d4dc7c79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3447913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91351f27604aba0a1f58a1894dc4030882a486377cdab1fd5f332ade7e200e6b`

```dockerfile
```

-	Layers:
	-	`sha256:27cf9547de6d227f9b2493faa1a33e916198afc837885a640dbbb9a0d46d5a82`  
		Last Modified: Wed, 16 Dec 2026 05:33:35 GMT  
		Size: 3.4 MB (3426570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ef824508e3135758d07e6afdc05e6407bbcf40a0ae14450a6ef5fac54994b34`  
		Last Modified: Wed, 16 Dec 2026 05:33:35 GMT  
		Size: 21.3 KB (21343 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-noble` - linux; ppc64le

```console
$ docker pull tomcat@sha256:c3abded005d6332795582a3394d3173c7070c4ab78dc6518943230439d246f8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.5 MB (130522202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bb784fceaf8af841f6d3389f214a54add03569d41c348155f83f1c37e69b690`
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
# Wed, 02 Dec 2026 05:06:01 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:06:02 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:06:02 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:06:02 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 09:02:13 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 09:02:13 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 09:02:13 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 09:02:14 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 09:02:14 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 09:02:14 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 09:02:14 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 09:02:14 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 02 Dec 2026 09:02:14 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 09 Dec 2026 02:26:35 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 09 Dec 2026 02:27:08 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 02:27:12 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 09 Dec 2026 02:27:12 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 02:27:12 GMT
ENTRYPOINT []
# Wed, 09 Dec 2026 02:27:12 GMT
CMD ["catalina.sh" "run"]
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
	-	`sha256:6972fa48346609516ea5efefec5a59673ecd60f99b62f93a036dab77997c77da`  
		Last Modified: Wed, 02 Dec 2026 05:06:28 GMT  
		Size: 41.8 MB (41782140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11a5db580450e1e3408e712c18d654265cee61a36bbd16f25cf2f78c31928570`  
		Last Modified: Wed, 02 Dec 2026 05:06:26 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e619ad1c63f328b53b7b4a6cc30e8a92c9f6358664005066753a06242eff0e5b`  
		Last Modified: Wed, 02 Dec 2026 05:06:27 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5926d4b1a6374dd83c5f6ef943ff47599e753049d68e81b8fd5ce9575281b330`  
		Last Modified: Wed, 02 Dec 2026 09:02:52 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:037cf9ee44c1feddda42e07b7d65f9a745c390e23f335693e34fb56da111cbc9`  
		Last Modified: Wed, 09 Dec 2026 02:27:37 GMT  
		Size: 14.3 MB (14273615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd511594977a94ebf0a944d1d93335b88bbaef9d677dbd285c3f7aed84195c0`  
		Last Modified: Wed, 09 Dec 2026 02:27:37 GMT  
		Size: 18.6 MB (18587106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:7691951634e1b4a8bd540fc772d8277c92e1c28a943927d4a4afb71ce3fb78ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3378055 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0635f85ce282a9570a672c329c49c0639f22c34823ba1b25a118879d09f46f3d`

```dockerfile
```

-	Layers:
	-	`sha256:2cbb4e39daf1df33ff435bd393ccad745cae72d79e1bad64ecb8371106d11e13`  
		Last Modified: Wed, 09 Dec 2026 02:27:37 GMT  
		Size: 3.4 MB (3356804 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab1ca91fadac8c7d6c0b0b376654c50d8b1c35fb1d3543a3eb934e5b36705af3`  
		Last Modified: Wed, 09 Dec 2026 02:27:36 GMT  
		Size: 21.3 KB (21251 bytes)  
		MIME: application/vnd.in-toto+json
