## `tomcat:9-jre17-temurin-noble`

```console
$ docker pull tomcat@sha256:36f9f05a218d2bf6a77bad44131b57de946526c109b786b98d42e625adbfe51b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `tomcat:9-jre17-temurin-noble` - linux; amd64

```console
$ docker pull tomcat@sha256:80308f76d1b181fe08ecef862fd3e24be9f3981538ff8d028f3be1d21487e981
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.9 MB (108856817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f02fe9c3a8a81204b440a54d199d7c2de28a43e4b8389a75e04852a0be1a8aaa`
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
# Wed, 16 Dec 2026 02:32:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:21 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:21 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:21 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:33:24 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:33:24 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:24 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:55:17 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:55:17 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:17 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:55:17 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:55:17 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:17 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:17 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 04:55:17 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 04:55:17 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 04:55:18 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:55:21 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:55:21 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:55:21 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:55:21 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:55:21 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb8f51e5e395d28fa2c251952a3afb33a138ce7245fc40485f6870ed7bb705d0`  
		Last Modified: Wed, 16 Dec 2026 02:33:13 GMT  
		Size: 17.0 MB (16963240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc50738230aeabbd0ff9cde8a3ff653030758055c7c5550bb075bd2445b876b`  
		Last Modified: Wed, 16 Dec 2026 02:34:04 GMT  
		Size: 47.6 MB (47628398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:478c6ddb9f363ce4fbc14756bb6961247af53dc62216530f88090e280a81c4d3`  
		Last Modified: Wed, 16 Dec 2026 02:34:03 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d39d4a42127cfa876dd686e0514688b3c40dda05ea976f262fb9207d5ce6f25`  
		Last Modified: Wed, 16 Dec 2026 02:34:03 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b320191f0bafe436401c74d561679045b4976a9288399926c3baca734f836d0`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05bad0a10a1c7810b7211627e19271c66fa769ff60e654c366467afad822d330`  
		Last Modified: Wed, 16 Dec 2026 04:56:00 GMT  
		Size: 14.2 MB (14241198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5914e3f911f947ea6eeddc0eb62b7f04bb09fbb9944efd63d452c6033032cb89`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 225.3 KB (225331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:5225c8edb8d1a68a178e5ae778d0d444cb73694b37f154de8734cf6eb2de709d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3408812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49e917ea85ba512867fd4a5f2e7fbe088cefe1178f84e26d083c3616858f6f28`

```dockerfile
```

-	Layers:
	-	`sha256:358b4a55c0a6691fca0c20a3cb6a1c4e0851a1362864e27a2ad01491926e7042`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 3.4 MB (3387593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc86e0f869a09e7cc4f58c31491aa4e497a38dea4af17b5dad1af72fe28e8d7a`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 21.2 KB (21219 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre17-temurin-noble` - linux; arm variant v7

```console
$ docker pull tomcat@sha256:7df7c7a69a70aeaf7982564433c26dd56f63d401316542ab814e3d164cd7cbf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.4 MB (120425446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d44a61948fd78772c23ab37abd0fb9691605276f8218e2667ff1a3d444181746`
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
# Wed, 02 Dec 2026 05:07:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:07:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:07:23 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:07:23 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:07:23 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 05:07:29 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:07:29 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:07:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:07:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 08 Dec 2026 22:08:43 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 08 Dec 2026 22:08:43 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:08:43 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 08 Dec 2026 22:08:44 GMT
WORKDIR /usr/local/tomcat
# Tue, 08 Dec 2026 22:08:44 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:08:44 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 08 Dec 2026 22:08:44 GMT
ENV TOMCAT_MAJOR=9
# Tue, 08 Dec 2026 22:08:44 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 08 Dec 2026 22:08:44 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:08:44 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:09:15 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:09:16 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:09:16 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:09:16 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:09:16 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b853a82ec791963a88e6d1779254494154ac53164fdeb491cb1f7d2ba00e03`  
		Last Modified: Wed, 02 Dec 2026 05:07:41 GMT  
		Size: 18.1 MB (18071048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9112b6b4d6848dba3a9ab22531142a1def236843d8adfa4dd266d2dcba9ead14`  
		Last Modified: Wed, 02 Dec 2026 05:07:41 GMT  
		Size: 45.2 MB (45200483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:844f65e45280c3dd6df38f6ece83d42495a04a8a99ce352529753c64d8797423`  
		Last Modified: Wed, 02 Dec 2026 05:07:40 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e84ed2f33e88adb8c18914b95320e07d902dc7f262f2e855c2fa71062fd7a89`  
		Last Modified: Wed, 02 Dec 2026 05:07:40 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fec004b2f319170ba13e4703044a788216061095899ff645ffc086305137a2d8`  
		Last Modified: Tue, 08 Dec 2026 22:09:25 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64bb94352eb97b31508ae5608f517650467725b681bb694704e9473c2a72209`  
		Last Modified: Tue, 08 Dec 2026 22:09:26 GMT  
		Size: 14.2 MB (14172918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:852db374cb996b1fff60d5bbde5d67b538e123d625e68caab0cffd3b146918f7`  
		Last Modified: Tue, 08 Dec 2026 22:09:26 GMT  
		Size: 16.1 MB (16052087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:5d5e9edb524e1d575eb9bae149e973ac7ae40a3ebe78c217a51c9992149b13fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3346869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:124ec8f4969705d810e765301ded0d6115cf6a575c7a896f8d7031173b9b6c09`

```dockerfile
```

-	Layers:
	-	`sha256:0c5b2e9f013fed8ba4791819d619e5a18dbe6b043fa949510213257a0a1e1578`  
		Last Modified: Tue, 08 Dec 2026 22:09:25 GMT  
		Size: 3.3 MB (3325526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91dd416b54e818be47ac25821c124978e1e886b235e06056fa660113efb4d24d`  
		Last Modified: Tue, 08 Dec 2026 22:09:25 GMT  
		Size: 21.3 KB (21343 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre17-temurin-noble` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:6bd6266a429c34c5fc5efa41c0ff4e05876fd9c9b58b48ff3eb5cd75e31051c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.6 MB (107565158 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04d5c361a50696ef71dcb5016d4b8d3bad47c5d4bfbc45770bc67c9cba44ef8d`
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
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:34:54 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:54 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:55 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:55 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 05:32:30 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 05:32:30 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:32:30 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 05:32:30 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 05:32:30 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:30 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:30 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 05:32:30 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 05:32:30 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 05:32:31 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 05:32:35 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:32:35 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 05:32:35 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 05:32:35 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 05:32:35 GMT
CMD ["catalina.sh" "run"]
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
	-	`sha256:eca758fd928d27e2d24abf39685b542abeac81fa9229c8f29981ac58ca0e96f8`  
		Last Modified: Wed, 16 Dec 2026 02:35:40 GMT  
		Size: 47.1 MB (47142471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2e739fa6f46e4945357ac846ca10d632d072190c5d784a1a8b94c123692c149`  
		Last Modified: Wed, 16 Dec 2026 02:35:38 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d49b742eab56b568d014ed050a9994b2ecf6ddcd1447ecf1e6fc6cdedff6a88`  
		Last Modified: Wed, 16 Dec 2026 02:35:38 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:651e04260bb5bc237b36bec4857dfe716ac78877d844a45c7195c5af3246a2ac`  
		Last Modified: Wed, 16 Dec 2026 05:33:32 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9b9255070f3da2ee8b380b817d24d3e43c3c5ef2556e80946e367b97830f608`  
		Last Modified: Wed, 16 Dec 2026 05:33:33 GMT  
		Size: 14.2 MB (14248139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff6e8f7aba6337dcc8d520dada1ecc508e8676966e880d4bd10ad858cdff3892`  
		Last Modified: Wed, 16 Dec 2026 05:33:32 GMT  
		Size: 225.7 KB (225717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:7f228427b29f621df17efc2f7c54da4592f775735ad868824d15118866454d3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3409420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7967d3df9f694998848d650528e415a1561f7cae445cfb8dd6c68f2cfc563c50`

```dockerfile
```

-	Layers:
	-	`sha256:b6034b76edff18224f66dca399122b2873bfc4a6a7ac0924234b45f417bc800f`  
		Last Modified: Wed, 16 Dec 2026 05:33:32 GMT  
		Size: 3.4 MB (3388053 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:744beed736037145a7e38ec57a6936c896bf9ec5095d4ba3e5b8be226e88d3d8`  
		Last Modified: Wed, 16 Dec 2026 05:33:32 GMT  
		Size: 21.4 KB (21367 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre17-temurin-noble` - linux; ppc64le

```console
$ docker pull tomcat@sha256:9054a9250d608db5c74c08dbdd5a7936f0950d4b41d8266d6bc731c34cb54020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.7 MB (135732248 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09997e0771baafc1326777824c8beaa7e8e35a14f61500c76ea11bcccd980262`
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
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 05:11:48 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:11:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:11:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:11:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 08:54:19 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 08:54:19 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 08:54:19 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 08:54:20 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 08:54:20 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 08:54:20 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 08:54:20 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 08:54:20 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 02 Dec 2026 08:54:20 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 09 Dec 2026 02:18:51 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 09 Dec 2026 02:19:23 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 02:19:25 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 09 Dec 2026 02:19:25 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 02:19:25 GMT
ENTRYPOINT []
# Wed, 09 Dec 2026 02:19:25 GMT
CMD ["catalina.sh" "run"]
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
	-	`sha256:2a7f202455a1f82542707e9e76ece43398172e826a53ab78b4f595958541c190`  
		Last Modified: Wed, 02 Dec 2026 05:12:19 GMT  
		Size: 47.0 MB (46991117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252dd253f9cc5acaa0ecf5840c3d8dc42b9e75bd05909d5544d3d5f48acf8f2f`  
		Last Modified: Wed, 02 Dec 2026 05:12:18 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac371258c39d35a7f0655684aa155e5fd39dd9cfcd59eb75175fcd70bb1ed2d`  
		Last Modified: Wed, 02 Dec 2026 05:12:18 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a1dc13f4854660df79d4b4200051d049b8ac8412e7018b4df04f9bcf64fa6be`  
		Last Modified: Wed, 02 Dec 2026 08:54:50 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b990a0d3b987b585f3e3b6a494f5970f5a9a4a3a87769f2c05fc6f270591bab1`  
		Last Modified: Wed, 09 Dec 2026 02:19:51 GMT  
		Size: 14.3 MB (14274682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f28683239174aaceb12153b9d6a86aeccc03caef61d48e19b3a951c828451945`  
		Last Modified: Wed, 09 Dec 2026 02:19:52 GMT  
		Size: 18.6 MB (18587073 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:72f49e6c4de97eeec7b97df75a7f913e5dd3d6624472ffc25ba76c4253d1a69a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3347294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:120565d96cfb62c910052c5bba2b9cffdd3d3c26da99934b286907ddb4df5c4e`

```dockerfile
```

-	Layers:
	-	`sha256:72555abd27a3ad713212397e9ab4298634ce84a1c6b09d10c43f65614cbb6429`  
		Last Modified: Wed, 09 Dec 2026 02:19:51 GMT  
		Size: 3.3 MB (3326019 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61b76c46bd36d9435668fdad905fff1fd855641315af4e8f2823e8cacddb20ec`  
		Last Modified: Wed, 09 Dec 2026 02:19:50 GMT  
		Size: 21.3 KB (21275 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre17-temurin-noble` - linux; riscv64

```console
$ docker pull tomcat@sha256:50b7122fed001788e1ea84ca9f6f5b469f1b9f46a523f20a3955837eae502be8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.9 MB (126887419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2416ba96d782980ee7dd482c04249f338cfa7439191d052ded3ed60ac41d904e`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 23 Nov 2026 11:30:50 GMT
ARG RELEASE
# Mon, 23 Nov 2026 11:30:51 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 11:30:52 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 11:32:07 GMT
ADD file:11a713a9a797cb86ad3a489100570c594d5ae65bd079a39c4262452c2738d5ad in / 
# Mon, 23 Nov 2026 11:32:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:37:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 04 Dec 2026 03:37:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 03:37:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 04 Dec 2026 03:37:44 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 03:37:44 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 04 Dec 2026 03:38:08 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Fri, 04 Dec 2026 03:38:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 04 Dec 2026 03:38:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:38:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 01:18:49 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 14 Dec 2026 01:18:49 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 01:18:49 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 14 Dec 2026 01:18:49 GMT
WORKDIR /usr/local/tomcat
# Mon, 14 Dec 2026 01:18:49 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 14 Dec 2026 01:18:49 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 14 Dec 2026 01:18:49 GMT
ENV TOMCAT_MAJOR=9
# Mon, 14 Dec 2026 01:18:49 GMT
ENV TOMCAT_VERSION=9.0.125
# Mon, 14 Dec 2026 01:18:49 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Mon, 14 Dec 2026 01:43:14 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 14 Dec 2026 01:44:35 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 01:44:44 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 14 Dec 2026 01:44:44 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 14 Dec 2026 01:44:44 GMT
ENTRYPOINT []
# Mon, 14 Dec 2026 01:44:44 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:450670351b749817ae0d0fc4a71f3efa133c8758ea1c400977f650e624e03b81`  
		Last Modified: Mon, 23 Nov 2026 11:43:57 GMT  
		Size: 31.1 MB (31076243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae9e1880578bf9d8a3c9dfc84da152889e091cd4686a15f5a685325e89940359`  
		Last Modified: Fri, 04 Dec 2026 03:40:46 GMT  
		Size: 20.0 MB (20011120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e97c366dbb39821e7c3679273b0540bd3b50dbda01bc49159cf4b1d496aba280`  
		Last Modified: Fri, 04 Dec 2026 03:40:50 GMT  
		Size: 46.2 MB (46155648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:245074a778f978b0852d3972f56eddadd29cd728595b2785aca19aaeae73b588`  
		Last Modified: Fri, 04 Dec 2026 03:40:40 GMT  
		Size: 161.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f7d43fb7078f0caea08869642c07baef1b29adc7b4ef98709372aeae6e4682`  
		Last Modified: Fri, 04 Dec 2026 03:40:40 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8cbe0f4b97b22338e0ef7ff0aaccd78c91d3154934b83beb524307bc414015`  
		Last Modified: Mon, 14 Dec 2026 01:22:14 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e09a819f4be0572db897ee3387f9e2a279e2bd7cbea5708adac13b360d706fba`  
		Last Modified: Mon, 14 Dec 2026 01:46:40 GMT  
		Size: 14.7 MB (14745511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c79cb2206f053fe9fe725a48169467a451fab329d2997608c17ffb7eb8b90de3`  
		Last Modified: Mon, 14 Dec 2026 01:46:40 GMT  
		Size: 14.9 MB (14896070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:ac15baad78924d8801a148fd78e18f9745f1278194da5f30ae41d62a6b3c4f96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3336542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2baddbd6b6a9769dd9b925164c94e187148326c60647730184de5a974c6a8b8b`

```dockerfile
```

-	Layers:
	-	`sha256:e26b04d9b2be993a5e51fd041e11ebc15774920851d897b58d14c89ac676558d`  
		Last Modified: Mon, 14 Dec 2026 01:46:37 GMT  
		Size: 3.3 MB (3315267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:287ef21fb9fbda01b83fa868aa78f91263e48e24b681cb21c4e471faa080694b`  
		Last Modified: Mon, 14 Dec 2026 01:46:35 GMT  
		Size: 21.3 KB (21275 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre17-temurin-noble` - linux; s390x

```console
$ docker pull tomcat@sha256:066524a8aa6522d220f43cf929945e90a839840db6d3b64ccee1a6176fe256d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.2 MB (124208899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7020547e7bb77499000f3f83d204fb3b2d93f7069b2f4f30fc5efbd5d334fdd0`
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
# Wed, 02 Dec 2026 05:04:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:04:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:04:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:04:58 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:58 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 05:05:03 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='60be47f13856b513ae19e546225ef6a5d869dc1e0efc67b60e7eb929033a418e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:05:03 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:03 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:03 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 06:26:04 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 06:26:04 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:26:04 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 06:26:04 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 06:26:04 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:26:04 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:26:04 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 06:26:04 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 02 Dec 2026 06:26:04 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:06:17 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:06:27 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:06:28 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:06:28 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:06:28 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:06:28 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62997a085ce1e320156e1e81a22e14af9b95457c0bef92c858a5ff5304868614`  
		Last Modified: Wed, 02 Dec 2026 05:05:19 GMT  
		Size: 19.7 MB (19656309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a230a7759ea3ff7d58186e1e3713ed71c45c5ed37e199ddcc17821ee7871073`  
		Last Modified: Wed, 02 Dec 2026 05:05:20 GMT  
		Size: 44.2 MB (44246389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b317b1520e2bcf413b73df2afe79b55b741a5febce41b3222c1a164eb5a84071`  
		Last Modified: Wed, 02 Dec 2026 05:05:18 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65b8c0b8ffd458a574c22e413489065cdfa8eb9a39b56f869c29612dd529355`  
		Last Modified: Wed, 02 Dec 2026 05:05:19 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3e9c27e7167141854fc6245947a51a702b40fe5cf466c7bdb5058391a620e2a`  
		Last Modified: Wed, 02 Dec 2026 06:26:19 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09f0af8e360e4332b802827d513d09eae429417ddf9d8a9bce2fa7b25d2a00d5`  
		Last Modified: Tue, 08 Dec 2026 22:06:44 GMT  
		Size: 14.2 MB (14246981 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81fab6d9ed8167f10c59429be8e41c0a4b3bca186a3de8514f5e0a31517fabb8`  
		Last Modified: Tue, 08 Dec 2026 22:06:44 GMT  
		Size: 16.1 MB (16087027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre17-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:b2cdd29a5e2b61b9f08c38f29560c66dfc3dfd6e3aeec45d66a793e7d985d07f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3345370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b37fd2659690d6ecedafbdfaa59af34629e295a2dcb6c9f449514d7ebf17b1c`

```dockerfile
```

-	Layers:
	-	`sha256:76d8d2a704e20c253ba7bcdf6a34d75620adadd38351dc486011bc286612a7c0`  
		Last Modified: Tue, 08 Dec 2026 22:06:44 GMT  
		Size: 3.3 MB (3324147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e835c36a841fe63227877d09f6c58fe18e0caa5ffe3169fff0564a8d05c6534c`  
		Last Modified: Tue, 08 Dec 2026 22:06:44 GMT  
		Size: 21.2 KB (21223 bytes)  
		MIME: application/vnd.in-toto+json
