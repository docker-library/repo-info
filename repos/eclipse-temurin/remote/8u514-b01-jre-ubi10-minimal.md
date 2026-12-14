## `eclipse-temurin:8u514-b01-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:18e45fd67d8d3873323c6de7790aab959f474195506458cb7f8ee635457fd866
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:f88af17d1385dd3d84c026bd96f5aeba735544f3029b065a514176aae4151164
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.4 MB (115401416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87ed8f2f77bf1b5b8d48055844c5b16ab7ba9eda38b5af3cab3371a6ae9b6b1a`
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
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 14 Dec 2026 21:43:01 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:43:01 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:43:01 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:43:01 GMT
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
	-	`sha256:4ef1d4a969e1b105d228c948f245aed6184c24bae5ebaea5edd15f3cef90f2b3`  
		Last Modified: Mon, 14 Dec 2026 21:43:16 GMT  
		Size: 42.3 MB (42349990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f98ee1005e7fd0732445317a6d0e731626180bd813a541a4a4f73637e10a0e40`  
		Last Modified: Mon, 14 Dec 2026 21:43:13 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b12472737d9df6441bb9e72bf8b95feb3d06d2710ee88fad487bd626680c87`  
		Last Modified: Mon, 14 Dec 2026 21:43:13 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:317e10f631410259699c594e67cf53bd31e40c907a8caeb6e07e26fbcca51a56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3742728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e0696b9285c1d1bc3c706145e85200a4749c734f0c4fec7b406a6f3f02eda11`

```dockerfile
```

-	Layers:
	-	`sha256:b2ce72f7aa1965abdd114b51e491bc4c3f7767bbce186288fead097a17d6883d`  
		Last Modified: Mon, 14 Dec 2026 21:43:14 GMT  
		Size: 3.7 MB (3723217 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a54023485c736a99d7fa31f3776d9e4c80560de4b2b9f22089ce4d8e7774f84`  
		Last Modified: Mon, 14 Dec 2026 21:43:13 GMT  
		Size: 19.5 KB (19511 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:d3492b75e0e5e2d1671b7ae669ad254d09ea62d5be73c57e7cad8a0a8bdfc6c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.5 MB (112471157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d2cf93951d9dad8c017c1b42a950c5b0656e56c67a0f2310f5beaa938008a23`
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
# Mon, 14 Dec 2026 21:40:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:40:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:40:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:40:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:40:39 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 14 Dec 2026 21:40:43 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:40:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:a25dd8333a96e96f02c442d3280df00a2c45e833bd5f95b565d3e949255003e4`  
		Last Modified: Mon, 14 Dec 2026 07:22:27 GMT  
		Size: 33.2 MB (33166438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd47c035e0da90ac07279c72b43cd2139a3b01a2297248d2fa799bd8da67b39`  
		Last Modified: Mon, 14 Dec 2026 21:40:58 GMT  
		Size: 38.0 MB (37969611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d188e85f61ada2d90ccf12213ed232a9c5f3c19e0b48c47aa7548b4f55edbb`  
		Last Modified: Mon, 14 Dec 2026 21:40:58 GMT  
		Size: 41.3 MB (41332511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05f9cd9f48da586207fb205ddbda3b72c57847c1556f3dfefbc7935f1661cf7f`  
		Last Modified: Mon, 14 Dec 2026 21:40:55 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1391ddc7df92e127cccf4d949bf0924608607a34e154b499262cec386fdf0ed8`  
		Last Modified: Mon, 14 Dec 2026 21:40:56 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:24f0d5909fb839151f698edd3649b3ff0d3a49d4ac52146d1fd05d9fd4678746
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3742938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:981907f7f8919f667946f7cc4d2e9b9a23bfd392948bf5c628c344cbd0d84a19`

```dockerfile
```

-	Layers:
	-	`sha256:eea1dc101e19c60bb2ef7c25ffcbe4e3297d8bfa7b842253e8a6a4c230462ad0`  
		Last Modified: Mon, 14 Dec 2026 21:40:55 GMT  
		Size: 3.7 MB (3723323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8ce2bb90f8b8eca2c44d32d6908b395432fa694dbfc14e403f8c563d8771c9b`  
		Last Modified: Mon, 14 Dec 2026 21:40:55 GMT  
		Size: 19.6 KB (19615 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:20d76fe254a174e39b545638270eb8240393d89a26b01f1dcf31655982c7a5c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120737108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ea8410269490bed38c76f8420032ec809952f37066afb0491d8bc1f4bfe26f3`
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
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 14 Dec 2026 21:44:02 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 14 Dec 2026 21:44:03 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:44:04 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:44:04 GMT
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
	-	`sha256:558cce8878ea16f5a135be85056cf38c20ef4d914b03339ff415825ec554b42c`  
		Last Modified: Mon, 14 Dec 2026 21:44:30 GMT  
		Size: 41.8 MB (41776235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd9a887aa7098732a3c58291e4b5df826e5be50130701451d702568c37ba8606`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:625301425ecbc85763135a3be2acc8ced01ce6a7ae0792fb873fe8a88f3169a4`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:3f93ee0c1480d6e5799c75fab75b83e77ca10c180ec8dea41e7e5988636d21d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3732195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58564eebd3d002e5902f946bf5f864b27ec6cb4e9fb1c47fa32ff7bd5ec1d734`

```dockerfile
```

-	Layers:
	-	`sha256:01c99d8653a807cc2e96c93e1a4e27303862fc733e9d15354507fae2bcfbe685`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 3.7 MB (3712654 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0228e88a6a6b99bddd3378ce4de4b7f94a55ca99b2dbdb8084977df683c1fcb5`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 19.5 KB (19541 bytes)  
		MIME: application/vnd.in-toto+json
