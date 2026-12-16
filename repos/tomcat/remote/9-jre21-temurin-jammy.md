## `tomcat:9-jre21-temurin-jammy`

```console
$ docker pull tomcat@sha256:e3af427b196f7a3d2ced005d6bd99665a224156a3444b029a6712a4e8ed085d6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `tomcat:9-jre21-temurin-jammy` - linux; amd64

```console
$ docker pull tomcat@sha256:e65a6bab012dd912d977da71e094960c114fe4a2999a0926d1d9d8700d104f88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.7 MB (113739992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0333fcdb364417a207777351cc376a9b3602de5d815d95cae675441c3ef662e`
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
# Wed, 16 Dec 2026 02:34:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:34:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:23 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:34:23 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:34:23 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 02:34:27 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:27 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:27 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:27 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:55:09 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 04:55:09 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:55:09 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 04:55:09 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 04:55:09 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:09 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 04:55:09 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 04:55:09 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 04:55:09 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 04:55:09 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:55:14 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 04:55:14 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 04:55:14 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 04:55:14 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40fca5c445e00d31395e0734b74f65311b38726846a9ebbabb071d22317edd5`  
		Last Modified: Wed, 16 Dec 2026 02:35:19 GMT  
		Size: 16.1 MB (16120514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180dc489298bc69dc4972232d9327f7585bf9b9dd30bdf4cdc847281c0926d02`  
		Last Modified: Wed, 16 Dec 2026 02:35:20 GMT  
		Size: 53.2 MB (53226888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f5d8850727d06151c9a4f90838f58070c6a47690d26bdc6c4f165b47ff5f0b9`  
		Last Modified: Wed, 16 Dec 2026 02:35:18 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a63d201360105f046511a35ad063d87ecbd3b36d0af8146057da019c37e5d5c5`  
		Last Modified: Wed, 16 Dec 2026 02:35:10 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e137026efd2d134cd042cb13cd149183ccecdb7b78c25e8d9befa6e46d7fbf15`  
		Last Modified: Wed, 16 Dec 2026 04:55:58 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9104e924557e7f5ca65497350d0e7a793c1833fd0cad9fb88a6713f7a7902ac`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 14.3 MB (14282146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe2e37b3b85c42d57db091d1252c14b4f2cfab9c6145a3423c47fc3bc3d09e9`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 230.4 KB (230412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:6a8be63726c798b1d4dd20c421f8de4d26a6e8b5d92bb7f72d7c432d7e70e173
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4006383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce100aae57dc4c154035bbefb74d651f3612013a809af60d3da0797d0a733172`

```dockerfile
```

-	Layers:
	-	`sha256:da4ece8461cef1965ce3098664259f478227d1988c46a4aa09fd8720cf5dcae1`  
		Last Modified: Wed, 16 Dec 2026 04:55:59 GMT  
		Size: 4.0 MB (3985164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4884d27a75ad8f457bdbb95c1a9607bcdd9acf63d855b380c1251b27797a0f3`  
		Last Modified: Wed, 16 Dec 2026 04:55:58 GMT  
		Size: 21.2 KB (21219 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-jammy` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:5b39482d905e2c1650964f4ddc60c418673b23a44fd5960f46b08d143ad283c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.8 MB (110791544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e76a9f2179ab638560915ada8d03aeec54edf847c7b590e0034762912f5afbc`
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
# Wed, 16 Dec 2026 02:35:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:35:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:35:42 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:35:42 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:35:42 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 02:35:46 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:35:46 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:35:46 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:35:46 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 05:32:12 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 16 Dec 2026 05:32:12 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 05:32:12 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 16 Dec 2026 05:32:12 GMT
WORKDIR /usr/local/tomcat
# Wed, 16 Dec 2026 05:32:12 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:12 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 16 Dec 2026 05:32:12 GMT
ENV TOMCAT_MAJOR=9
# Wed, 16 Dec 2026 05:32:12 GMT
ENV TOMCAT_VERSION=9.0.125
# Wed, 16 Dec 2026 05:32:12 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 16 Dec 2026 05:32:12 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 16 Dec 2026 05:32:17 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:32:18 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 16 Dec 2026 05:32:18 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 16 Dec 2026 05:32:18 GMT
ENTRYPOINT []
# Wed, 16 Dec 2026 05:32:18 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3742534a0478de3fde02d1db0abd4730f3100cf6d3e90d5c113178155a231b76`  
		Last Modified: Wed, 16 Dec 2026 02:36:29 GMT  
		Size: 16.1 MB (16050833 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b78cc7db75bee80ecd4accf1f29ad5142e566c6c0fc81006eb8165203311dbe6`  
		Last Modified: Wed, 16 Dec 2026 02:36:29 GMT  
		Size: 52.4 MB (52411886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a22993323792638c240f49051c453d1edafdf186193e7ab1658b6e68b1902f0`  
		Last Modified: Wed, 16 Dec 2026 02:36:28 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e469cb0c6e3ec27057b3614795bfcdcfe83f2624612c909cc73a1016a35fb5`  
		Last Modified: Wed, 16 Dec 2026 02:36:28 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d8ecc8c4ffb809930465e82e4e417270a1e3009cd0504e2f544ad3870a88603`  
		Last Modified: Wed, 16 Dec 2026 05:32:56 GMT  
		Size: 137.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a7cc0d4788b85c584397598df8d9edb58025a5ebf75593610b4d74172f2ab03`  
		Last Modified: Wed, 16 Dec 2026 05:32:57 GMT  
		Size: 14.3 MB (14286237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea7df7c4b070b3b3cfc05fe306e3f268f4bf0bd84e3165370bf6c8e038af0200`  
		Last Modified: Wed, 16 Dec 2026 05:32:56 GMT  
		Size: 229.4 KB (229398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:f1e85eb3c1182829feab7bae50a75fe806419ff5ca0060a74765dbdff9601962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (4006200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:405f58e90db03959dd51fff8cc2a21724a2cbd30d9bcc4e0b2ff4f94045a8269`

```dockerfile
```

-	Layers:
	-	`sha256:32671f5aae9fc88ca0099f96e7548df05283ed285fad4520d9971f37bfa790ed`  
		Last Modified: Wed, 16 Dec 2026 05:32:56 GMT  
		Size: 4.0 MB (3984833 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:149a35a381f7ffecb268b16a43c296186230787bb5bf254d936ce01e393ad89c`  
		Last Modified: Wed, 16 Dec 2026 05:32:56 GMT  
		Size: 21.4 KB (21367 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-jammy` - linux; ppc64le

```console
$ docker pull tomcat@sha256:4ebdbc5026a3d4e8b7bd462ad56848843a4d1ff6b6c4dfcf49d2cb7f4be70238
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.1 MB (123086558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dd59ffa38f955b1e8b62956788bf6ece512947ae011ba123326cf5e887819f9`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 04:29:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 04:29:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 04:29:01 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 04:29:01 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 04:29:01 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:59:37 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:59:37 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:59:38 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:59:38 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 01:37:34 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 01 Dec 2026 01:37:34 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 01:37:34 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 01 Dec 2026 01:37:35 GMT
WORKDIR /usr/local/tomcat
# Tue, 01 Dec 2026 01:37:35 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 01 Dec 2026 01:37:35 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 01 Dec 2026 01:37:35 GMT
ENV TOMCAT_MAJOR=9
# Tue, 01 Dec 2026 01:37:35 GMT
ENV TOMCAT_VERSION=9.0.125
# Tue, 01 Dec 2026 01:37:35 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Wed, 09 Dec 2026 02:18:05 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 09 Dec 2026 02:18:16 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 02:18:18 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 09 Dec 2026 02:18:18 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 09 Dec 2026 02:18:18 GMT
ENTRYPOINT []
# Wed, 09 Dec 2026 02:18:18 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1126fc5ed4522f0b1560470199a93148a42ea8d10377094ae845db65fbc26782`  
		Last Modified: Fri, 20 Nov 2026 04:29:45 GMT  
		Size: 17.6 MB (17589880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5ff4df8221e80662f96678e8e6368245764d46f9ee6e7461bdcaf432659e58f`  
		Last Modified: Mon, 30 Nov 2026 20:00:12 GMT  
		Size: 52.7 MB (52742610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e268aa23a9b2fe36ef63939a18ee45f5065583bb12c730fa58a61ba63cb1ca33`  
		Last Modified: Mon, 30 Nov 2026 20:00:10 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d890790d769a8dd52820a86ad3ab0bbc52a1323b757d40aa4c6eb26995ea3b49`  
		Last Modified: Mon, 30 Nov 2026 20:00:11 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a1bf551ab7f926d33ac534df91a16ab1f2a20d3c10f69c6636db52c0fd54034`  
		Last Modified: Tue, 01 Dec 2026 01:38:07 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9bc7150fd8bc075cd631eba3e9945b64ccbe3f430755172697bfd64bcff10cf`  
		Last Modified: Wed, 09 Dec 2026 02:18:38 GMT  
		Size: 14.3 MB (14307710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7e09090b7ee29948934529a907e861c11cf8dd21a600d8371466089ccc65b2e`  
		Last Modified: Wed, 09 Dec 2026 02:18:38 GMT  
		Size: 3.4 MB (3421869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:9e89e13d247b2696be30ed483c087fbfeca708eec63c063950d62176802c23f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3950218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa27325fde1f34e06ef9b93d8e67bd29a7cb0fcd79a01855f578591ce347e750`

```dockerfile
```

-	Layers:
	-	`sha256:49aa719d8c3f03aa5aae3e5ae746ebd8062e8929aaf1571461df98dc067ad3d7`  
		Last Modified: Wed, 09 Dec 2026 02:18:38 GMT  
		Size: 3.9 MB (3928945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b7251dc97ce2e9c456910ef801b50bb7e4c6b1bfb96b99d4e7ccf10f2737d7c`  
		Last Modified: Wed, 09 Dec 2026 02:18:37 GMT  
		Size: 21.3 KB (21273 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-jammy` - linux; s390x

```console
$ docker pull tomcat@sha256:e9775e79b54cca1e8559a0fd5572da05a73f982c302d07b0ef4f6d76a4a6e529
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.0 MB (110972132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15dcbec1eade1f64f7481b68c96e102264a1c397072e6cbc65a351bd7e238eaa`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:34 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:34 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:35 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:36 GMT
ADD file:a83bdb195516c0bca280c16e544e4f0bdf6a82e6b162e8d9b57202bce79791b7 in / 
# Tue, 17 Nov 2026 09:18:36 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:09:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 03:09:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 03:09:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 03:09:48 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:09:48 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:45:07 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:45:07 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:07 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:07 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:12:58 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 20:12:58 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:12:58 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 20:12:58 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 20:12:58 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:12:58 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:12:58 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 20:12:58 GMT
ENV TOMCAT_VERSION=9.0.125
# Mon, 30 Nov 2026 20:12:58 GMT
ENV TOMCAT_SHA512=8ade0e83353f9b96ba3780c03c74f3f077b09602e3c3a2071f8e64214a55434a4374e6457443a9a84d8d8427fa184cd956383c7003aae0562839d7994e785f31
# Tue, 08 Dec 2026 22:05:32 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 08 Dec 2026 22:05:36 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 22:05:37 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 08 Dec 2026 22:05:37 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 08 Dec 2026 22:05:37 GMT
ENTRYPOINT []
# Tue, 08 Dec 2026 22:05:37 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:0210d82c56b8b437087f28e0731e9e1fcb3ad03a1ea704993d475df7f4fc3a8d`  
		Last Modified: Tue, 17 Nov 2026 10:29:39 GMT  
		Size: 28.5 MB (28539018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c9cb6a8c85e275862a5be07e0a097ed4f184f1eb104502bb786c0563da020aa`  
		Last Modified: Fri, 20 Nov 2026 03:10:11 GMT  
		Size: 16.1 MB (16114273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:541082fa32a8fb3aab40a59c190489c7ed64ace75ec7e1b03d310cde0ced9791`  
		Last Modified: Mon, 30 Nov 2026 19:45:26 GMT  
		Size: 49.4 MB (49378630 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd5eee639fc8708b02687078244054191a0dfe92ca35031a9c89f8462d12a85`  
		Last Modified: Mon, 30 Nov 2026 19:45:25 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d088dbcc2db3bf6103e08a4ec81830f2cd0c0428944e91688a801d03d7f3ec8d`  
		Last Modified: Mon, 30 Nov 2026 19:45:25 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612f3f43d639b78d228fc9d705b40bb668f5ee9bee744142e735a4045adf18a3`  
		Last Modified: Mon, 30 Nov 2026 20:13:14 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6628a5aeed0623a6a2369d39454a97bdc0b641b7018bb2091c9e422f726401bb`  
		Last Modified: Tue, 08 Dec 2026 22:05:52 GMT  
		Size: 14.3 MB (14275762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea129cbba5b2fb1503b9f65011426e6eafd862e82efdd408a6aa3706a86e38d`  
		Last Modified: Tue, 08 Dec 2026 22:05:52 GMT  
		Size: 2.7 MB (2661621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-jammy` - unknown; unknown

```console
$ docker pull tomcat@sha256:7882089683ec43ba43d9d1e67b8ff58bc01c00dc30d2727017e8672ce765092c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3947669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:136d24d171238ac949eb4348f7013488465424dad51af27e2d68b1fff58b734a`

```dockerfile
```

-	Layers:
	-	`sha256:e71989f6fca9bf6ad5a0c26e6e55ad3683d7dc9992b64289f8a25babf1525d3f`  
		Last Modified: Tue, 08 Dec 2026 22:05:52 GMT  
		Size: 3.9 MB (3926448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5f13c88d7e8a94ea43d760b78d72070346459d6b798d31d02a61bd37a748f5a`  
		Last Modified: Tue, 08 Dec 2026 22:05:52 GMT  
		Size: 21.2 KB (21221 bytes)  
		MIME: application/vnd.in-toto+json
