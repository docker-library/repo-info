## `eclipse-temurin:27-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:ef697bd564d3ff0d8eedbcb50fe6437b625bae43844a329cf965aaec6a789a3f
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
$ docker pull eclipse-temurin@sha256:87b827e0d40deb0bf5c4291d20f3abd296d20f92896a1d3c9f6563db21b76134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.7 MB (123650812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ac3ee4524c440f462e7acc6665777ad888df4460313c334a902b870cf7320d1`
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
# Fri, 11 Dec 2026 00:29:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:58 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:58 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:28 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:30:29 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:2c68a302c0fe515f22bf7e4d4c5cc9862dce15b12b76eaa8787c460e894e2462`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 35.0 MB (34994334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded1cfad9b8a060408a18760bc6fad9652b530f4eca48dd921a64b4bbcad6a11`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 25.3 MB (25274142 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0cccbb7f942e5c9a786f142cca520e8cfa0fc9163099932232a501cb6d554bf`  
		Last Modified: Fri, 11 Dec 2026 00:30:44 GMT  
		Size: 63.4 MB (63379738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fe9b0c17ac354e5530ecfb716c20522e750e4b0a8e92a8838a5fe19287f45e`  
		Last Modified: Fri, 11 Dec 2026 00:30:42 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e1199c87360f4f2bc87ed367b666003341d11ff57b704d2e830410f7c47c6dd`  
		Last Modified: Fri, 11 Dec 2026 00:30:42 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:96d53dfb04a3f3dc359f34feaa4deac564e7ce2ff834a4c4f017e9a9e9b20650
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2976525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22ef1f975a153e0f6cd28f764018f3574bc75de605f57b0eb8478bf7cb7610f8`

```dockerfile
```

-	Layers:
	-	`sha256:e64e7a5afcf07b3205bbdfad2685140669364874e2376cf455f4838cfabcf521`  
		Last Modified: Fri, 11 Dec 2026 00:30:42 GMT  
		Size: 3.0 MB (2956147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e42ed65941b3597752b42ef523b2fc941a80b675f5b6887487adc8614799e9c`  
		Last Modified: Fri, 11 Dec 2026 00:30:42 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:d76d973b924ae007558575de9ee1be5a4e5fa7d03fded8e371ff8ab7788fffa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.1 MB (136082734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eeb011e8eb5efd61d47fe5e42f9273b7c291d26b12e9fc12eb7dd806c64686cb`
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
# Fri, 11 Dec 2026 00:29:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:39 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:29:44 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:29:44 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:44 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:44 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:c2cc2fe3107620cb17274d83d52539859c2a438bf8a0791e75f2c316440f527b`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 33.1 MB (33104225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2575a0a33f2d6c7ea0cc24e347bf871b2c5909aebdf1b54edb6c00bb438aefb9`  
		Last Modified: Fri, 11 Dec 2026 00:30:02 GMT  
		Size: 40.7 MB (40655192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d77e23791da3a7156f5f1dbdea2ebc60b323b11a5334fb0af9cb8417c907337`  
		Last Modified: Fri, 11 Dec 2026 00:30:03 GMT  
		Size: 62.3 MB (62320717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0527dacd8152881942eb913fb2bab3a5fab4c7506e9255771fff224ec5ba8ae4`  
		Last Modified: Fri, 11 Dec 2026 00:30:00 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd5bab96126f9fe0ad85abee269b557ed8af73e3bf965793da96752febeb1936`  
		Last Modified: Fri, 11 Dec 2026 00:30:00 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ba518a258e48019d492d9087e8ee0b33803014375dc93c2a0497acda6f76e251
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3719323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:760a755ab6b976c771fcb5cb9d928dac082903339172bcd90e7f0c01e1ac58f5`

```dockerfile
```

-	Layers:
	-	`sha256:746a8fe82df68bf08aa9bf8c2a74aa21180ad7fe47d0fcbb256ab59478c3cfee`  
		Last Modified: Fri, 11 Dec 2026 00:30:00 GMT  
		Size: 3.7 MB (3698841 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f330f162b22b18b971ee11c780fd31adf2e8622183f8b3c9887678ee8f4000ae`  
		Last Modified: Fri, 11 Dec 2026 00:30:00 GMT  
		Size: 20.5 KB (20482 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:4c30d9b2ac71707de0b6bfb691fee82330ccac1f2204af2c8d0ad5850c87915d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.9 MB (143891693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76ede7467be00b89e7aa490cef146d67e84a23d28ec153ace793afcb9bc3de10`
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
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:35:23 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:35:23 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:35:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:35:24 GMT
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
	-	`sha256:b41633ec6e5cb57139cbc77113d0c2e0dd46d8f8e9d3450415a34980d8653567`  
		Last Modified: Fri, 11 Dec 2026 00:35:55 GMT  
		Size: 61.9 MB (61925667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd199b6198b1090422f5fef669ad6aeb6f27d38853ec763d9f9103f6e4663b7c`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3a9c18cf32aab6710961eea1f277cea93471bb9f2d72c5fe81a985f22b563f`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:7e739a7ee0039db078227e19f9b4452d6e57d8d03c1f294970db6e4697086435
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3706715 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:680b5ff7d3448b966fee77b0654efb83fb0f2c93257f93d1ec74d4be440eec0a`

```dockerfile
```

-	Layers:
	-	`sha256:7636affaeecea9b1eb61f52a08702f93f34ec6bd89a3fe1d66ae8a275881253c`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 3.7 MB (3686308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83a543e42011964501ea62df370f94723b36caef5803bf83e0acf747bfd01c61`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 20.4 KB (20407 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:26c879a623d10446a022f513eb19b4e3194305fdf7f88c03433aef39e8c267e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.4 MB (137362297 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1749333382862f6cfce3f651491849490dbe323eaa28b3e40354c5c329b387b`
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
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:44 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:45 GMT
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
	-	`sha256:ba0a0043c072bf6ee37c2dbedbb2dbc5963498b21273cd65349562459aabe505`  
		Last Modified: Fri, 11 Dec 2026 00:31:11 GMT  
		Size: 61.4 MB (61405790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a53cfe5e0c0964dabef142d80dd6b2ecfe888b0f7c42408402c667d9784e2bc`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b6773d8d2e8041a367519e3ccb76486bddb13f748e9487db5269e72b572ba21`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:992a110bf1b2c42f0cdfa95341bfc518614981e20b13bdc7708a965de5e67492
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3707931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5af66044e1a66efa1a94cd521f7f1019b916103db6e1a37bca384109d85307ca`

```dockerfile
```

-	Layers:
	-	`sha256:a6910ca50d4f042b17447110edb74324a902ca535a214a9214bc415f6ebd897b`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 3.7 MB (3687553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb9adc290b75f7231d1f43d2e5de8ebda3405f04b01aae0fb29d17d051fd6f7d`  
		Last Modified: Fri, 11 Dec 2026 00:31:10 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json
