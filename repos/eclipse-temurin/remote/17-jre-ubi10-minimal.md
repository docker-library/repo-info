## `eclipse-temurin:17-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:2da0198d1ab078355b0fbda26e6d825d1a3fa21d387a068f7b2e68bb528e3def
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

### `eclipse-temurin:17-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:f98fc3bff408806f0aea326de69041c29c44e4b6ce840da7f7d362cfa0ac5658
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.6 MB (120608451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebfdd0c2e97779c4b20860e93e61ada1fd6860231268eb77b3707ea3929059f8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:51:20 GMT
ENV container oci
# Tue, 01 Dec 2026 21:51:21 GMT
COPY dir:bc41c94934bdd8f07952d4625d58cb57ccdfe4bb55837975d04734f404bea215 in /      
# Tue, 01 Dec 2026 21:51:21 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:51:21 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:50:59Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:50:59Z" "architecture"="x86_64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:50:59Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:55:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:55:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:55:19 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:55:19 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:55:19 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 19:57:04 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:57:04 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:57:04 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:57:04 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:9c13e916709c57f1c3ce268f6b3b5c08e68568486efa51249873955d6bfbb47e`  
		Last Modified: Tue, 01 Dec 2026 23:16:38 GMT  
		Size: 34.9 MB (34944513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a6f60884dee1fc9824142f194fcbc37d8297f721fc820ea7aa39fa8fc7e134d`  
		Last Modified: Wed, 02 Dec 2026 19:55:38 GMT  
		Size: 38.0 MB (38037137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f84e073875b399a6be8086956a20d2e2cbd33f76af241cf1df9422e646341d94`  
		Last Modified: Wed, 02 Dec 2026 19:57:18 GMT  
		Size: 47.6 MB (47624205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89512e7b194946b3b3bebbde6d85fad778dfe55b2c8ba5f97db348939f8bf01b`  
		Last Modified: Wed, 02 Dec 2026 19:57:16 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c87f0fd57369764bae441ecf1d038dbeb48f2b7704d25518de8180ddb92d8c98`  
		Last Modified: Wed, 02 Dec 2026 19:57:16 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:17-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:735fbbda1b0fe20615825d8c2271731dc4817ca15964d6628fd4374e7b8e2f99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3714716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85bc5b28518b72d89afd68a3df2019b1bb11efead53e8699412e2c298492da53`

```dockerfile
```

-	Layers:
	-	`sha256:ac004756d808a3d102cb248b32d937adea325b0e9e93649f851bb4f5ae57f73a`  
		Last Modified: Wed, 02 Dec 2026 19:57:16 GMT  
		Size: 3.7 MB (3694314 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:332cdf8fad8ca23289dc8ccc99ba8be5805b023dfb8443a4c6ee538b77b56444`  
		Last Modified: Wed, 02 Dec 2026 19:57:16 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:17-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:6cfff1ae4ad067ddad58ac2b3a09da437def7f8d2089ca573c193d0d5514d172
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.2 MB (118241659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84c2e9c569de0a5581b66a49d0dbbc93d32151f094a53618914902a1d71c3474`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:54:03 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:54:04 GMT
ENV container oci
# Tue, 01 Dec 2026 21:54:05 GMT
COPY dir:5c9ebe77b96621f6c0cc6168f476be13d486b70d1dcd9eba590240ce72374d5f in /      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:54:06 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:54:07 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:36Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:36Z" "architecture"="aarch64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:36Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:54:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:59 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:59 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:59 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 19:55:02 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:55:02 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:55:02 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:02 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:b9841cef3ad91213ed1509f63da3d56af683d1c66e48267f279d280ebb627185`  
		Last Modified: Tue, 01 Dec 2026 23:16:44 GMT  
		Size: 33.1 MB (33123955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96951af4cebc16c7dd9f6d3721961ca2a8357d3aa6fa202a9d177a83e011e503`  
		Last Modified: Wed, 02 Dec 2026 19:55:17 GMT  
		Size: 38.0 MB (37973801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf843e4945c798b76129131961c3e3d0b64663654a33e320263e7c0e8dbeadb2`  
		Last Modified: Wed, 02 Dec 2026 19:55:17 GMT  
		Size: 47.1 MB (47141306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a67965ebbce560188ad05257a5d00ca3fd5ca7558bf3f3057e71c7b8641cfdf`  
		Last Modified: Wed, 02 Dec 2026 19:55:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e3706d01025e9b95fdbda5ea85dc344e29a976d121b9e94c59820b89604e5b`  
		Last Modified: Wed, 02 Dec 2026 19:55:15 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:17-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:458a57692c68dff305eb54bf8fb818400e8da6d94ff4060110b959cdf68cd44c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3714232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7847dd7ace8b77c178b79ded13522a8d5e93522461634040a2a97d39c35749b0`

```dockerfile
```

-	Layers:
	-	`sha256:fd18ffd5284b1b61b4c7fd0260a877a3c59de3c29ec48c5ea149fdaf781a2d2a`  
		Last Modified: Wed, 02 Dec 2026 19:55:15 GMT  
		Size: 3.7 MB (3693728 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:208941f6c6b9b95b1455b807bae3fb0cf897da46f1b938387f75f9575b59ee0f`  
		Last Modified: Wed, 02 Dec 2026 19:55:15 GMT  
		Size: 20.5 KB (20504 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:17-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:87e32bc8c78e066863fba1bda74bd435dd91cea26046d4afc4d6d896ac6c4a5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.0 MB (125952220 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13a81159df853473287e88e8d043aa50b77acc65f08d136b508bdc57798303b5`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:53:49 GMT
ENV container oci
# Tue, 01 Dec 2026 21:53:49 GMT
COPY dir:3d169610ce6051919892d1121cd4ee52e800fa36a72f41fed23eda566324771b in /      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:53:50 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /root/buildinfo/      
# Tue, 01 Dec 2026 21:53:51 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:20Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:20Z" "architecture"="ppc64le" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:20Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:53:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:53:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:53:01 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:53:01 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:53:01 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 19:58:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:58:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:58:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:58:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:38e5b6a9d77e9897425be0b851cfd9a2e8e6fa5ccb52239472a1d9eefbeb8335`  
		Last Modified: Wed, 02 Dec 2026 00:22:21 GMT  
		Size: 39.1 MB (39132393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8a21adb36df8e01dac2e8ad633a7b507e403742e0fe41f2062579d4efd71e10`  
		Last Modified: Wed, 02 Dec 2026 19:53:53 GMT  
		Size: 39.8 MB (39817318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21c16fc0eb12bdb21fe84331321325188cc0616fece899b8ecb2a20731eda6a9`  
		Last Modified: Wed, 02 Dec 2026 19:58:40 GMT  
		Size: 47.0 MB (46999913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27092ce8101f4a84b1fe7dbbc309edea6aa3f5339734d6efe74dba3f5795843e`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bcfa9b3ab3e436af4fc21f94c3451aba57d61ab64b91080d92c4e12bd43526c`  
		Last Modified: Wed, 02 Dec 2026 19:58:36 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:17-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:04952a66f97ff38141d59e37a922270dd97e4a242bf5a3c5dbc3abadfa00402d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3702245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59846707c6132196a5e1fa785121ad809a0780a455bd85ddfa88981e75ccb9fb`

```dockerfile
```

-	Layers:
	-	`sha256:ae57df69dfd4e6fe98b4e0a2acbd1393a4727918f09872098d68a75cc11dbc36`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 3.7 MB (3681813 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0a7d01b17c2bc5e2112b1d3bef1d2290af22d3927377e313c788d61d8b69dab`  
		Last Modified: Wed, 02 Dec 2026 19:58:38 GMT  
		Size: 20.4 KB (20432 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:17-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:e495938f5f662b9b44f5affbfcd3a10ba06312622cdfedb24d69b837b665855b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.5 MB (117543636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66c319f38e84a0f3ffecfffc4fc527360a7b7d1391d862f20aad4bbe99fe3764`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 22:09:11 GMT
ENV container oci
# Tue, 01 Dec 2026 22:09:12 GMT
COPY dir:6a52084bfc1e4bb85737fddab44b6247a58524ad4c16afac34c4354c90b1c3b5 in /      
# Tue, 01 Dec 2026 22:09:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 22:09:12 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /root/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T22:07:57Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T22:07:57Z" "architecture"="s390x" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T22:07:57Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:52:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:49 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:49 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:49 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 19:54:03 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='ed968eb2cde06ba38c3d957956cab7faced9181aaeebed4904f89e2e6efa8d11';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='4a1705a614ee9a321777eeed02a33e92e36a85694693a7522f461c8dbbbe45cd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='77bf9f135bc14491da6abbc7f0da1ca196e18570dfdcb7ff8cfff8822689438f';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='5a092a0bc21de4c3d855480edd7945be9cfe157b38cdb84dac280511893bb009';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jre_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:54:04 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:54:04 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:54:04 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:f972bb9772590e5e6971ac90d8eae526e9fa9ea316842c5826251856145bede9`  
		Last Modified: Wed, 02 Dec 2026 00:22:13 GMT  
		Size: 34.9 MB (34863688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:646d8fe6c7fa928e1589ed9b80000802579c429d10b5020a80c8c94004ae8f1d`  
		Last Modified: Wed, 02 Dec 2026 19:53:36 GMT  
		Size: 38.4 MB (38436410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea2daf69eaaa749ef11f3d52c7a3f5dd588bfef7e343af70eb4b613d1bf68ff5`  
		Last Modified: Wed, 02 Dec 2026 19:54:29 GMT  
		Size: 44.2 MB (44240943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfcdf9718b274fe12dd53e72a456dca3458d0624cdcda708dd80946f25bc71c5`  
		Last Modified: Wed, 02 Dec 2026 19:54:27 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf38fa3fe5161bd0ad8392bc91b5ad62cd5855deb8af654c4627c97b62c68d9`  
		Last Modified: Wed, 02 Dec 2026 19:54:27 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:17-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:877cb0d0b0d320381e39932f970bb0651c716ad7081eece3de96abab931f9f3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3703460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65605859e75bc9690c4b3ae8904e5a9987f44e44626fb36beeb215f47bafdc9d`

```dockerfile
```

-	Layers:
	-	`sha256:9a7ffa9b10f92d708a9fd72b6db3858dae3b54942e14df34bf918e860efc5955`  
		Last Modified: Wed, 02 Dec 2026 19:54:28 GMT  
		Size: 3.7 MB (3683058 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d33c65153a7e9a0a45d07794ad2488ebfe830b88dfb3e7d99b2eb0feba96cbdd`  
		Last Modified: Wed, 02 Dec 2026 19:54:27 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json
