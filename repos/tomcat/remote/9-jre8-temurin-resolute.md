## `tomcat:9-jre8-temurin-resolute`

```console
$ docker pull tomcat@sha256:ae4bd0afac26ee66ab2563d6be18451b69eaacc2107b46b952bce3219c1f2c80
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

### `tomcat:9-jre8-temurin-resolute` - linux; amd64

```console
$ docker pull tomcat@sha256:5b434bd7e5042344a25d20d780c7709854f8c0506a1f8623b1897e54e00ce758
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.4 MB (125379574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfa34194e0a5fab11cb77eac11b97a9230a8fea90066be5f88d962d532f85b0c`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Fri, 06 Nov 2026 10:28:49 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.8947.tar --tag 26.04
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-06T10:28:50.132595+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-06T10:28:50.132595+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.control_data.8947.tar
# Mon, 30 Nov 2026 19:43:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:43:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:43:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:43:13 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:43:13 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:44:15 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:44:15 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:44:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:44:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:24:58 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 20:24:58 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:24:58 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 20:24:58 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 20:24:58 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:24:58 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:24:58 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 20:24:58 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 20:24:58 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 20:24:58 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 20:25:01 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 20:25:02 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 20:25:02 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 20:25:02 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 20:25:02 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:517b871c26eac1b24d47992388bcc20e2afba3643a89e8c4a3921bfa5e1d1d28`  
		Last Modified: Fri, 06 Nov 2026 12:44:30 GMT  
		Size: 42.2 MB (42166579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96aae9022e0e1b310a415e7c2ff1b435d853e8eabb2711cc70f4ad4010cc81b7`  
		Last Modified: Fri, 06 Nov 2026 12:44:32 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975d1ef738b09c6888eadf37f3d2846d1b4f5d96443fef5a1222b510cd2b9969`  
		Last Modified: Mon, 30 Nov 2026 19:43:32 GMT  
		Size: 26.5 MB (26464190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba15afdbc33c85bf51181b1289b67549f8a7a5eda01b303845707e75515c8b5c`  
		Last Modified: Mon, 30 Nov 2026 19:44:28 GMT  
		Size: 42.4 MB (42357557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bef4e8223526f00dede9c726ce4db020af251e085ea88f4045d4671c474f94a5`  
		Last Modified: Mon, 30 Nov 2026 19:44:27 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f553976a1cda31d6ff5013f94fe00d85f0fcc333a24e41325114dcea30ee1669`  
		Last Modified: Mon, 30 Nov 2026 19:44:27 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b1ed0170d2818584121afe13470f2029e94a4906fea4b1906d75211c558a9fe`  
		Last Modified: Mon, 30 Nov 2026 20:25:13 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd53cb117e677835e8f7223787e524546f2c8f55125412102e0c2c84fca77ddb`  
		Last Modified: Mon, 30 Nov 2026 20:25:14 GMT  
		Size: 14.2 MB (14161521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:241adb7e4000a650e1721c2064ab65367f55699d5d4b26e546d120e2f234d962`  
		Last Modified: Mon, 30 Nov 2026 20:25:14 GMT  
		Size: 226.5 KB (226544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-resolute` - unknown; unknown

```console
$ docker pull tomcat@sha256:43a7bcedf158f27afacf46c481fd8aa74e11780c5a71b404dc45b58e30299117
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bfce85a9eb0a20ae38baea545961c0dc23c4553fa4786c9b0b59f0c896f5d65`

```dockerfile
```

-	Layers:
	-	`sha256:41af1a6d17a0008547ace847d9cf9acadf8bbbaf2a43c702f19e3c9a71cf7367`  
		Last Modified: Mon, 30 Nov 2026 20:25:14 GMT  
		Size: 5.2 MB (5226853 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec35f43ae3ee23d58eb4624ef6a5577b8095df88f3919aed80e5ad0101d8d083`  
		Last Modified: Mon, 30 Nov 2026 20:25:13 GMT  
		Size: 24.2 KB (24179 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-resolute` - linux; arm variant v7

```console
$ docker pull tomcat@sha256:c72b5fe7e3d6ba609d20521fb9a37cf81cedb7a41e0766225ae2c1b2b65da86f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.5 MB (112492171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5bcdadd21d62e726c1aaef3dc0423b02ae95b0c6c348e40da852f450d11e80ca`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Mon, 23 Nov 2026 15:52:03 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9000.tar --tag 26.04
# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:52:04.301565+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:52:04.301565+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:52:04 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9000.tar
# Wed, 02 Dec 2026 05:04:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:04:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:04:30 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:04:30 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:04:30 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:05:37 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:05:37 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 06:59:47 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Wed, 02 Dec 2026 06:59:47 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 06:59:47 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Wed, 02 Dec 2026 06:59:47 GMT
WORKDIR /usr/local/tomcat
# Wed, 02 Dec 2026 06:59:47 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:59:47 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Wed, 02 Dec 2026 06:59:47 GMT
ENV TOMCAT_MAJOR=9
# Wed, 02 Dec 2026 06:59:47 GMT
ENV TOMCAT_VERSION=9.0.124
# Wed, 02 Dec 2026 06:59:47 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Wed, 02 Dec 2026 06:59:47 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Wed, 02 Dec 2026 06:59:52 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:59:53 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Wed, 02 Dec 2026 06:59:53 GMT
EXPOSE map[8080/tcp:{}]
# Wed, 02 Dec 2026 06:59:53 GMT
ENTRYPOINT []
# Wed, 02 Dec 2026 06:59:53 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:fe7f57c154efa6dbc07c454c47ac807a22741ad3fde7421ca016d2e0cf6a4c5f`  
		Last Modified: Mon, 23 Nov 2026 20:06:23 GMT  
		Size: 39.4 MB (39363859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eccada44ea556fb3cf0b619e663eafdc16206758ccd848e3cd7cb70e3dbeb30`  
		Last Modified: Mon, 23 Nov 2026 20:06:26 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce5b0dbc13aa0718406fa1593ca28d66662164885770ba2daf6a9351261f2a17`  
		Last Modified: Wed, 02 Dec 2026 05:04:51 GMT  
		Size: 19.1 MB (19136544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf5457738a51a60173bff84d7f97cf4fd3a4fdf1b13a5d4b80e167861733c43`  
		Last Modified: Wed, 02 Dec 2026 05:05:51 GMT  
		Size: 39.7 MB (39692584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b25c21ef9125c85cd936e112f2ab1f843606c0bf3674aa0c9a707417683ed60`  
		Last Modified: Wed, 02 Dec 2026 05:05:50 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e09bc0d75e525c03de559af58f0fd7b3052baf3bf749f59f17e9664dd3f17905`  
		Last Modified: Wed, 02 Dec 2026 05:05:50 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4120f98d77b4e40ae5c918ad6a11729410fdf1d3ada17209676e998daf99f2a`  
		Last Modified: Wed, 02 Dec 2026 07:00:10 GMT  
		Size: 136.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de0b6f09baa4244aebf18abdb91866b939fb25e8667928bf54555e015f96a106`  
		Last Modified: Wed, 02 Dec 2026 07:00:11 GMT  
		Size: 14.1 MB (14097704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d0f8a3587d33a9cec89a3fe3ce3a0538ed2e86ad6e468cb6a5fff7eeadd8d8c`  
		Last Modified: Wed, 02 Dec 2026 07:00:10 GMT  
		Size: 198.3 KB (198300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-resolute` - unknown; unknown

```console
$ docker pull tomcat@sha256:f98eda109eb6cd8614a8bc998e4ea8e7e02c7381d04f80003e467e14747bebd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251305 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2669347f975314b1f1ff5d465b2ff9e65857c3066d9e6cf3309e489577eff829`

```dockerfile
```

-	Layers:
	-	`sha256:3c9c38198e930b6cf86f06c5d4875d18a6fa1d746c6cd7ed10e1190144cacb43`  
		Last Modified: Wed, 02 Dec 2026 07:00:11 GMT  
		Size: 5.2 MB (5226958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:912afabcea67793115d69fe8e1f3aa7fe479b7cd16c28b4682077b271925af88`  
		Last Modified: Wed, 02 Dec 2026 07:00:10 GMT  
		Size: 24.3 KB (24347 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-resolute` - linux; arm64 variant v8

```console
$ docker pull tomcat@sha256:114aa0c8e5c0eaa2c1e71eb735eccc8802e798856f4d0416d63fde9dfab8ea4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122982549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d62dc02311d78732da2bb0ece7367af0f510c08fe3113ce30d3ba6f599da065`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Fri, 06 Nov 2026 10:30:59 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.9013.tar --tag 26.04
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-06T10:31:00.336187+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-06T10:31:00.336187+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.control_data.9013.tar
# Mon, 30 Nov 2026 19:41:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:41:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:41:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:41:38 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:41:38 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:07 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:42:07 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:07 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:07 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:20:30 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 20:20:30 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 20:20:30 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 20:20:31 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 20:20:31 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:20:31 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 20:20:31 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 20:20:31 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 20:20:31 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 20:20:31 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 20:20:35 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 20:20:35 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 20:20:35 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 20:20:35 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 20:20:35 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:7f2c2ca81066ea08302554fea387f3df4b714e7d98ea9c9d1994683b4668b905`  
		Last Modified: Fri, 06 Nov 2026 12:44:39 GMT  
		Size: 41.1 MB (41145813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cedc468d06b2395acfbe15d469c1c490e32250dfff923a25b48590254da93297`  
		Last Modified: Fri, 06 Nov 2026 12:44:42 GMT  
		Size: 386.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d839aa18897cab3b90dfcb53f8f803803dcd42c9c7e55f462b7cce538201b5a`  
		Last Modified: Mon, 30 Nov 2026 19:41:58 GMT  
		Size: 26.1 MB (26097065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd1f77531b77683861adc53b71ce2234d21ffdeeae688bb24a67426f0cf57771`  
		Last Modified: Mon, 30 Nov 2026 19:42:21 GMT  
		Size: 41.3 MB (41345751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6917af428e7359b7b2297f30205b9231129a940a1b3de1dcbcbe4ac428b16a91`  
		Last Modified: Mon, 30 Nov 2026 19:42:20 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:123ead1b14b7f26eefafe05aa7daa42cbc531a1a0ab7995e21ae447af635a5d0`  
		Last Modified: Mon, 30 Nov 2026 19:42:20 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73d9c275f9d9e197c525bb7d3540d10f136fdc0267f82daa4a31094c40f4e49e`  
		Last Modified: Mon, 30 Nov 2026 20:20:48 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:987ad14fa011707a9222737a895e8bbee6cf1f1d627ba37ec73502f46a089b6d`  
		Last Modified: Mon, 30 Nov 2026 20:20:48 GMT  
		Size: 14.2 MB (14165440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:520f9d7e4edb5acb353d0c8383ba7542f99fb00ca331f54de8ddd38e7aad56e4`  
		Last Modified: Mon, 30 Nov 2026 20:20:48 GMT  
		Size: 225.3 KB (225299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-resolute` - unknown; unknown

```console
$ docker pull tomcat@sha256:242c4da1ae352fffd86b5f1d5a00c8797cdbb129ca3fe57bded88f85081d6ec6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4727b477c0703da7f2d597daa10ee531031c0ed2763fc444e32959429e7a30f5`

```dockerfile
```

-	Layers:
	-	`sha256:fea1c4467036fe16ed9f1be6eb7e3cbeee9df7cb4e5390425558c02aca0f5c2a`  
		Last Modified: Mon, 30 Nov 2026 20:20:48 GMT  
		Size: 5.2 MB (5227275 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62344e0fd54a91ff99b7293b3e8383bff447993b41adab78ecde2e21eac01310`  
		Last Modified: Mon, 30 Nov 2026 20:20:48 GMT  
		Size: 24.4 KB (24399 bytes)  
		MIME: application/vnd.in-toto+json

### `tomcat:9-jre8-temurin-resolute` - linux; ppc64le

```console
$ docker pull tomcat@sha256:ab0d8c5a49abc19fbc4a1710d88fbca0f67e1f2dc0dec827124e3bc9ebdec15f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.9 MB (132924274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e914f60cbfb931c408ab738820abc4af9246cfd15e82428ffe02632594e80d4a`
-	Default Command: `["catalina.sh","run"]`

```dockerfile
# Fri, 06 Nov 2026 10:31:02 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.8890.tar --tag 26.04
# Fri, 06 Nov 2026 10:31:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Fri, 06 Nov 2026 10:31:02 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Fri, 06 Nov 2026 10:31:03 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 06 Nov 2026 10:31:03 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-06T10:31:03.049862+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:03 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-06T10:31:03.049862+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:03 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.control_data.8890.tar
# Mon, 30 Nov 2026 19:40:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:40:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:40:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:40:50 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 19:40:50 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:43:12 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='c682a2f8c41ec0a68bbb3ecea261621066951898c7ec8eb3276b593d039d0288';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Mon, 30 Nov 2026 19:43:13 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:43:14 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:43:14 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 22:31:02 GMT
ENV CATALINA_HOME=/usr/local/tomcat
# Mon, 30 Nov 2026 22:31:02 GMT
ENV PATH=/usr/local/tomcat/bin:/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:31:02 GMT
RUN mkdir -p "$CATALINA_HOME" # buildkit
# Mon, 30 Nov 2026 22:31:03 GMT
WORKDIR /usr/local/tomcat
# Mon, 30 Nov 2026 22:31:03 GMT
ENV TOMCAT_NATIVE_LIBDIR=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 22:31:03 GMT
ENV LD_LIBRARY_PATH=/usr/local/tomcat/native-jni-lib
# Mon, 30 Nov 2026 22:31:03 GMT
ENV TOMCAT_MAJOR=9
# Mon, 30 Nov 2026 22:31:03 GMT
ENV TOMCAT_VERSION=9.0.124
# Mon, 30 Nov 2026 22:31:03 GMT
ENV TOMCAT_SHA512=925e4fefe25b2ecccd032acd0b4cb1b506455037ed0f8b0e51824bed839c5e92bf5e58982b990d2fdcbc790bcda1a533db7faffb325f8a7baee939fc8ae871c1
# Mon, 30 Nov 2026 22:31:03 GMT
COPY /usr/local/tomcat /usr/local/tomcat # buildkit
# Mon, 30 Nov 2026 22:31:12 GMT
RUN set -eux; 	apt-get update; 	xargs -rt apt-get install -y --no-install-recommends < "$TOMCAT_NATIVE_LIBDIR/.dependencies.txt"; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:31:15 GMT
RUN set -eux; 	nativeLines="$(catalina.sh configtest 2>&1)"; 	nativeLines="$(echo "$nativeLines" | grep 'Apache Tomcat Native')"; 	nativeLines="$(echo "$nativeLines" | sort -u)"; 	if ! echo "$nativeLines" | grep -E 'INFO: Loaded( APR based)? Apache Tomcat Native library' >&2; then 		echo >&2 "$nativeLines"; 		exit 1; 	fi # buildkit
# Mon, 30 Nov 2026 22:31:15 GMT
EXPOSE map[8080/tcp:{}]
# Mon, 30 Nov 2026 22:31:15 GMT
ENTRYPOINT []
# Mon, 30 Nov 2026 22:31:15 GMT
CMD ["catalina.sh" "run"]
```

-	Layers:
	-	`sha256:3c9701fbb9a70cf7a42c70b0ed1319dc1fda04dcd07e3702eaa3b62fb99eb313`  
		Last Modified: Fri, 06 Nov 2026 12:44:51 GMT  
		Size: 47.3 MB (47281220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:122ff67c910d027fb3961e0d1c3631321593f40c9ed77173f3af88d3e12ebe04`  
		Last Modified: Fri, 06 Nov 2026 12:44:54 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13e4d9c6a7feb6946027cfa775cffc3256136a51008aeba5637658f40c6e869b`  
		Last Modified: Mon, 30 Nov 2026 19:41:43 GMT  
		Size: 29.4 MB (29393677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6883283867d5448040ce78d48f62aef1c704137cfb839f8fb3d9fc0d6ca102a7`  
		Last Modified: Mon, 30 Nov 2026 19:43:50 GMT  
		Size: 41.8 MB (41782183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d20498b05802aae6edbbfbdd1cf1ad1eaf57d7a079f032d050ec6507d9e97b3`  
		Last Modified: Mon, 30 Nov 2026 19:43:49 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6f2ed9124af83b8f3bc159817e80da57fdfbef7f0e955dd091148b25e172081`  
		Last Modified: Mon, 30 Nov 2026 19:43:49 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1be556e44dbd4f755f38cbd2b10b781d13965d94df34e4c0a1173e276258872b`  
		Last Modified: Mon, 30 Nov 2026 22:31:45 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40b38e1249480f94cdd8190395f197cbc9ca0d5bcf43170a21e1702e2961d01`  
		Last Modified: Mon, 30 Nov 2026 22:31:46 GMT  
		Size: 14.2 MB (14200714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:218816a6f953ce76676ada25de4d2c9cac9741cbeb2e2439227e5caf7ab0639e`  
		Last Modified: Mon, 30 Nov 2026 22:31:45 GMT  
		Size: 263.3 KB (263295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `tomcat:9-jre8-temurin-resolute` - unknown; unknown

```console
$ docker pull tomcat@sha256:ff1d9a6c700c1498412b6ab9a29261f2b6376f6549d9aba7c4749e664ccfead2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5255108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5873dcf34ae336d5542e47f605d910c8be29a80bea53cbebc2ab0cc3b6f04506`

```dockerfile
```

-	Layers:
	-	`sha256:83df229c86d5cca63c1a1e9e5ee7263e08e48f0f2635bd04431daec4d9610f2c`  
		Last Modified: Mon, 30 Nov 2026 22:31:45 GMT  
		Size: 5.2 MB (5230842 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a110d2ce0a61c7baf46cbafc39f89d9407529a2062c9a49951d453a5a06279f`  
		Last Modified: Mon, 30 Nov 2026 22:31:45 GMT  
		Size: 24.3 KB (24266 bytes)  
		MIME: application/vnd.in-toto+json
