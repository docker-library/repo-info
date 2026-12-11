## `eclipse-temurin:8u514-b01-jre-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:ab33289883c9131938d2a9a432bcaa3b58f8c03046ed747ee7dcc9c467a13728
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:55d45278a9ab41bd105c78bd1184629e6ef6c20c0dbc66dcc2ff65e172474404
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110644638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75380aadaf81787db35dc6a27a3c0a6a2afbb811752d0af6a3c225ac876d6bca`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:28:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:28:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:28:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:28:52 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:28:52 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:29:19 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:29:19 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:20 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:20 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1c6f6ca3da0ef6a35cc61e8b2207ca72b0fc994de5347e5f6ebb720a9211d83`  
		Last Modified: Fri, 11 Dec 2026 00:29:09 GMT  
		Size: 27.7 MB (27658661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8738a2b9a3cfd9f0308564dea430c438880e715b5528d9e29ca1e2bf4770085`  
		Last Modified: Fri, 11 Dec 2026 00:29:30 GMT  
		Size: 42.3 MB (42349949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d917061bd9a0147e31a236383b9f8febba61cc75433ff4be42fdbf161f8012`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24e492e085500a0e96a0040e1ab7ff5ec7ee892fbfb8f4413dadbc50ba15bdfa`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:1703bf9a40356a96b9707636591e424cdd604c3776ee2e58951b49afa929a16b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2441733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3a441b0c2159b89bae74cfc527f4bcb48f3a2b02a8fc9fd0f6f336744ce4a13`

```dockerfile
```

-	Layers:
	-	`sha256:c37f5b1f706631522979911e4ecca0101b4326cd579e09d6b521e7917dda8d45`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 2.4 MB (2422386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44bf4736d9e116551156f64dae1553ad24741edfee0059973698e1463ebb7916`  
		Last Modified: Fri, 11 Dec 2026 00:29:29 GMT  
		Size: 19.3 KB (19347 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:9a57c238e10612a6822cd103222147b7c8a113d5c1afeb1aa9d2cdde9cb1f29d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108135131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d46f89ec3536a4076520f5e7f499cd99aface6602291a89a67a1701d66846467`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:28:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:28:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:28:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:28:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:28:39 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:28:42 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:28:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:28:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2f7519d42fe8f650b70c9f4d0f9790c5fa4a8a8ab2ffba207fb2fc2538b6959`  
		Last Modified: Fri, 11 Dec 2026 00:28:54 GMT  
		Size: 28.1 MB (28092394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee991899e8afab99810e1f2e4fb4b7b5db89808550feb0bd32b3ac9a45980ee0`  
		Last Modified: Fri, 11 Dec 2026 00:28:54 GMT  
		Size: 41.3 MB (41332459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:942627a219c31f8683071d152fbe9db5ea1a1017301d83d3faa5097b23ddef84`  
		Last Modified: Fri, 11 Dec 2026 00:28:53 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a52a6a06e72df9377c48ec209c5fa5af1aa5fedf81ef014199fb126bd29ea1da`  
		Last Modified: Fri, 11 Dec 2026 00:28:53 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:e3c409ce891e2c58da30c8cf6c37b61f65615f1c9d65116cbde8872e32d6c8b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2440105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0da68845c6bf27b092eeef4cd0e09d6f79721c3d5be388b7a28c56e871df806f`

```dockerfile
```

-	Layers:
	-	`sha256:4d4ce6365e3b04f056810f8fce5ef18d0d2a7088c26754ae81e246caec44bef4`  
		Last Modified: Fri, 11 Dec 2026 00:28:53 GMT  
		Size: 2.4 MB (2420654 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa740dabd98f4205dfc05a88e377e63d4de3b0be0672edff52f10569f7fd9d3f`  
		Last Modified: Fri, 11 Dec 2026 00:28:53 GMT  
		Size: 19.5 KB (19451 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:4f5e137ca8124fb83420daad8e5c05fa371f28e9847f978985d8eb687c2f5ac8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.9 MB (116872608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebcf19edd0a5f0c113a97ee1ff86b4eedd355a56eca687678fe2d42576c87ffb`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:35 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:a647484c2f304208db8935b546c4eb90b7bd30800ec4623fffaacd7230a2f7b7 in /      
# Thu, 10 Dec 2026 05:55:36 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:36 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:55:05Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:55:05Z" "architecture"="ppc64le" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:55:05Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:27:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:13 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:13 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Fri, 11 Dec 2026 00:28:11 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Fri, 11 Dec 2026 00:28:11 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:28:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:28:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:cff2ee8f60d3263eae1af0e521ab17bd280a615d4296bbb31e69a08107c569ec`  
		Last Modified: Thu, 10 Dec 2026 12:16:58 GMT  
		Size: 45.0 MB (45015588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb60e0b8ae52e3eacf5cd81a87d81a7b71b3df6042ee02b363f95fc2e34a3d23`  
		Last Modified: Fri, 11 Dec 2026 00:27:52 GMT  
		Size: 30.1 MB (30078235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9d0b6f5763e8bbfde4b3125a449863df72affb55b136db36f4aad8463b25d6d`  
		Last Modified: Fri, 11 Dec 2026 00:28:35 GMT  
		Size: 41.8 MB (41776187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf68173529327838b62a707c0694c25e9bd4f17c28ba1b79cd94489dfb75fe2e`  
		Last Modified: Fri, 11 Dec 2026 00:28:34 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb5e2d333bf97a5b426e80c81262241a765ba4eb562ca49dc4b7ed1e6b0866c0`  
		Last Modified: Fri, 11 Dec 2026 00:28:34 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:14533b433b408010cefd633ee64fa59c85db5607a60ae83d78b5170c1ba7c601
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2440715 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcadd83ba60b5c3772b8f5974c917833a72e457c6ada0ee8aada4894c6c54442`

```dockerfile
```

-	Layers:
	-	`sha256:888b37038d975fb42ec68ef13209edc046d98f2843c3f2ba2c54ad67ddcf5a5a`  
		Last Modified: Fri, 11 Dec 2026 00:28:34 GMT  
		Size: 2.4 MB (2421339 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0405e368e346d9993ac6bbe914f26245f4e6e518df53ddd316bb5cb6dbf3466e`  
		Last Modified: Fri, 11 Dec 2026 00:28:34 GMT  
		Size: 19.4 KB (19376 bytes)  
		MIME: application/vnd.in-toto+json
