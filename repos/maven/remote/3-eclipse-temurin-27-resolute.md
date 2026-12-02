## `maven:3-eclipse-temurin-27-resolute`

```console
$ docker pull maven@sha256:62c4a5621378b7f313e57f51de04b14c80cc52763d343df23fbd7bb924c2022e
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

### `maven:3-eclipse-temurin-27-resolute` - linux; amd64

```console
$ docker pull maven@sha256:2173548f79f3a0d9e0a9228d972f4a24d1d86294e2849c1ea1cf83caa68ffc71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.4 MB (190358771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bb3bfb69d2c861283810ecfca8a7794d51ab915c6080c73b66c5697f1ab9e04`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Wed, 02 Dec 2026 05:10:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:10:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:10:27 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:10:27 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:10:27 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Wed, 02 Dec 2026 05:10:42 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        arm64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64el)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:10:43 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:36:18 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:36:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:36:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:36:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:36:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:36:18 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:36:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:36:19 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:36:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:36:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:36:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711929537725dc7f3256e680693e082667052f9068c6261fb69187530fae07b7`  
		Last Modified: Wed, 02 Dec 2026 05:11:03 GMT  
		Size: 16.1 MB (16076074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72482210e62034716db24bea863322854aba60be1cc5b5ccfecd2e634dc74660`  
		Last Modified: Wed, 02 Dec 2026 05:11:05 GMT  
		Size: 93.8 MB (93779998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3dd143059dc6493d18d32c8240746bea27aa2c1dfdbdad3abac6e6ec0bfaa2b`  
		Last Modified: Wed, 02 Dec 2026 05:11:02 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d9d91b3197a844997128142741f71e4b5d3081b45ab286880057c82b983599`  
		Last Modified: Wed, 02 Dec 2026 08:36:34 GMT  
		Size: 29.0 MB (28980107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da1745bd7c4f6333c5ad49cbffc1ccfe7f0a7f98e18ee2f1e0d5ba09c2099913`  
		Last Modified: Wed, 02 Dec 2026 08:36:33 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:646d8d9ec27ef75189407159b98375931b4f0ded0c73c8a1dff9064e8b345fc5`  
		Last Modified: Wed, 02 Dec 2026 08:36:33 GMT  
		Size: 854.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee7f287ee3fb660af35c9c7b83e9fcac93cb2e48e07dea1958a7dd060120fee1`  
		Last Modified: Wed, 02 Dec 2026 08:36:33 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-resolute` - unknown; unknown

```console
$ docker pull maven@sha256:d8c81e258ec59815a1f7abff64022ce763235f35f18d75317da3d7df3c46c328
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6872878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e4eb984bf2b5ed8610d6f02f0adba78bc8e94b4bd76cd44573117e6b20d093a`

```dockerfile
```

-	Layers:
	-	`sha256:184c8066321aaf55c3ab4d242207965b10438063d35d6dfe8806b1d68417df37`  
		Last Modified: Wed, 02 Dec 2026 08:36:33 GMT  
		Size: 6.9 MB (6851243 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ce4373a78056a842eea93a85125338f9e727bfe0ed8d0400621185d326e43e3`  
		Last Modified: Wed, 02 Dec 2026 08:36:32 GMT  
		Size: 21.6 KB (21635 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-27-resolute` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:6da3239a964d3dd73e5c4331da51d7897c581540aa6b761194341925128d1860
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.0 MB (187973689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e775fd3528a4bb07dfa32089be86a06f3fa298bf05e69cea57073983725a66`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Wed, 02 Dec 2026 05:10:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:10:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:10:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:10:24 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:10:24 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Wed, 02 Dec 2026 05:10:41 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        arm64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64el)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:10:43 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:41:39 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:41:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:41:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:41:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:41:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:41:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:41:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:41:39 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:41:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:41:39 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:41:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:41:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:41:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3659b3ac891a926a88738a3d3aa398a00e3e975c87c2f4a8ad97bc737b6de0fa`  
		Last Modified: Wed, 02 Dec 2026 05:11:02 GMT  
		Size: 16.1 MB (16098822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40b3f9c048cc3fba0f05bbe1c9bd83e8ac89133cb1cd3575abfe880dfb091b2a`  
		Last Modified: Wed, 02 Dec 2026 05:11:04 GMT  
		Size: 92.8 MB (92804639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0202a5e3d304938852d935830a234c85e3ad9d3d3ef960993c289c794463e75d`  
		Last Modified: Wed, 02 Dec 2026 05:11:01 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0293b2ef0ad69c5b225e7549b62ab5bf7143cf8ee722894b0fd234fc6dd9248a`  
		Last Modified: Wed, 02 Dec 2026 08:41:55 GMT  
		Size: 28.6 MB (28567890 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b8f33087f1a150f12d8e7c93b066fe00d7ce1335ed94d413d00518fc1d7b715`  
		Last Modified: Wed, 02 Dec 2026 08:41:54 GMT  
		Size: 9.4 MB (9351269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0082d7a4a954522a1ee08cda01e4f4f85257c90024560fed1517955f2b3eac4`  
		Last Modified: Wed, 02 Dec 2026 08:41:54 GMT  
		Size: 855.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87524d0753de18fa6b28086e0f8caaee9677ab2db94992e4770f2789b3bb4edd`  
		Last Modified: Wed, 02 Dec 2026 08:41:54 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-resolute` - unknown; unknown

```console
$ docker pull maven@sha256:b0444956659af1c55daf9552399b82c100e3e09cc4a9cf828e6ec50bff73e46d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7066693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b0c7ad754467bf74b2d37cd99c46dee954d53351a5e286dd7c568f6dd5abcf7`

```dockerfile
```

-	Layers:
	-	`sha256:5e96fde0422dc688965541477b81da4f7544fe7de52045918bea91275927296d`  
		Last Modified: Wed, 02 Dec 2026 08:41:54 GMT  
		Size: 7.0 MB (7044791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d3c479efc2ad0d9ca57c3e1b3c7e800ade3d1f912937bb22e63d9fc7beca5106`  
		Last Modified: Wed, 02 Dec 2026 08:41:54 GMT  
		Size: 21.9 KB (21902 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-27-resolute` - linux; ppc64le

```console
$ docker pull maven@sha256:9219f32005fc3095870aadd7d72c1d61983bb10383a19c9e5cbd6911ab66608b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.1 MB (209132627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6487f8af17e88639eb458d96cf8c5eb4963754669b56545326f4af90c5d2ad61`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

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
# Fri, 20 Nov 2026 17:39:56 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:39:56 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:39:56 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:39:56 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 17:39:56 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 30 Nov 2026 20:03:44 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        arm64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64el)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Mon, 30 Nov 2026 20:03:48 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 20:03:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 20:03:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 20:03:49 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 02:11:29 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 02:11:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Tue, 01 Dec 2026 02:11:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:11:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Tue, 01 Dec 2026 02:11:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Tue, 01 Dec 2026 02:11:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Tue, 01 Dec 2026 02:11:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Tue, 01 Dec 2026 02:11:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Tue, 01 Dec 2026 02:11:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Tue, 01 Dec 2026 02:11:30 GMT
ARG USER_HOME_DIR=/root
# Tue, 01 Dec 2026 02:11:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Tue, 01 Dec 2026 02:11:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Tue, 01 Dec 2026 02:11:30 GMT
CMD ["mvn"]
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
	-	`sha256:48db253537344985544c94a6266e1cb894fd28ef42b32d37a4822f680f5dcee9`  
		Last Modified: Fri, 20 Nov 2026 17:41:48 GMT  
		Size: 22.4 MB (22431242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5333e6132f2156fc9c84c1b73aa72c5c42a9fe3d10f0d1f97b6a9354b2fe9b5f`  
		Last Modified: Mon, 30 Nov 2026 20:04:47 GMT  
		Size: 92.1 MB (92076228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912ca80a189ad5040ef5400cfd90ee0457d3373d54add040060b8120acb5ed2c`  
		Last Modified: Mon, 30 Nov 2026 20:04:44 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cb9cd3e280eccc1e05010b86c0ad8b127f7b0f9d9f27f4343ccbdd2b833ec4c`  
		Last Modified: Tue, 01 Dec 2026 02:12:16 GMT  
		Size: 38.0 MB (37988759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aef1e712adb744070d16a19706d3938c7409656d8344d5aebde31c0f0d234c3a`  
		Last Modified: Tue, 01 Dec 2026 02:12:15 GMT  
		Size: 9.4 MB (9351281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5edf103222d826225b140c88f5062f256fa6a70d74b83864e130aeb44ceaff9b`  
		Last Modified: Tue, 01 Dec 2026 02:12:15 GMT  
		Size: 857.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aaaee31e2fe83e634fb5cdb78c472008d501a78c62579c0e37d1a6ec7720089`  
		Last Modified: Tue, 01 Dec 2026 02:12:15 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-resolute` - unknown; unknown

```console
$ docker pull maven@sha256:010aef3af26a7852f97422353ee75a4478cbeefe7c23483226686c312b29b379
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.9 MB (6934039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:133b70c232e88cd88f012d4b3d2a657e2fd0d8efa4c7648a5bf312ca38999aea`

```dockerfile
```

-	Layers:
	-	`sha256:1b09e1b40e7ce052b6b24c3d41c17a6ff4b58e39091a6b8fee5b2412f7e0f999`  
		Last Modified: Tue, 01 Dec 2026 02:12:15 GMT  
		Size: 6.9 MB (6912286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:489284bbfec7c9ebf6a79036a6d77af793d9f15eaab643b157e1d79610549a48`  
		Last Modified: Tue, 01 Dec 2026 02:12:14 GMT  
		Size: 21.8 KB (21753 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-27-resolute` - linux; s390x

```console
$ docker pull maven@sha256:7704e34a86d7988d979c8eb8079da51b8857b43e66a2fd37cf6226e62af29a1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.2 MB (186236279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c315871ebe7aa820fe3698f3c1657f5f033b6b58e20470753b983710e21a263`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8912.tar --tag 26.04
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:50:38.973915+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:50:38.973915+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:50:38 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8912.tar
# Wed, 02 Dec 2026 05:06:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:06:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:06:30 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:06:30 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:06:30 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Wed, 02 Dec 2026 05:07:40 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        arm64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64el)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:07:41 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:07:41 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:07:41 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:07:41 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 07:46:52 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:46:52 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 07:46:52 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:46:52 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:46:52 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 07:46:52 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 07:46:52 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 07:46:52 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 07:46:52 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 07:46:52 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 07:46:52 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 07:46:52 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 07:46:52 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:271631d07f782c495fc9120cde7cf58dae68fe353e7e8efa6e8a4ad67a2880ad`  
		Last Modified: Mon, 23 Nov 2026 20:06:42 GMT  
		Size: 41.9 MB (41874319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4fe8422283e7e4c8ef9b50f6eefde14c7e7e24d6b9395b17708ed4eaa06567`  
		Last Modified: Mon, 23 Nov 2026 20:06:45 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60d56aa86ad1868bdb529c612be9882af0b234cb020ddcd1dd90002665058ee`  
		Last Modified: Wed, 02 Dec 2026 05:07:08 GMT  
		Size: 14.7 MB (14658690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4166c6d38d9f99746a3ad2a6f964e4700c4fe34555088baf812e109997745795`  
		Last Modified: Wed, 02 Dec 2026 05:08:06 GMT  
		Size: 90.2 MB (90207163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc6c6ea5929651212a59ed70ef3fc0cf2c7d402450701a11bbf1167574f46cd8`  
		Last Modified: Wed, 02 Dec 2026 05:08:04 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03ce8794a6fa9ab797abba3bbba8beb8a6eaa5a2ecaed0fda78cd5a1a12a010a`  
		Last Modified: Wed, 02 Dec 2026 07:47:13 GMT  
		Size: 30.1 MB (30140943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:231dcc668842659e2d606288ac8b34b9e30cb47433d4074f1b3b1af6aed6d5a3`  
		Last Modified: Wed, 02 Dec 2026 07:47:12 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09f09c67b5075a1580000d73ccc9ec4f0b6fb27229d48b4b598adfdf2276d7a8`  
		Last Modified: Wed, 02 Dec 2026 07:47:12 GMT  
		Size: 854.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc97f6c600c841b78de61dd89575fc7bf302028717beb50ee6d92e2940b40f31`  
		Last Modified: Wed, 02 Dec 2026 07:47:12 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-resolute` - unknown; unknown

```console
$ docker pull maven@sha256:b30e3c04c72e3f59d622574bd94b050843bb431c353582a5d77d6b89bdcd0696
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6790235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78f5ce69b57896060378f975b9d63d4eee76fa4a27c6d336e2a9e459b13aaa94`

```dockerfile
```

-	Layers:
	-	`sha256:9df66a8986fcaa9344c62fbbfaf36e48095dfe4d7dd475808ac594cb45a7aeca`  
		Last Modified: Wed, 02 Dec 2026 07:47:12 GMT  
		Size: 6.8 MB (6768598 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66d3afb8a5376665ba5271b1d5b169907bca2f20880598092099dfcb44871d7f`  
		Last Modified: Wed, 02 Dec 2026 07:47:12 GMT  
		Size: 21.6 KB (21637 bytes)  
		MIME: application/vnd.in-toto+json
