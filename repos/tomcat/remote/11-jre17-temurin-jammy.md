## `tomcat:11-jre17-temurin-jammy`

```console
$ docker pull tomcat@sha256:77f0596e58b1fbf79cc90642793714fbf3e6cfdf0d2fd08708597229ada3e527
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

### `tomcat:11-jre17-temurin-jammy` - linux; amd64

```console
$ docker pull tomcat@sha256:31571b3de816ac5be06806d2490d8cdb4a42946b3213c1c02eb2f4a67911c6de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.7 MB (108691387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2fafe1c3097874f046b235b2c28091fa0eca76c66924ab243fe803931b1098ef`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 16 Dec 2026 02:32:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:46 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:46 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:46 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:33:45 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:33:45 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:45 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:45 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:53:50 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:53:50 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:53:50 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:53:50 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:53:50 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:53:50 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:53:50 GMT
ENV TOMCAT_MAJOR=11
# Wed, 16 Dec 2026 04:53:50 GMT
ENV TOMCAT_VERSION=11.0.30
# Wed, 16 Dec 2026 04:53:50 GMT
ENV TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
# Wed, 16 Dec 2026 04:53:50 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:53:55 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:53:55 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:53:55 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:53:55 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:53:55 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a119f84f61b81ba3ff47cb10dfdb2ab15b42d6f0c3c87b9bfa54dae2c5e7d8`  
		Last Modified: Wed, 16 Dec 2026 02:33:33 GMT  
		Size: 16.1 MB (16120574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f39191638c34597979ed01368419e157212e60b70ad4bafb1309c518fd0608a6`  
		Last Modified: Wed, 16 Dec 2026 02:34:24 GMT  
		Size: 47.6 MB (47628090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e673e7b84c1998ec049f6b60c5827a68f9c7a33da201c493c6a5bf1a9f78c9f8`  
		Last Modified: Wed, 16 Dec 2026 02:34:23 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f73c2e05602a072ee8d26aa9e10ae1b0ace8d39539c388eb0eec1f27d434872f`  
		Last Modified: Wed, 16 Dec 2026 02:34:23 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b91dac38b6eb0131a830b8e2e466ef21c06a58251c00fe70ac8ec2fd3d5c423`  
		Last Modified: Wed, 16 Dec 2026 04:54:31 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5454372c82d3ddf0aa615b519f266febbb9e6d4b551d7ecd43c519d2453e2fb5`  
		Last Modified: Wed, 16 Dec 2026 04:54:32 GMT  
		Size: 14.8 MB (14832266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ecc2c2a9eabde6453b6a398cd28150abe6e0df3e885268b0d2ad43b81d84722`  
		Last Modified: Wed, 16 Dec 2026 04:54:31 GMT  
		Size: 230.4 KB (230427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:11-jre17-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:0291c2856695e5a5f6c8b6ae866e3cd450bad5fca6eee95610c4eca4809e7db2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4010376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e961f94c15c6071d9b17c8651efbdc2c142817463cac3d70cb2c7ea7cc8c7fd`

```dockerfile
```

-	Layers:
	-	`sha256:ed49a5cb285535ebdf23bc9572aca78dd07eedc4489d0ac293d2fdcc294ef7c7`  
		Last Modified: Wed, 16 Dec 2026 04:54:32 GMT  
		Size: 4.0 MB (3988825 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ce7db8b1e4342d9f3cbf951ade7a4e44d31140bec88eb83923a839fb3ad155a`  
		Last Modified: Wed, 16 Dec 2026 04:54:31 GMT  
		Size: 21.6 KB (21551 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:11-jre17-temurin-jammy` - linux; arm variant v7

```console
$ docker pull tomcat@sha256:99ba1861ce042f5ecac1ecf6308b3a8aff4ad7e9fba03a52300554ec1568f5e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.0 MB (103047780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a355c4b8929a6c750b93e6ecaba64e3cc922c8c3723e9f03ef65aa231433c4e`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 16 Dec 2026 02:42:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:42:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:42:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:42:04 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:42:04 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:42:08 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:42:08 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:42:08 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:42:08 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:28:16 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:28:16 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:28:16 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:28:16 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:28:16 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:28:16 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:28:16 GMT
ENV TOMCAT_MAJOR=11
# Wed, 16 Dec 2026 04:28:16 GMT
ENV TOMCAT_VERSION=11.0.30
# Wed, 16 Dec 2026 04:28:16 GMT
ENV TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
# Wed, 16 Dec 2026 04:28:16 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:28:29 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:28:30 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:28:30 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:28:30 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:28:30 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:1c713bb9af5e0b2b43d4a5e7f3d1ce38fa8088b249dee3a52de9fb19818a61e4`  
		Last Modified: Mon, 14 Dec 2026 21:35:45 GMT  
		Size: 27.0 MB (26984503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63d5b22c0b4981d95fe63ad179fd1caa9c8e332776364096a97f3d7c2f8d4e8d`  
		Last Modified: Wed, 16 Dec 2026 02:42:49 GMT  
		Size: 15.9 MB (15851220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f9a705e6508cc9f30735ae588830457b00b2f0ca1b4ec70edaaea41f1c4d32f`  
		Last Modified: Wed, 16 Dec 2026 02:42:50 GMT  
		Size: 45.2 MB (45200305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa0fae8748fee23e68f8e12ab3c448594e61203e21921d75506c67ca83b94b18`  
		Last Modified: Wed, 16 Dec 2026 02:42:49 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41f0b2f24d4d8170bce17054c4e2cc42db22f3d583a08f5a94ab47550594c445`  
		Last Modified: Wed, 16 Dec 2026 02:42:49 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79cd25055885175265693d9230f2035ff447bc5248e436ff0e5f5b1521debb48`  
		Last Modified: Wed, 16 Dec 2026 04:29:11 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:900808bcfb8492a62600001ff779852bc7ad542a262c9b1c0d4aa6f195e00109`  
		Last Modified: Wed, 16 Dec 2026 04:29:12 GMT  
		Size: 14.8 MB (14805802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fdb397d435c52a79ec930636430e5b31430c04b3ef1b12efc23830c8b3e33b1`  
		Last Modified: Wed, 16 Dec 2026 04:29:12 GMT  
		Size: 203.1 KB (203127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:11-jre17-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:36e876970a1bd4931f55655edf6ab13d526ddd535d8077729934089aa8ebd7d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4012846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1696c980a60c1955ddd838bfb1c4829e1cd0552a130f67696d8f117bbaf4523`

```dockerfile
```

-	Layers:
	-	`sha256:c6b880476afacc35574bc7d39563f97e3a6fe7ddd73a401ac6145b24b1b0be79`  
		Last Modified: Wed, 16 Dec 2026 04:29:12 GMT  
		Size: 4.0 MB (3991168 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e2632af8f2887f56b670c51e718d77419c2018aa677555622c72997beddd812`  
		Last Modified: Wed, 16 Dec 2026 04:29:11 GMT  
		Size: 21.7 KB (21678 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:11-jre17-temurin-jammy` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:ab8e633de564286248b2f244d6cad31be4cf9b681b9e92324e57495b53fcd4a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.1 MB (106067749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd125b662269d12d46dc6fe1f42efab07d2aa0a0081e871d0ce17308370dde49`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 16 Dec 2026 02:34:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:34:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:34:04 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:34:04 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:34:59 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:35:00 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:35:00 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:35:00 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 05:31:06 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 05:31:06 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:31:06 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 05:31:06 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 05:31:06 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:31:06 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:31:06 GMT
ENV TOMCAT_MAJOR=11
# Wed, 16 Dec 2026 05:31:06 GMT
ENV TOMCAT_VERSION=11.0.30
# Wed, 16 Dec 2026 05:31:06 GMT
ENV TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
# Wed, 16 Dec 2026 05:31:06 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 05:31:11 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:31:12 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 05:31:12 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 05:31:12 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 05:31:12 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b4c6105b4f13d5d4a9b6808158c062d9ec31c5884b30cb2f5282eec4c3978a0`  
		Last Modified: Wed, 16 Dec 2026 02:34:49 GMT  
		Size: 16.1 MB (16051053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7be88134ab92c81574cfeae13c3b3bebacaacd965dde189feca7790eb7afdc6`  
		Last Modified: Wed, 16 Dec 2026 02:36:00 GMT  
		Size: 47.1 MB (47142176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7020c594ba846a084f3ff76d2cd1b4f80a4911e7d86c22ccc18bc8c060a964d9`  
		Last Modified: Wed, 16 Dec 2026 02:35:59 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77babd3b2f0f3a5c73ca8afe7517f0f4dc665bc54146cfc87b20ab6a85fd9cfa`  
		Last Modified: Wed, 16 Dec 2026 02:35:59 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ee8c0587ab4a0feb3c994c2da8ac76a5aed043faecaeb83b41fc4ee907d1436`  
		Last Modified: Wed, 16 Dec 2026 05:31:50 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a02e6e47b18161bf9a9bb8691afed4ce544ab47f90ba8be358d112da78cc120`  
		Last Modified: Wed, 16 Dec 2026 05:31:50 GMT  
		Size: 14.8 MB (14831938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce0ab40bd80123201fee37e7fcec63edd61b32dc9a547f1632928fbb2f1ab062`  
		Last Modified: Wed, 16 Dec 2026 05:31:50 GMT  
		Size: 229.4 KB (229393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:11-jre17-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:cba95212e789240bb4aa1d1ef57e4e569af24735e1ec4c542d43ab0a20263726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4010217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1cf6c8fcd6f4502c17328efa4ffefc34c76f9200def2eb8cb86774cd9a71e2f`

```dockerfile
```

-	Layers:
	-	`sha256:08a267c64a3a93d3fa279afc8664d41bba65bc08ffa042e7d3e1ff430fa0faea`  
		Last Modified: Wed, 16 Dec 2026 05:31:50 GMT  
		Size: 4.0 MB (3988506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:538962fe3826d519ba5ae9dfab4289b4e30f2a460e3a72f65c09322017f60fe3`  
		Last Modified: Wed, 16 Dec 2026 05:31:50 GMT  
		Size: 21.7 KB (21711 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:11-jre17-temurin-jammy` - linux; ppc64le

```console
$ docker pull tomcat@sha256:32940a777c4c62211250081929846ea2812693f5f56b4475345fb6c9cffde726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.5 MB (114511076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74905b33d51e07ea1f67248e5928cc9b350866532b0f05645370593c46d6c76a`
-	Default Command: `["catalina.sh","run"]`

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
# Wed, 16 Dec 2026 04:04:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:04:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:04:15 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:04:15 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:04:15 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 04:09:29 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:09:29 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:09:30 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:09:30 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 12:25:55 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 12:25:55 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 12:25:55 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 12:25:55 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 12:25:55 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 12:25:55 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 12:25:55 GMT
ENV TOMCAT_MAJOR=11
# Wed, 16 Dec 2026 12:25:55 GMT
ENV TOMCAT_VERSION=11.0.30
# Wed, 16 Dec 2026 12:25:55 GMT
ENV TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
# Wed, 16 Dec 2026 12:25:57 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 12:26:04 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 12:26:06 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 12:26:06 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 12:26:06 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 12:26:06 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c087dffe2dc22605eaddfec847a1315a1254d2da879e367cf863b26a1a04a4c`  
		Last Modified: Wed, 16 Dec 2026 04:05:34 GMT  
		Size: 17.6 MB (17579517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8bb3f97e3b2f5609477e65facf9ee8aed48bbb801b51a324160a07519fd764`  
		Last Modified: Wed, 16 Dec 2026 04:10:26 GMT  
		Size: 47.0 MB (46991069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645f5a0dbc1df2babbc0a9b2c9a783d47374b92a0cede1cc83997d023d82066f`  
		Last Modified: Wed, 16 Dec 2026 04:10:24 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04fbf8b224d779f76ba62b0bd4c57a8f64b45f269b2c172d4d54300f190ba383`  
		Last Modified: Wed, 16 Dec 2026 04:10:24 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d6a9df09e170ea40433415e0083344ffc6245d4ee78679d24979cb9cff76e1e`  
		Last Modified: Wed, 16 Dec 2026 12:27:26 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e0c79bb0f8d1549d6332c9ffbaba5f527a137b18964a7ed94cf5ae7b63b8041`  
		Last Modified: Wed, 16 Dec 2026 12:27:27 GMT  
		Size: 14.8 MB (14847124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aabc9d3d608daec0ae127e1d16341011aa4f2559776d8a4fe0f87c69f143e97e`  
		Last Modified: Wed, 16 Dec 2026 12:27:27 GMT  
		Size: 259.5 KB (259549 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:11-jre17-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:717fb3cc6584138e4a7036905ff4de94a265920c1f32c3d4ef40b607556d3477
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4013281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:098d31e47189c61608a1dcf6ff7fbb6b82511ac09fd637db63d69275bd1ff271`

```dockerfile
```

-	Layers:
	-	`sha256:e0bce321f0056ba2205b61d7d7453b5558133b5e6c30793289ad3382594ade56`  
		Last Modified: Wed, 16 Dec 2026 12:27:27 GMT  
		Size: 4.0 MB (3991673 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09339eddd280d4aeba523dade5c315b2c2cae4a363d95928052c8017c05b28a5`  
		Last Modified: Wed, 16 Dec 2026 12:27:26 GMT  
		Size: 21.6 KB (21608 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:11-jre17-temurin-jammy` - linux; s390x

```console
$ docker pull tomcat@sha256:7467072a5747ec67e9fb3ad19b6da2dd67b95e4edc4fe2fdd661f5dabcb88a55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.8 MB (103775223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2d0271c44bc892b8a3ac559e3b37e076aa50c501575cbf25ec047f6eecd867b`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:01:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:01:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:01:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:01:48 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:01:48 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 04:03:04 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='78bd8ff1537ae562a481b173ad34176f7cb92ed2e44e2f6b229b776b6dbebcd1';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:03:04 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:03:04 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:03:04 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 06:31:59 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 06:31:59 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 06:31:59 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 06:32:00 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 06:32:00 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 06:32:00 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 06:32:00 GMT
ENV TOMCAT_MAJOR=11
# Wed, 16 Dec 2026 06:32:00 GMT
ENV TOMCAT_VERSION=11.0.30
# Wed, 16 Dec 2026 06:32:00 GMT
ENV TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
# Wed, 16 Dec 2026 06:32:01 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 06:32:03 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:32:04 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 06:32:04 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 06:32:04 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 06:32:04 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db040621c1ed9f980ece112056f65793286fd69f101345a8f011db5dacf88315`  
		Last Modified: Wed, 16 Dec 2026 04:02:39 GMT  
		Size: 16.1 MB (16109894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca6713c273f5b9eaec918bf30b16695cc2a869bcc76adab157f2c43e77d662e`  
		Last Modified: Wed, 16 Dec 2026 04:03:46 GMT  
		Size: 44.2 MB (44246121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37dd74406d8e78d39b05f6c3d4436fb6a55df4a962fca6400a5dfd45c910e7ad`  
		Last Modified: Wed, 16 Dec 2026 04:03:45 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4afaa3037caf210f05e1ad2c6dd9865939e4eca65b48bb7b765f865ee934473`  
		Last Modified: Wed, 16 Dec 2026 04:03:45 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a02797352cc8185e1c78ce704def59ce839b241ba063bf3c5e4b7875567e1ffc`  
		Last Modified: Wed, 16 Dec 2026 06:32:45 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6801e73ce5f62433b7205901835851f212a3e615864083826408a9ef894e8c00`  
		Last Modified: Wed, 16 Dec 2026 06:32:46 GMT  
		Size: 14.8 MB (14837506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7ab847bd13b87c7ceaf4b738d6a22d65f93cdd56b12f23fce5339616df2d6a`  
		Last Modified: Wed, 16 Dec 2026 06:32:45 GMT  
		Size: 231.4 KB (231393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:11-jre17-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:b5cd5dbafd1a53c2748d8c9d6b082b8c9cd7aaabb5b729c9a0751e814779f1c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4010721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377ab4470adc47b61cd8c17573be99268b45a5fbe3affb2330435df694fce9c6`

```dockerfile
```

-	Layers:
	-	`sha256:b757d4d510cad1a29b8f59ac5937f0c8e85b78f0c725beb33af6a562ace89f52`  
		Last Modified: Wed, 16 Dec 2026 06:32:46 GMT  
		Size: 4.0 MB (3989170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff72e3a7430f4d6a041c643409cc065bdfcc732c395e63c35d28434cac5dd36c`  
		Last Modified: Wed, 16 Dec 2026 06:32:45 GMT  
		Size: 21.6 KB (21551 bytes)  
		MIME: application/vnd.in-toto+json
