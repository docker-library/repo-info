## `tomcat:9-jre21-temurin-noble`

```console
$ docker pull tomcat@sha256:2a23a03a1883ad0cbc3d5f6bd1cabfd513cebb04965041a39d4e33bd94680005
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `tomcat:9-jre21-temurin-noble` - linux; amd64

```console
$ docker pull tomcat@sha256:41344197588d4a4437929d02cbb08ae151097b604998fb611c72a37bb7918b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120484606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:803a9f55df7fd43929b8419d36768add4a7bcda46e3d1c39c6c44c055b1cfce5`
-	Default Command: `["catalina.sh","run"]`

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
# Mon, 30 Nov 2026 19:48:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:48:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:48:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:24 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:48:28 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:48:28 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:48:28 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:28 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:24:37 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 20:24:37 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:24:37 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 20:24:37 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 20:24:37 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:24:37 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:24:37 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 20:24:37 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 20:24:37 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 20:24:38 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 20:24:41 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 20:24:43 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 20:24:43 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 20:24:43 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 20:24:43 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffced3708b5b0f01de703d349139dc0be1149a9c2e2a4417a70bf83c6f07b472`  
		Last Modified: Mon, 30 Nov 2026 19:48:41 GMT  
		Size: 23.1 MB (23077976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64e44cdb25caa21edaf6a919eb511a9f7e6d657ac58043e4b3fbbf1c4eda1866`  
		Last Modified: Mon, 30 Nov 2026 19:48:42 GMT  
		Size: 53.2 MB (53227114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3b07aa680aa1395c563bc59500c3ea66b6a80d65305980624d3f4e183fe712`  
		Last Modified: Mon, 30 Nov 2026 19:48:40 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3421f21a054daf214c0074ae44727f4b511fdb8e936e9a4973d94194d6f8a16a`  
		Last Modified: Mon, 30 Nov 2026 19:48:40 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68f4a25584a40b62784dbb4fc77430a31b187eb7a5fbd5ceecd7e2e298b42d6c`  
		Last Modified: Mon, 30 Nov 2026 20:24:53 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0750a7bc00558955d0cdf0d891877b86daefd3cd2beccb276019d2f8a2c29bf`  
		Last Modified: Mon, 30 Nov 2026 20:24:53 GMT  
		Size: 14.2 MB (14158024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:290d0dc0195a7875de063ffa8137a943421ea274114557dc0067d93e5d19b7ca`  
		Last Modified: Mon, 30 Nov 2026 20:24:52 GMT  
		Size: 225.4 KB (225369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:99f6aa3fee9ae6d15366a29e34b341b6d8fb560e1c7b92bcddfd9bcf829df8f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3350818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ccc091adf4408d910a9b3e5633c90bf15bf3911ce9634322d2eeab1c2790623`

```dockerfile
```

-	Layers:
	-	`sha256:17d83bb8ffa4cb23079a6a99b072c8a5ebc535d6e0026775963de7dbd861c276`  
		Last Modified: Mon, 30 Nov 2026 20:24:52 GMT  
		Size: 3.3 MB (3329599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68077f5fa830e790c7c0fb0436c46a774d5ece996c2b8c5b0bce42adebff8f97`  
		Last Modified: Mon, 30 Nov 2026 20:24:52 GMT  
		Size: 21.2 KB (21219 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-noble` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:6f3663de70eed52946aacab18a63a60eb915d1e1c47e5f21e9c0360ac43f7e83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118632122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ba7d567d31a7b185234c092120b819b38e5736a1800422b6aa62e1394d81227`
-	Default Command: `["catalina.sh","run"]`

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
# Mon, 30 Nov 2026 19:45:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:45:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:45:46 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:45:46 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:45:46 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:45:49 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:20:04 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 20:20:04 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:20:04 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 20:20:04 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 20:20:04 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:20:04 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:20:04 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 20:20:04 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 20:20:04 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 20:20:05 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 20:20:09 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 20:20:10 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 20:20:10 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 20:20:10 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 20:20:10 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59095a5b31f8b6884f069a55381e5102a32aa9afbb1b9646513294acee88e242`  
		Last Modified: Mon, 30 Nov 2026 19:46:03 GMT  
		Size: 22.9 MB (22856305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e317a21d57d0b99770191f72b2f32b04cabe27254e9f4b849aa911694ad37991`  
		Last Modified: Mon, 30 Nov 2026 19:46:04 GMT  
		Size: 52.4 MB (52412305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295afcbec6e8b03f52d31542258a4472725b6cc7cc03c2f8e7c051f17211b1ce`  
		Last Modified: Mon, 30 Nov 2026 19:46:02 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d74921d44b51714601ec46ac2b8d47ca3d0e189aa7c68906a0b98da8de7afd27`  
		Last Modified: Mon, 30 Nov 2026 19:46:02 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7392d036ac52f3afc937daff7ee7970c98906e6b824a32d0de2f3536b134fd69`  
		Last Modified: Mon, 30 Nov 2026 20:20:20 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df075a6955fd4d6b9c75d534178e6745a3046ac76cad1ea57828d9ff65d62369`  
		Last Modified: Mon, 30 Nov 2026 20:20:20 GMT  
		Size: 14.2 MB (14169375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b3180c8f8c6f6f09c2b41d282b88d004976a0b781d06b02321a2074b5e090d`  
		Last Modified: Mon, 30 Nov 2026 20:20:20 GMT  
		Size: 226.0 KB (225992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:925fff30d83e94880b4e7b9a1312c12d06fd0acc7ea51c1b6908305b25c014e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3351425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04be675ff597aadf0fe0ff2fb22f64655ee2c7ebd2e51f6f0cd9740f0549a77`

```dockerfile
```

-	Layers:
	-	`sha256:5e2960872e2ccd1addb836d5b09a000bddb624b08acdf441ea391b95d46aa6c0`  
		Last Modified: Mon, 30 Nov 2026 20:20:20 GMT  
		Size: 3.3 MB (3330059 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:686b1c722ca85ee3b732a354ce6bab3a90d75d425c34647960848f4288c071d1`  
		Last Modified: Mon, 30 Nov 2026 20:20:19 GMT  
		Size: 21.4 KB (21366 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-noble` - linux; ppc64le

```console
$ docker pull tomcat@sha256:1a9395ecafe58310d8fce25539072c54af5094a60730c2d0019056c40867b15f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.3 MB (127259660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37bab79027a2e0b1e9f081e174656b931ef4600b693fe152002717bfca31c51e`
-	Default Command: `["catalina.sh","run"]`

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
# Fri, 20 Nov 2026 03:22:43 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 03:22:43 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 03:22:43 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 03:22:43 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:22:43 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:59:29 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:59:30 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:59:31 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:59:31 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 01:37:14 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Tue, 01 Dec 2026 01:37:14 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 01:37:14 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Tue, 01 Dec 2026 01:37:14 GMT
WORKDIR /usr/local/tomcat
# Tue, 01 Dec 2026 01:37:14 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Tue, 01 Dec 2026 01:37:14 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Tue, 01 Dec 2026 01:37:14 GMT
ENV TOMCAT_MAJOR=9
# Tue, 01 Dec 2026 01:37:14 GMT
ENV TOMCAT_VERSION=9.0.124
# Tue, 01 Dec 2026 01:37:14 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Tue, 01 Dec 2026 01:41:34 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Tue, 01 Dec 2026 01:41:42 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 01:41:44 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Tue, 01 Dec 2026 01:41:44 GMT
EXPOSE map[8080/tcp:{}]
# Tue, 01 Dec 2026 01:41:44 GMT
ENTRYPOINT []
# Tue, 01 Dec 2026 01:41:44 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:6c769a4f95bc536aae313c2bf7fcbf46e8cc18ed65fefad2a8ccfc1b5b7a63b4`  
		Last Modified: Tue, 10 Nov 2026 20:09:39 GMT  
		Size: 34.4 MB (34406239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ebaa1e7b750c6d8a6862f3d311b4d62adccafbcc2e1d7c53d1e1cc58d69abc`  
		Last Modified: Fri, 20 Nov 2026 03:23:15 GMT  
		Size: 25.7 MB (25655366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e94aae545eaebd5d9c3df3d8bc24be71c223c1106296ea15eca69790a65d840`  
		Last Modified: Mon, 30 Nov 2026 20:00:08 GMT  
		Size: 52.7 MB (52742847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dbca651fb8fd39f2be1978d636de9937bc45ca3c1a07f08b7aaa690542dc205`  
		Last Modified: Mon, 30 Nov 2026 20:00:02 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c833d27f647c7ce510283a5893d44db0974a22ca3a9744704b27dbf86b87e5c1`  
		Last Modified: Mon, 30 Nov 2026 20:00:02 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6644ea9aa2824613010edf0fca260ef3a0407a0515cd99d8a56e028cc90af18`  
		Last Modified: Tue, 01 Dec 2026 01:37:44 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d2a833cc8d8a3217ef4384e77795d4ff70e1bdbab87b6df48cafa935e22811e`  
		Last Modified: Tue, 01 Dec 2026 01:42:04 GMT  
		Size: 14.2 MB (14195199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcbcafd57ec7a957bd261870ea965f075faa3b2b930f92be570a3d226ddcf9b6`  
		Last Modified: Tue, 01 Dec 2026 01:42:04 GMT  
		Size: 257.2 KB (257183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:838cb5825110cd1948d44560500374f4e89a6dc8dfd973769dd9468fa6c62ad3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3353691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e271a0f7daf57d09b011c301012dac9ad544a25e5027a2ad3eb7981487145dc7`

```dockerfile
```

-	Layers:
	-	`sha256:3d5ceb89a1abb8c4e81674bf655d1111bec9cde37c3b314fdec0769fdef343fe`  
		Last Modified: Tue, 01 Dec 2026 01:42:04 GMT  
		Size: 3.3 MB (3332420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95382c065164a230876dacf085d32d30b1364542852f823b911d8a41c0f0b34d`  
		Last Modified: Tue, 01 Dec 2026 01:42:04 GMT  
		Size: 21.3 KB (21271 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-noble` - linux; riscv64

```console
$ docker pull tomcat@sha256:4e83fa54afb91df1cfcca8574d836cacb0e4646bb559fa4cc847589b75cba6a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.4 MB (121410563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dde3b17197594f11c0fbaff7ff78ae5722bf4ecbd1849c6d8909ba5671210374`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Tue, 10 Nov 2026 19:16:46 GMT
ARG RELEASE
# Tue, 10 Nov 2026 19:16:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 19:16:48 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 19:17:35 GMT
ADD file:b739783b120e1fea895e515de51bc427a7b45bddacec1b5951a3b9dd61a6372c in / 
# Tue, 10 Nov 2026 19:17:39 GMT
CMD ["/bin/bash"]
# Tue, 24 Nov 2026 08:31:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 24 Nov 2026 08:31:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 08:31:10 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 24 Nov 2026 08:31:10 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 08:31:10 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 24 Nov 2026 08:38:26 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          echo "Temurin ${JAVA_VERSION} binary for ${ARCH} is not available yet; retry after it is published upstream.";          exit 1;          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Tue, 24 Nov 2026 08:38:27 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 24 Nov 2026 08:38:27 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 24 Nov 2026 08:38:27 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 10:27:16 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 10:27:16 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 10:27:16 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 10:27:16 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 10:27:16 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 10:27:16 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 10:27:16 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 10:27:16 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 10:27:16 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 10:33:49 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 10:34:32 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 10:34:41 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 10:34:41 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 10:34:41 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 10:34:41 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:7f24f91041ad0797f8c2f3b84db5d26e73fd8ae9bcd2d6669d6c58426319998e`  
		Last Modified: Tue, 10 Nov 2026 20:09:46 GMT  
		Size: 31.1 MB (31074306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faac656b5c61462cd64bc1c92c16f1a740095a9f47d6d9a42fba7a8aff03e919`  
		Last Modified: Tue, 24 Nov 2026 08:41:08 GMT  
		Size: 22.7 MB (22734175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fcab8f78735de93ac3433756fb93f64e62077595d36c77fdfd3b70d147bf3f3`  
		Last Modified: Tue, 24 Nov 2026 08:41:12 GMT  
		Size: 52.7 MB (52702845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b24d16f91b75ea189f5056640fc40432105360449f53b432ce83c2b6658e29ce`  
		Last Modified: Tue, 24 Nov 2026 08:41:01 GMT  
		Size: 161.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53514c5393d3cb6b12485091bc68cb317af2e5e1281fa49f2f217e9427145209`  
		Last Modified: Tue, 24 Nov 2026 08:41:01 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dadf5190283c008dbfc0e9b69594d2f47d637f04a13b680734a1f22775d9968`  
		Last Modified: Mon, 30 Nov 2026 10:30:01 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bfacf4f016a310299f058fb83b4762b20efb3a473d24d0d607e335e0b71f5ed`  
		Last Modified: Mon, 30 Nov 2026 10:36:28 GMT  
		Size: 14.7 MB (14667434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5823f727f8ef01d407ddb285b01c96c5df36a4250facfbedd3182a40b7b3984`  
		Last Modified: Mon, 30 Nov 2026 10:36:26 GMT  
		Size: 229.0 KB (228975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:2485efdfe8b59586f9fb14b1bafa66b5edbca742e7e5b77bafb2f3208c2fe391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3342939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:252ef9d808247b2d8f92767a56af07ee42930dba41c238ee5d808f21103bf38a`

```dockerfile
```

-	Layers:
	-	`sha256:2c3f80d5666bd6af1d41545dd2677598a728471d57bd7f9e05ec9b533f9c608e`  
		Last Modified: Mon, 30 Nov 2026 10:36:26 GMT  
		Size: 3.3 MB (3321668 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb05a32871172dcaf47af0570ac3824d72b3492edd9e2e7653122424d4676be5`  
		Last Modified: Mon, 30 Nov 2026 10:36:26 GMT  
		Size: 21.3 KB (21271 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre21-temurin-noble` - linux; s390x

```console
$ docker pull tomcat@sha256:651c7875eb925e911920a9b69bc9c602de8be2e593633687b3d3e671d23ced2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116538734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:173f1f7934947b24732d15725dc9fe23c01a4e020294c9a29a4d34745103617c`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Tue, 10 Nov 2026 18:30:54 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:30:54 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:30:54 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:30:56 GMT
ADD file:f57d73889514e35770bca8a6b376ae28a49d35f7eca0530120c0e5edda118257 in / 
# Tue, 10 Nov 2026 18:30:56 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:09:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 03:09:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 03:09:03 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 03:09:03 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:09:03 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 30 Nov 2026 19:45:02 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        riscv64)          ESUM='bc5acf3fb17a177e808cddad7c0b33613425fc0e5bf737212ab5de2a09283a80';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_riscv64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 19:45:03 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:03 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:03 GMT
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
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 20:12:58 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 20:15:29 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 20:15:32 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 20:15:33 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 20:15:33 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 20:15:33 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 20:15:33 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:d6a4828736418640f88890fd03d6d03e5c40e83e24d598ed323f41ba7e349b4f`  
		Last Modified: Tue, 10 Nov 2026 20:09:53 GMT  
		Size: 30.0 MB (29967433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52c7cd21b4d8d9492112542b905ec30c3fb4ad466d6610ff1b23bfe8c91d966e`  
		Last Modified: Fri, 20 Nov 2026 03:09:32 GMT  
		Size: 22.8 MB (22787357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded6815c4660451ade5a6e71e9bdd1706b2f27c8b7c177d40af764247fd1f5cd`  
		Last Modified: Mon, 30 Nov 2026 19:45:22 GMT  
		Size: 49.4 MB (49378849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8d474ae58d310455c5e5252dac04a7ab2b0cc4d861bdc283b62dc528a811c72`  
		Last Modified: Mon, 30 Nov 2026 19:45:21 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13ec4daee83a9f17dcf18c7d859b12e2bd9c3e33dd2d36f47a130de87384f449`  
		Last Modified: Mon, 30 Nov 2026 19:45:21 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60eab16c3159fd8c518c46410d0de173ad253f04336192c8d5350f04a9599952`  
		Last Modified: Mon, 30 Nov 2026 20:13:15 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba708be61c96835cf1a67744bc8e586d8ba9d0a4afcddff2f5a1af9b405a58cc`  
		Last Modified: Mon, 30 Nov 2026 20:15:45 GMT  
		Size: 14.2 MB (14168904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6da6032a21aef9ad7ae97206192053ecc226b859eb5542132007e262acfc991`  
		Last Modified: Mon, 30 Nov 2026 20:15:45 GMT  
		Size: 233.4 KB (233366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre21-temurin-noble` - unknown; unknown

```console
$ docker pull tomcat@sha256:17e45a6c37e9f3b7855857df71d0becb8ed65867192853f073eff8faad77befd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3351767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dd90a5a82bf51ebe45ba5001e5fc39a01d2ea05a8e414b9115fbf0df9981445`

```dockerfile
```

-	Layers:
	-	`sha256:dc95c50d843fd139f6000d41244bb5c4e3461268a6efdd3aaf42dde9738d2195`  
		Last Modified: Mon, 30 Nov 2026 20:15:45 GMT  
		Size: 3.3 MB (3330548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be0685df7e41d86d78721989814cc17b613f2e2b0330abe34262470413f5b7c8`  
		Last Modified: Mon, 30 Nov 2026 20:15:45 GMT  
		Size: 21.2 KB (21219 bytes)  
		MIME: application/vnd.in-toto+json
