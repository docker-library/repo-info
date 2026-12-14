## `eclipse-temurin:27-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:ccaf79e659e1d62dd5d0eaa07717a0b58b2fb3ccf3c23168524dd816f8a3d7af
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
$ docker pull eclipse-temurin@sha256:48e5cd7796feee76c7dc8fba7f982edbda88ba4cb1fe59ac8532f2c44dcd6b4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136431212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c9161ff598e25952cecb4679b8dec149539e1750df6c115abf256a38c89a390`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:18:44 GMT
ENV container oci
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:7d3488795de00503d9f51bb40606c37087f3214cb49f84d4057a71c9c90dc15d in /      
# Mon, 14 Dec 2026 06:18:45 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:18:45 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:18:20Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:18:20Z" "architecture"="x86_64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:18:20Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:42:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:42:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:42:58 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:42:58 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 14 Dec 2026 21:43:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:43:26 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:43:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:43:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:b2e3d6f312f235c6d2a70b54a5e47c3cca5817f8d5d23a250650bfa2b5593407`  
		Last Modified: Mon, 14 Dec 2026 07:22:24 GMT  
		Size: 35.0 MB (35001437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea5dd1fbbeafd0bd39cdcdf7ee7a756ae5e5a4ad7947cdbe6be04242a5a6f48`  
		Last Modified: Mon, 14 Dec 2026 21:43:16 GMT  
		Size: 38.0 MB (38047391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0ce30b2ba779c0af11be618a0a9c2ddc480644b820b64544afea085b3359eef`  
		Last Modified: Mon, 14 Dec 2026 21:43:42 GMT  
		Size: 63.4 MB (63379784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa72f72bc54b07fbd18ee7c7022cbc1f707e56108e5469793fac4fbadfc7219b`  
		Last Modified: Mon, 14 Dec 2026 21:43:40 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bd4c068cc4deccb2e4e82f45de498db87af8f678faeff1ab01ecd9fd54ced7d`  
		Last Modified: Mon, 14 Dec 2026 21:43:40 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d3e2f8696374fb5a6df43e54b19f25bce465745ccbbe6645008f8dda42d8a462
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3719825 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aed8b9a5b6b97043d92de76efb000f4268a183a468b1aa1ec977fb19f17a346`

```dockerfile
```

-	Layers:
	-	`sha256:cf650aa253df76532e40382d175e502284c7197df8ae2eaee67b58932ff2f3b7`  
		Last Modified: Mon, 14 Dec 2026 21:43:40 GMT  
		Size: 3.7 MB (3699448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fca72aa6f773a6c19419dec092dde899084d56982eae6645060481d99d9d4248`  
		Last Modified: Mon, 14 Dec 2026 21:43:40 GMT  
		Size: 20.4 KB (20377 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:b5734c0b0ab545ea1a23ff674ae1a0adb424653534142226d9693deef18dfe9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.5 MB (133459391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a02765c9bf360f806fd5f1765303cee911fdbd59344b0a2a742ad1288fd3a12`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:21:10 GMT
ENV container oci
# Mon, 14 Dec 2026 06:21:11 GMT
COPY dir:35202a88aae820fd093a7f8151cc02c4e9fd1658524da28cb153bf1c4e2972a3 in /      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:21:12 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /root/buildinfo/      
# Mon, 14 Dec 2026 06:21:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:20:39Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:20:39Z" "architecture"="aarch64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:20:39Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:41:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:41:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:26 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:41:26 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:41:26 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 14 Dec 2026 21:42:40 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:42:40 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:42:40 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:42:40 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:a25dd8333a96e96f02c442d3280df00a2c45e833bd5f95b565d3e949255003e4`  
		Last Modified: Mon, 14 Dec 2026 07:22:27 GMT  
		Size: 33.2 MB (33166438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faee047255ed4c56a5072d273093aa886d1a8a619786c494d1065b5c776466a7`  
		Last Modified: Mon, 14 Dec 2026 21:41:53 GMT  
		Size: 38.0 MB (37969642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f012987944304c73874b000ff1f3c334800a30a60a6072a7261e55b1e8ca81c3`  
		Last Modified: Mon, 14 Dec 2026 21:42:56 GMT  
		Size: 62.3 MB (62320713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd64e742061299add953a02138f5cdc920dc3a8398da2016ae60c640332e0fbb`  
		Last Modified: Mon, 14 Dec 2026 21:42:54 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d01e6efc578b52ad63bb243062202f58544d0a92c826f8d0f6ac992c23b5925`  
		Last Modified: Mon, 14 Dec 2026 21:42:54 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:9b4ed61c2448734273e8a2171619a4cecd6e6b4e328a8cab6a996e29aeb5cdaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3719341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d27458292b044225acf5b2b2eddf228618fd1562c388e57b5c4debfff1a38c9e`

```dockerfile
```

-	Layers:
	-	`sha256:2a0cd0b6a0b8027decbac8cf1caa24eacf77d53d693f889516cab45984ee8f98`  
		Last Modified: Mon, 14 Dec 2026 21:42:54 GMT  
		Size: 3.7 MB (3698859 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1d657dcb2a11c801aa5abb31d12e1cf8a9366501bc87e3e6dd26d0b2d0e8c9a`  
		Last Modified: Mon, 14 Dec 2026 21:42:54 GMT  
		Size: 20.5 KB (20482 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:a71ac8471bde9ff89f8c79ee113e7521256283b3efbad41cfde587d9cb37deb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **140.9 MB (140886541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9216c6946002d0436df8036c6adaef17f3a9ea20dee6b7896e39990902988652`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:25:14 GMT
ENV container oci
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:3f04abb6284f546ccadb416cda7c24f741ee8b182a7d1c20ac7827d4651c9d3c in /      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:25:15 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /root/buildinfo/      
# Mon, 14 Dec 2026 06:25:16 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:21:10Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:21:10Z" "architecture"="ppc64le" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:21:10Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:43:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:43:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:43:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:43:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:28 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 14 Dec 2026 21:48:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:48:36 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:48:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:113a624e29253b5dce1e5dddf6d4c023479bf3ebff192527572aa4f4af26771c`  
		Last Modified: Mon, 14 Dec 2026 12:19:37 GMT  
		Size: 39.1 MB (39138757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:216f57e829eacf010e3daf4a064b4163fd9945c393849103cbda33bc169ed42b`  
		Last Modified: Mon, 14 Dec 2026 21:44:15 GMT  
		Size: 39.8 MB (39819517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8709e2d15e04df14c519bd9816ae8106e5c5ba353d957009ca5e65d56b2033c6`  
		Last Modified: Mon, 14 Dec 2026 21:49:08 GMT  
		Size: 61.9 MB (61925669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3dfefb54aaf02fc11d68cbe3e737655125cc4c51274e1f78c73eadf8a76d40c`  
		Last Modified: Mon, 14 Dec 2026 21:49:06 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb1c9e0644d6c86b2fbc4f5889b4de249570370d77408aa4643a092740cac3d6`  
		Last Modified: Mon, 14 Dec 2026 21:49:06 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b77b90e80c480bfd7ba20573fbd7de3d8697917d4aa065966796ebcafd6c932d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3706733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:956c90a198996b7224b118ef24cb6f1500f55bcd11f4632c53ec6c08fbb5753f`

```dockerfile
```

-	Layers:
	-	`sha256:b771de57085ae420522d73e3c47579af8261119ebd7ed139996f58d2c71dd8dc`  
		Last Modified: Mon, 14 Dec 2026 21:49:06 GMT  
		Size: 3.7 MB (3686326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04f2f835b6ab4f74d10ac8e543b33c6f6652021ad0aa898f63528f2377dc91b5`  
		Last Modified: Mon, 14 Dec 2026 21:49:06 GMT  
		Size: 20.4 KB (20407 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:04429e3db7ea4872b5982e2b4b46a0f51c0e904b84d984ae52e7276f9d6b464c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.7 MB (134677265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74212b371bc4c109261b9c597aabf11fd34860e916089641aa8236d06ab2c655`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:41:15 GMT
ENV container oci
# Mon, 14 Dec 2026 06:41:15 GMT
COPY dir:d1cfa39bfb65720b56372c3ee31fc321cf94533f3ba73533c5b6188300c2c811 in /      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:41:16 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:41:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:40:01Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:40:01Z" "architecture"="s390x" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:40:01Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:37:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:37:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:37:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:37:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:37:28 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 14 Dec 2026 21:40:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='335431b750ed364047db057a5ff6a79bc65172f760c3e28af2bedd636eafa77a';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='c96bc02045a4fffe5225aed2e6834d69351abbefc1eaebc2393fcbebf94b9eed';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='315afea73a15860c1c58e86227633cef77fb1dc547a626b646a6e6c5aa936031';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='9e15835ca3451a0089aac2c3667c009bc2743b9cb15030a14c6f5ec05f8d5aaf';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jre_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:40:26 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:40:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:40:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:f478f555ab7537e2eaa1e425e2c28c64d7cca58f6a09dc10edf9e99ad3155d59`  
		Last Modified: Mon, 14 Dec 2026 12:19:29 GMT  
		Size: 34.8 MB (34830615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43d1b4473cddca2918cd258ac54b11116ac907b7930ea6ef401213764a0de1d0`  
		Last Modified: Mon, 14 Dec 2026 21:37:49 GMT  
		Size: 38.4 MB (38438248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9331a0740f49e929c8ac174dc314dfcdae4f92fa6e938b47b4dcc20b5d7742`  
		Last Modified: Mon, 14 Dec 2026 21:40:46 GMT  
		Size: 61.4 MB (61405803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cf7e971d018d935af03b92ed1e32108ea2a48c38a3dec04605f63053b325b69`  
		Last Modified: Mon, 14 Dec 2026 21:40:45 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa31d4188451edba391563367717e24687d63c32b460083753b54be2eac29e6d`  
		Last Modified: Mon, 14 Dec 2026 21:40:45 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:0620a3aecaa402ee3f141c049aae1c608732e9d68eb0014972186f77bcf2d263
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3707949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4a62ab6baf646e3e76c5704b5c8e9d72c8bf365ae1a58b590547e7aff12f310`

```dockerfile
```

-	Layers:
	-	`sha256:cff231216cd1b931c0d7bd06914acd7934b9cf6bfe1376961f3074e5a2e6e6b2`  
		Last Modified: Mon, 14 Dec 2026 21:40:45 GMT  
		Size: 3.7 MB (3687571 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:830e56f46ab420e0929ead87e97a32ea7b16073fa37a5aefcea35900cf775368`  
		Last Modified: Mon, 14 Dec 2026 21:40:45 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json
