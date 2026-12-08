## `eclipse-temurin:27-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:a171291a43ca088f8f8e7d245e0ee9c867d10d18eb2f2ba3881f99f2daed1773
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

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:ce1d64efc0268372adcb5e50d4ca04ff2b35325d9fbf132cad1ac706f1c33847
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136436254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:784f8821288148651ebde1d7884c7339125977ed85a690636f0cdb26a6e3cc21`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:23:06 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:23:06 GMT
ENV container oci
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:4fe15ae6dfa9660cd921bb441c4d076bb4a7aa13538804fef91302c25a55f2ad in /      
# Mon, 07 Dec 2026 09:23:07 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:23:07 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:00ff2da8f964f00e3ba4395a650591e504dbd006233de12012fb032d9602b680 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:23:07 GMT
COPY dir:00ff2da8f964f00e3ba4395a650591e504dbd006233de12012fb032d9602b680 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:23:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:22:43Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:22:43Z" "architecture"="x86_64" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:22:43Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 17:56:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:56:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:56:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:56:44 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:56:44 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 17:57:11 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:57:11 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:57:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:57:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5e2184c49fd11fb0f91bb1ec78f46ec00e714c3308a7bc1f9916aef807826e46`  
		Last Modified: Mon, 07 Dec 2026 10:20:05 GMT  
		Size: 35.0 MB (35000960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e8a19164815d2a7068717b8c5947be09e22b63fe54aff978a420500513e515f`  
		Last Modified: Tue, 08 Dec 2026 17:57:01 GMT  
		Size: 38.1 MB (38052904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aaf986420ab3f54da873b8319edc3c39c550ac60fedf55bf5ada65d5133794c`  
		Last Modified: Tue, 08 Dec 2026 17:57:27 GMT  
		Size: 63.4 MB (63379793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5afe6fe9926e6681454f881a6cf45ad065a74667b27efb6d3c32f59b300534d4`  
		Last Modified: Tue, 08 Dec 2026 17:57:24 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76ab49a396f634d70e5b82bfda34c6ea32a1245b23a3ff344c4fad886cccae87`  
		Last Modified: Tue, 08 Dec 2026 17:57:25 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ffb5a130c1a408e6c0ac13afb6bb843e5d44bd56f4583c8fb72f28a62357f660
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3719786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d475163fe833ecb07b2bf971d52d13cf93208f7877693414c8f773b3ba262eb`

```dockerfile
```

-	Layers:
	-	`sha256:2ec7d0b0d4e639889800566de26fe35d68252a490395ee13e7d9f73adb2cb3d6`  
		Last Modified: Tue, 08 Dec 2026 17:57:25 GMT  
		Size: 3.7 MB (3699408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c9ffec97bae1806da39706e5c8a7950b5741895d58135e637eb3d4338f15e47`  
		Last Modified: Tue, 08 Dec 2026 17:57:25 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:0c4800a17b7e76656d9b56cd369fe63f179cfc9fdfecacac77c744f36c21636b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.4 MB (133424804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:411be8f5ac8c7e3967c44f847322ef00ac7ce842e8493d745e1965826372e6a5`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:24:36 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:24:36 GMT
ENV container oci
# Mon, 07 Dec 2026 09:24:37 GMT
COPY dir:9544337f51e3df786759a51e2b3f100385732f6687c6309bc1c3b0180d4005e7 in /      
# Mon, 07 Dec 2026 09:24:38 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:24:38 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:24:38 GMT
COPY dir:125fdaaef7da30d92da3909e87074c531e847c2dbc47ee7aaaef32262ecd5b56 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:24:39 GMT
COPY dir:125fdaaef7da30d92da3909e87074c531e847c2dbc47ee7aaaef32262ecd5b56 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:24:39 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:24:06Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:24:06Z" "architecture"="aarch64" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:24:06Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 17:56:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:56:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:56:53 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:56:53 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:56:53 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 17:57:21 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:57:21 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:57:21 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:57:21 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e41fcb3fb570511550f83a65981cfbbf5114048bcda8cacd52f3a069f2677cf1`  
		Last Modified: Mon, 07 Dec 2026 10:20:09 GMT  
		Size: 33.1 MB (33113723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be052cb13da06597d5570d10454eeec2dc0c94e28159ef91af8c0b835ed6f91`  
		Last Modified: Tue, 08 Dec 2026 17:57:11 GMT  
		Size: 38.0 MB (37987776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c327796f56ffc60ed96c3496a90c699306d6d88a0940d75968caac8712445c69`  
		Last Modified: Tue, 08 Dec 2026 17:57:38 GMT  
		Size: 62.3 MB (62320707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ac18b998ce5359ba5de6039e85e3757da0ce6c33a284ce4faa9361176f10eba`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9705712d746f88ab453a9132648e70c365d69accf3efe8e474dfeed9c1b15750`  
		Last Modified: Tue, 08 Dec 2026 17:57:36 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d2f9cc77977df936c7e3aaa40feba2f0abff0dd474c03365ab2de2a75007931f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3719301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad7d3bdef2e6e1bff793206ae29d0e4eb6cb2e1ad0e5d13e4b7acea446110089`

```dockerfile
```

-	Layers:
	-	`sha256:0ea8058dc60536cb86df26f38e75198d338b77d0a1db7d3395601fadd3b61075`  
		Last Modified: Tue, 08 Dec 2026 17:57:36 GMT  
		Size: 3.7 MB (3698819 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0f539fdb52858c3ac03b8884d243366e6da67a021067328964b93c9ef2b7b1d`  
		Last Modified: Tue, 08 Dec 2026 17:57:36 GMT  
		Size: 20.5 KB (20482 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:be8d262eeefe4c9b1942a5e5b3a05b19c1bea30d743c954b8433cab1abc25ead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.9 MB (140877208 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3213d6dc8c0ba8c5a9a13893d2c5f434da582b1da98be5b006f539cd8d286a80`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:26:02 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:26:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:26:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:26:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:26:03 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:26:03 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:26:03 GMT
ENV container oci
# Mon, 07 Dec 2026 09:26:04 GMT
COPY dir:33117a6c3748d81c4aa622a5fc9e76f6eda2549d8886a38c8813cb6a225d6bda in /      
# Mon, 07 Dec 2026 09:26:04 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:26:04 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:26:04 GMT
COPY dir:5ebef422e5c54081991be35b9b35b691aa93f89704c1a818976a3021dd4ec402 in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:26:04 GMT
COPY dir:5ebef422e5c54081991be35b9b35b691aa93f89704c1a818976a3021dd4ec402 in /root/buildinfo/      
# Mon, 07 Dec 2026 09:26:05 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:25:32Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:25:32Z" "architecture"="ppc64le" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:25:32Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 17:55:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:55:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:55:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:55:44 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:55:44 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 18:00:47 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 18:00:48 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 18:00:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 18:00:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:41dde2db3bfff451f1338e7094adef3d058537442f898ba5967b77808019bae6`  
		Last Modified: Mon, 07 Dec 2026 12:25:33 GMT  
		Size: 39.1 MB (39131065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:191ad86071dac303bc4d98ed3d98bde74ae99affe192ef64a8b57cb55d706c2f`  
		Last Modified: Tue, 08 Dec 2026 17:56:23 GMT  
		Size: 39.8 MB (39817914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfacf6f045ffa1656cbb0b56410cb1c2172ec842768c8126a749d0d1d2c7d449`  
		Last Modified: Tue, 08 Dec 2026 18:01:24 GMT  
		Size: 61.9 MB (61925632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1873446645a5a32050056f63aebf3e47d8c452149afbaab84bc75987d11f825`  
		Last Modified: Tue, 08 Dec 2026 18:01:22 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05e21a54caae7aa460ee1af6b493cf624d3d2d3db27e0a89c0282cda43f910e0`  
		Last Modified: Tue, 08 Dec 2026 18:01:22 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:43d6c8776ba48d0f5d040676115e9141a061b44e011f5139ffdf38c68f2c3b99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3706694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942636173afb86b60d80e672f46758ed7bbba8fbf85bfbb9472f0189d83c452a`

```dockerfile
```

-	Layers:
	-	`sha256:42639d5d37a6227f77d3a3c34ebdc155404917917c55ff11db44c4a6e73ae2a6`  
		Last Modified: Tue, 08 Dec 2026 18:01:22 GMT  
		Size: 3.7 MB (3686286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f2db38568e3b93f10fc190b7a595b94d72964d612bd0bfbf14640a2856c8a4d`  
		Last Modified: Tue, 08 Dec 2026 18:01:21 GMT  
		Size: 20.4 KB (20408 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:4531a2565eb521e7a5c0f5ecd6fd0014a8a1a386c7e9f9d2412bbba1ecedc83b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134690190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32ed1bd269170016a48477c0b11060f515425fd37e50c27ead6f40bbe261fe03`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL io.openshift.expose-services=""
# Mon, 07 Dec 2026 09:38:18 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 07 Dec 2026 09:38:18 GMT
ENV container oci
# Mon, 07 Dec 2026 09:38:19 GMT
COPY dir:3fc07965746c9b2419f3eb74b67e0d89667486d98b3b5f295faf85ce1d6de2f5 in /      
# Mon, 07 Dec 2026 09:38:19 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 07 Dec 2026 09:38:19 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 09:38:20 GMT
COPY dir:89a1dfb94e4560c0405b3fe7a98f48d7e27d53d3834780732bbd0f063815398c in /usr/share/buildinfo/      
# Mon, 07 Dec 2026 09:38:20 GMT
COPY dir:89a1dfb94e4560c0405b3fe7a98f48d7e27d53d3834780732bbd0f063815398c in /root/buildinfo/      
# Mon, 07 Dec 2026 09:38:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-07T09:37:04Z" "org.opencontainers.image.revision"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "build-date"="2026-12-07T09:37:04Z" "architecture"="s390x" "vcs-ref"="c23aef049208caae8fdcbeb287ce13dd728d7f8c" "vcs-type"="git" "release"="1796634896"org.opencontainers.image.created=2026-12-07T09:37:04Z,org.opencontainers.image.revision=c23aef049208caae8fdcbeb287ce13dd728d7f8c
# Tue, 08 Dec 2026 17:55:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:55:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:55:37 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:55:37 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:55:37 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 08 Dec 2026 17:57:14 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:57:14 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:57:14 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:57:14 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:6040f7ece959d1d8a8668ea52a5e03f450a81c2bc30b4a19da08993211ceed23`  
		Last Modified: Mon, 07 Dec 2026 12:25:27 GMT  
		Size: 34.8 MB (34848705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d569a4b1474799edbd2c71aab6a689d0f2eee9952d0d0b068ae017d247a8815`  
		Last Modified: Tue, 08 Dec 2026 17:56:03 GMT  
		Size: 38.4 MB (38433076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:679cf06f75a485936b671b63ffe79ef4d5a95ae35a9fbb788350b4c98c38c852`  
		Last Modified: Tue, 08 Dec 2026 17:57:37 GMT  
		Size: 61.4 MB (61405811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f44987957f97120a29dbda7948abcb1ea6057fc4bacaa83473624a897d53de6`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f72e3585577822488391266ef6c240e4231e7a7d265ad5b228032b1d6aa339c4`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:3460ff020a40c34f56bf53673cc163b1c89738e04eca28ff910867fc3de9d6d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3707909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3da3db1f3a9439fef0c8f34f335bfa6f551498c5ddc63a5cfd415e08f9f33ee`

```dockerfile
```

-	Layers:
	-	`sha256:91e549256afcdf487e8f8744a701d4c04b45c201108c8b2729ee1f658e34205f`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 3.7 MB (3687531 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5a20598163e6739e64dfbb2e0873c922fa124c64abfa73ca75c45d56a2d4e10`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json
