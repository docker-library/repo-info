## `eclipse-temurin:8u514-b01-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:631033ebae521a4a6399ee94466c1f20bd3c7137e1604a65f4695f0905d343c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:a9d1c61cbe8490fd18cbb438cc932a1f821bd87b36c3fa5e9e2e5ab00343ebd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.5 MB (115481875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb0168f249f57283264a71313e325d73ecfdd53526de6b55e9cc039e7773ab33`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:04:26 GMT
ENV container oci
# Thu, 10 Dec 2026 14:04:27 GMT
COPY dir:ab458fa7272a8e61af80de09add69cf6bc84ecd4078a2cb54850b13e0010837b in /      
# Thu, 10 Dec 2026 14:04:27 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:04:27 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:04:27 GMT
COPY dir:655ae7b17d3ac8812198d83545f1b7de6e25438837546329f04695037fddcafc in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:04:28 GMT
COPY dir:655ae7b17d3ac8812198d83545f1b7de6e25438837546329f04695037fddcafc in /root/buildinfo/      
# Thu, 10 Dec 2026 14:04:28 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:04:01Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:04:01Z" "architecture"="x86_64" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:04:01Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:29:03 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:03 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:03 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:03 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:03 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:29:07 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Fri, 11 Dec 2026 00:29:07 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:07 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:07 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:2c68a302c0fe515f22bf7e4d4c5cc9862dce15b12b76eaa8787c460e894e2462`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 35.0 MB (34994334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:713cc009a56f128e78dc1ab9ae852d9f5bb4e96e5ee9ca8413219a64799f2a89`  
		Last Modified: Fri, 11 Dec 2026 00:29:21 GMT  
		Size: 25.3 MB (25274159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4faf1376df951909aaf282580e33b95f7fe513fb251e69183071da9b1a46d3a`  
		Last Modified: Fri, 11 Dec 2026 00:29:22 GMT  
		Size: 55.2 MB (55210763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7afb51a185d56a9a3cd9e7a2687a5462677052ac5d0e9032714894e3ae997bee`  
		Last Modified: Fri, 11 Dec 2026 00:29:19 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7509716cde3c352386a37e96d3bf41778524446228786c58bfc3b5c21141457c`  
		Last Modified: Fri, 11 Dec 2026 00:29:20 GMT  
		Size: 2.5 KB (2491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ce5db668b8b7a6aa0e61cc121459c48f433005d5b9d5dde9e52de26b813e2f92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3175941 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc9f4d950b71d1a0f1488233ab1b3d4af69043c8249a505939732e5a0be16997`

```dockerfile
```

-	Layers:
	-	`sha256:6e95cfe06951ae33b68fa29c1dfda02b22ca61659e33eeb7cfefc3a9accdfc5c`  
		Last Modified: Fri, 11 Dec 2026 00:29:20 GMT  
		Size: 3.2 MB (3155904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa7939997a79b925fa79de7345dbc691e70e90c6a534b844306432ab939c9231`  
		Last Modified: Fri, 11 Dec 2026 00:29:19 GMT  
		Size: 20.0 KB (20037 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:dfcea9e7a15e410c38985450ea53733e7ca99b07d8244e8a0cc5399b9b8c7111
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.1 MB (128069050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dfdd59c97404f51486bc2e09919a28a8ec7e44cc5f09860b9586cb465637fc33`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 14:05:58 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:05:58 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:05:59 GMT
ENV container oci
# Thu, 10 Dec 2026 14:06:00 GMT
COPY dir:f6a69062686b3784d92d00aef1c5500ba52b0b0d60bd57fb6e24463ed2cfcbd4 in /      
# Thu, 10 Dec 2026 14:06:01 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:06:01 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:06:01 GMT
COPY dir:55ce3c3a7f8524a50a40b1ded2379a92669e3bee052b930d0a8ebe8ad7cab17a in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:06:02 GMT
COPY dir:55ce3c3a7f8524a50a40b1ded2379a92669e3bee052b930d0a8ebe8ad7cab17a in /root/buildinfo/      
# Thu, 10 Dec 2026 14:06:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:05:28Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:05:28Z" "architecture"="aarch64" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:05:28Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:28:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:28:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:28:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:28:24 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:28:24 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:28:28 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Fri, 11 Dec 2026 00:28:28 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:28:28 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:28 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:c2cc2fe3107620cb17274d83d52539859c2a438bf8a0791e75f2c316440f527b`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 33.1 MB (33104225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c29ccd14a8698a3d34ec93d5a858a30f6b0b15b31f54e37e3b04c2a5aa7febb5`  
		Last Modified: Fri, 11 Dec 2026 00:28:44 GMT  
		Size: 40.7 MB (40655193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4afc880df10f3845e676fb547261a28f6482e168412b04de74ec68270d3ef110`  
		Last Modified: Fri, 11 Dec 2026 00:28:45 GMT  
		Size: 54.3 MB (54307012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfc727c74deae6b80733d62e32a8538844a1f7da904ab6101adc5c218421af91`  
		Last Modified: Fri, 11 Dec 2026 00:28:42 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b79533c3aaf934dac38c759a66b6b016a673ed638698f0eac0cb64497fb0a86`  
		Last Modified: Fri, 11 Dec 2026 00:28:43 GMT  
		Size: 2.5 KB (2491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:482e8c694170fcc91d8245f5ac0777c6dab0a838889d79bc368c33f847255750
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3919468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0d0e5141293cf0af174277d0b28ed6783199a73f3fdc887d0ff89cd3c4162ce`

```dockerfile
```

-	Layers:
	-	`sha256:d40a0cc140de427e8d39ca32357d41cc181dd5ceba02c9de46e5d634227aaf82`  
		Last Modified: Fri, 11 Dec 2026 00:28:42 GMT  
		Size: 3.9 MB (3899313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ec765c2014f66cb6bce53470bed9de9cdcd50f3cc76fde32ad150a2ed3b0f7a2`  
		Last Modified: Fri, 11 Dec 2026 00:28:42 GMT  
		Size: 20.2 KB (20155 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:bc4b45ff189e282509078291c5d17a5aca0e2d92a77eb588960fe12e7970bcf7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134673083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c76f0b24118edbfd3c9274228415c908360e96056c5c8267944f56ec2fba6c5`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:07:57 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:07:57 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:07:57 GMT
ENV container oci
# Thu, 10 Dec 2026 14:07:57 GMT
COPY dir:b3fe07b3988ee2c21c834c317357250b9034601917336956900d28a11b23c9e0 in /      
# Thu, 10 Dec 2026 14:07:58 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:07:58 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:07:58 GMT
COPY dir:e601d4114e94d9cb7fe71aec17ba8219620d8a64f5cffe2b3ef652ebe23b88a4 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:07:58 GMT
COPY dir:e601d4114e94d9cb7fe71aec17ba8219620d8a64f5cffe2b3ef652ebe23b88a4 in /root/buildinfo/      
# Thu, 10 Dec 2026 14:07:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:06:52Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:06:52Z" "architecture"="ppc64le" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:06:52Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:27:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:14 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:14 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:27:22 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Fri, 11 Dec 2026 00:27:23 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:27:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:27:24 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5e557fbbe7389c41069dbd464f496b002cbed41534f396857655c6ce016eda10`  
		Last Modified: Thu, 10 Dec 2026 18:20:24 GMT  
		Size: 39.1 MB (39112772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d1475c9708836fdec94cc7941fc60c50916f545c29ea731caaf55c19ed79a`  
		Last Modified: Fri, 11 Dec 2026 00:27:56 GMT  
		Size: 42.9 MB (42850658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:332353f3a6a7efc0ff90a627ce49c60676d4e05948de4d4924041a9a4bc2c2c8`  
		Last Modified: Fri, 11 Dec 2026 00:27:57 GMT  
		Size: 52.7 MB (52707037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bbcba73c74a5ce1bcfddeaa553424075f49e06971886f8ce3665a97e6d94f71`  
		Last Modified: Fri, 11 Dec 2026 00:27:50 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37279ba334f0dfa883af6435d5d16a6472a2258fc932eb99570089447e69fc7f`  
		Last Modified: Fri, 11 Dec 2026 00:27:54 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:bb0d119debb70f5c471d016896389aba95c58a0a23665064d49a1b76d4e6f901
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3906688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6115b75ede20a08d44632c1bce9d3af8546741ed6dee4e8cad173a1a597e3e2a`

```dockerfile
```

-	Layers:
	-	`sha256:3aaba8cc07cda1c782fcb674909bc19036e75b5cf323571deb6bad002f8fc224`  
		Last Modified: Fri, 11 Dec 2026 00:27:54 GMT  
		Size: 3.9 MB (3886614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6267c28ea2b8e396cfb8d075248e184d93d62fd93e0ec7fb14450e20ee626e56`  
		Last Modified: Fri, 11 Dec 2026 00:27:54 GMT  
		Size: 20.1 KB (20074 bytes)  
		MIME: application/vnd.in-toto+json
