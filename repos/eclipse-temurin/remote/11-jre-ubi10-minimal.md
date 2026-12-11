## `eclipse-temurin:11-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:5003affa4a3a93543b24f623014724145e8a166f6368827ed855632eeb7dcb5c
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

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:fe03e2f46957fc621e9d47f7babb02a76fae36ce67cac64e2bb7c06bab19a136
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.6 MB (104642921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e914dad5f563e897d75ea70fe0fa5b7615217b01bef7294ec4c8886b3eb0a814`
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
# Fri, 11 Dec 2026 00:29:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:06 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:06 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:06 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 00:29:33 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:29:34 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:34 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:34 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:2c68a302c0fe515f22bf7e4d4c5cc9862dce15b12b76eaa8787c460e894e2462`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 35.0 MB (34994334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:409a41ea50d400dc0d69934a7b457466ebd82b50d1f2b181cd92160ab6f22607`  
		Last Modified: Fri, 11 Dec 2026 00:29:23 GMT  
		Size: 25.3 MB (25274149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8688006effc51e748f02f71fc38832f5f334aa80461a8743ba6002740d60dcca`  
		Last Modified: Fri, 11 Dec 2026 00:29:46 GMT  
		Size: 44.4 MB (44371839 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d19264130895f5fb8c7fbb2c3243af658bcae1b4da175a3eb3b69128708666a`  
		Last Modified: Fri, 11 Dec 2026 00:29:44 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b905f86134d497e33dcacacf3bff4a2505a211cee2dc388a7b8d1a648876c11d`  
		Last Modified: Fri, 11 Dec 2026 00:29:44 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:15cfdaf3d2a33702f1ed982a3e0f0ff30250f5822ee6af38b0747ac2b32b529a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2983334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0a85801efef995c718ab463fe226872d0e69412dc002b5ee709941b9982e7df`

```dockerfile
```

-	Layers:
	-	`sha256:effffd3b414e96faa817421e040706ab89f73afa9212c4bc6d4ccf1c38b548ee`  
		Last Modified: Fri, 11 Dec 2026 00:29:44 GMT  
		Size: 3.0 MB (2962933 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71ab920150b9a93c3680a73d48385c45983cefd844daba5ea635d693a83b2316`  
		Last Modified: Fri, 11 Dec 2026 00:29:44 GMT  
		Size: 20.4 KB (20401 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:c849551823391ce61f2288cba0ffa55106c23ec8e43035e0857925859ffd227c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.4 MB (116447463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b6d58a448ecd908eb382ac8813f3b55ad995c3baa85dd7c3aca26c3d783832b`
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
# Fri, 11 Dec 2026 00:28:55 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:28:55 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:28:55 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:28:55 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:28:55 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 00:28:58 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:28:58 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:28:58 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:58 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:c2cc2fe3107620cb17274d83d52539859c2a438bf8a0791e75f2c316440f527b`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 33.1 MB (33104225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62a0355c5f77443b0301a6655555364a44564bdd90987f3c83176a18d0a66a5c`  
		Last Modified: Fri, 11 Dec 2026 00:29:13 GMT  
		Size: 40.7 MB (40655162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43586d5d087725df2fac2ced3f6f91fbc6af5b1b341d3dca9b592dca32c92bce`  
		Last Modified: Fri, 11 Dec 2026 00:29:13 GMT  
		Size: 42.7 MB (42685479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6750e5fc7eb6cb8bd780f3ffc4af528203b8ba61c41334a35e66317ad5ba496`  
		Last Modified: Fri, 11 Dec 2026 00:29:09 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12aecc2deef52552c76ae0a7b61f651b963a5f857b9004163aa696f661628e57`  
		Last Modified: Fri, 11 Dec 2026 00:29:09 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:8f821d47b1b065116e44f4bb747401915f32f299d1deda543517700da0300186
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3726752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f20efb6c3ce9d4814f8b8a54fa58a1131e4dfef738b85708c89529578dc6d97e`

```dockerfile
```

-	Layers:
	-	`sha256:fc9e01d303080c7b692789c96f4d13b2e95c9922439c03c1ff4b9c44697557f2`  
		Last Modified: Fri, 11 Dec 2026 00:29:11 GMT  
		Size: 3.7 MB (3706248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81c191dab95b2cbbcabd190500dea2cf5ef0a0cdb9532257858fc5e15bbc09b2`  
		Last Modified: Fri, 11 Dec 2026 00:29:11 GMT  
		Size: 20.5 KB (20504 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:46ae2060b891ed0d54826d24cd5c69c618b9185606a8827d2b215c21150b0116
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.4 MB (121406944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9c3928a01c861f6fa6b603701c783b6dd4b9b95d4ad823b0a25a3335b917a2a`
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
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 00:29:54 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:29:55 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:55 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:55 GMT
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
	-	`sha256:db8479d65977329c6d7a6798a06dd27f0a8c18d385a04479cb83c0b6a863093a`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 39.4 MB (39440914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455824147f2cc1a7230bb630d8fbc9e6f4fc02b3ff9a895b742593d3e7520440`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:726afb31aaf330eb4ffe9a8c48daa7f23c8b2d728df2ee62c66ac89e103fba15`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b90a47f4e21d81b6606dc68b569969acf7bf87f20c87598a3502a78f3be6b2e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3714153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eaee2566b7798575a813414ddfea145c05de3b38d424107811f34dc6d8be8ee0`

```dockerfile
```

-	Layers:
	-	`sha256:c376b9ed0d111455b23b64875ffc2b78885709ec492f35da69e89cdd1e69e156`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 3.7 MB (3693721 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1bb1924b27dea3d7f41ef5c2d6f99fc221cf075f197594dcad558beb52a34b`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 20.4 KB (20432 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:15095463d40af5329ca0a9d212b5af910a9fe0b46ebf88fd67b64f0d910d9fe6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.0 MB (113963463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3709f5017d732441c5fe451dea8cabd6115e58a23b100096c1d770f84d12e4e0`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 14:14:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:14:13 GMT
ENV container oci
# Thu, 10 Dec 2026 14:14:14 GMT
COPY dir:0f32bc9d40589e309d227245147f1ae6b143755b4129499d586ffc0f824605fc in /      
# Thu, 10 Dec 2026 14:14:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:14:14 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:14:15 GMT
COPY dir:ea3e18abe429c344c33b2225685d268cdfc4dd0a7ff2fa3e36e0a95e405bea67 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:14:15 GMT
COPY dir:ea3e18abe429c344c33b2225685d268cdfc4dd0a7ff2fa3e36e0a95e405bea67 in /root/buildinfo/      
# Thu, 10 Dec 2026 14:14:15 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:13:08Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:13:08Z" "architecture"="s390x" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:13:08Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:27:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:28 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 11 Dec 2026 00:27:33 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:27:34 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:27:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:27:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:abb6f23c8f7094e3c5e3e2ffbbf68b70bc4e0f4bc5e3e27c7d40e9ca74ad0bac`  
		Last Modified: Thu, 10 Dec 2026 18:20:07 GMT  
		Size: 34.9 MB (34866537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1e70ba81c09df33e09a89ff4b137ba08c869cb15e72f49e848e05e219b928d9`  
		Last Modified: Fri, 11 Dec 2026 00:28:16 GMT  
		Size: 41.1 MB (41087373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95ca8f3b9f111b5733db208edb4fbbb31fa2ef371e7a79d3bed5966ab116796b`  
		Last Modified: Fri, 11 Dec 2026 00:28:16 GMT  
		Size: 38.0 MB (38006954 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e937213c4cbde9242ec4694e88ce10011f1861c99774c9682ba6e94cbefc8f8`  
		Last Modified: Fri, 11 Dec 2026 00:28:14 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42e7861244a852abf621985c61a4812ef45aea3598f6cd00e77126b385eb4c28`  
		Last Modified: Fri, 11 Dec 2026 00:28:16 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:595218c0597396e620f4a6c33786f93cd50c21721fd9d8bc9114663289c43984
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3715368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9388191c8fe222e54bebfd76051f0d1e350d6fb361eb9bbd0193659584ac0c7`

```dockerfile
```

-	Layers:
	-	`sha256:104af20fb7166b2e54766737835387a73c76d53ad65db640fc0fd9df3ae36f45`  
		Last Modified: Fri, 11 Dec 2026 00:28:14 GMT  
		Size: 3.7 MB (3694966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8327427a3c5996cca17b1190e8209122e6d1b54e6b90dd7240eea2895e864b0`  
		Last Modified: Fri, 11 Dec 2026 00:28:14 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json
