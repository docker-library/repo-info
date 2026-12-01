## `eclipse-temurin:8u514-b01-jdk-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:fef4ba81aee3765aed402333af592763f39f1fde7a46fd6d3cbbfa2862ef7ebd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:86ed1de2aafbb8817af56e7294c0969a63a22dd76d7391121e972a1402c91cb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123536400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65d801dc244833499c43b06e9af2ff8bbd6f44a220ea6d36937c940303af8c5b`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:39:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:39:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:39:21 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:39:21 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:39:21 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 01 Dec 2026 18:39:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:25 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:25 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:25 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f890960e46fa0566f9a6d6b8b1b8d26b65bf5051224f91106ec204c53a49a7b`  
		Last Modified: Tue, 01 Dec 2026 18:39:38 GMT  
		Size: 27.7 MB (27658173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce77b779ee0e04749108388c9c09f0c98781bcee870fd9edc24359a2a7196fb8`  
		Last Modified: Tue, 01 Dec 2026 18:39:39 GMT  
		Size: 55.2 MB (55210688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4a02cdc7590a99c9e9858674f7515c9c3793a68df3544ccb124f85fe70e73d`  
		Last Modified: Tue, 01 Dec 2026 18:39:36 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab17295272cc9f278e7bea91237ec82df785b9db813e045886027b2eae6c703`  
		Last Modified: Tue, 01 Dec 2026 18:39:36 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:626582262a8a9e2985630a60d38477c9194d1359f5bfd73b141b48e172be71d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2618202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:646809165629966837aaf69587adedc8d0d307a143f2db6430d6fb08aef47eb9`

```dockerfile
```

-	Layers:
	-	`sha256:b4b9dc20dbb6d296a3ba38a5b363657d162852b89d8ad8f0836e0db49154b894`  
		Last Modified: Tue, 01 Dec 2026 18:39:36 GMT  
		Size: 2.6 MB (2598330 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfecb5cf34dfb024ddecb3aa9307d98664e560897691ec991edb960863ab1b84`  
		Last Modified: Tue, 01 Dec 2026 18:39:36 GMT  
		Size: 19.9 KB (19872 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:fa94f85beae94e9f4a1c0277dfa145c4f19b843bcb5c3404f13542a77e57a867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.1 MB (121095430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b90b0747442fef71af128e7862952d1fce6542a43c35bb6bb16b93e244d723f9`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:36:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:48 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:48 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 01 Dec 2026 18:36:53 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 01 Dec 2026 18:36:53 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:36:53 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:36:53 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba0df458029da1765fda9e2c6ad71a04132c4050e9737f1a34ebdd90a06059c`  
		Last Modified: Tue, 01 Dec 2026 18:37:07 GMT  
		Size: 28.1 MB (28091734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8c13835004bcaf26c40c7b09a27e22e32a482cfe87c04d778465af0f825ccc4`  
		Last Modified: Tue, 01 Dec 2026 18:37:08 GMT  
		Size: 54.3 MB (54306971 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07dca332314eb451c8364f176193964ad6e8bec00a48ad9805aaaa5c22a469bf`  
		Last Modified: Tue, 01 Dec 2026 18:37:05 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fde4e2a64a341fa92d0941f7ace543eb7550830fafcedc9cac6755a59dcdf1f5`  
		Last Modified: Tue, 01 Dec 2026 18:37:06 GMT  
		Size: 2.5 KB (2491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d1e96ab508f6a343bea2ecbfefc72bd2a7c74a43630b16e5ead32ad7e9e87eee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2616607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f4e917694874afce5ed3aaf4662aae46e202d6fb1d5c7e3b373644eb62f3090`

```dockerfile
```

-	Layers:
	-	`sha256:b12ef19acd747a54ddf0b24c40efda6e75fccad00fd73f1db91d62469c951955`  
		Last Modified: Tue, 01 Dec 2026 18:37:05 GMT  
		Size: 2.6 MB (2596618 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7bd61af6005f9a7105b642c5b908538879e1abbff33d1db419200f921f9ff05`  
		Last Modified: Tue, 01 Dec 2026 18:37:05 GMT  
		Size: 20.0 KB (19989 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:5c98009dfc027f226d3f123596da766f82d342e23d773bfc0a45ea2bc25207b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.8 MB (127817511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f4fe4924609d254710e9544a687aa06f517b1985c255ba5f56056dd51a8822`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:06:22 GMT
ENV container oci
# Tue, 01 Dec 2026 05:06:23 GMT
COPY dir:6d0c272bed955351f960b5e8e0d9876a6ed65986d9cf47b3c0e11fdf780d41da in /      
# Tue, 01 Dec 2026 05:06:23 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:06:23 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:06:24 GMT
COPY dir:1a36239a89ee7da916c52ba6bd0840123378d1297fd1f89dcafb0d5182f5ee23 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:06:24 GMT
COPY dir:1a36239a89ee7da916c52ba6bd0840123378d1297fd1f89dcafb0d5182f5ee23 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:06:24 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:05:59Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:05:59Z" "architecture"="ppc64le" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:05:59Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:40:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:40:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:40:33 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:40:33 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:33 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 01 Dec 2026 18:40:50 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 01 Dec 2026 18:40:51 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:40:52 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:40:52 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:f7ce27900433ae7998635b5675d33e78539861f6f4c664156e28e65c8c7153a5`  
		Last Modified: Tue, 01 Dec 2026 06:15:23 GMT  
		Size: 45.0 MB (45024249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b921c6d08e5a1855423decdc1f82a9887bd3e70e6674f35c4b76f44c1aa27ad`  
		Last Modified: Tue, 01 Dec 2026 18:41:25 GMT  
		Size: 30.1 MB (30083619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8414eda15de196d3547a9ca0bcba7ea726bf448deca358df94d1dcb5a37d8d4`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 52.7 MB (52707025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c04f22a311e5a03a1a4768803baa269265e0b9ae9732258f92c9d44bb0141e5f`  
		Last Modified: Tue, 01 Dec 2026 18:41:02 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba60e6461759fb108e0356ca3758164ebd5a5c96db1d96f132bb1dde1d610d8`  
		Last Modified: Tue, 01 Dec 2026 18:41:24 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:92c9351c9cc34ec8171fca25a40813f7ed05e1e0097d047ffeabe9e7ab4bb9cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2615182 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b03ad16dbcce8910aa76e4a30138d4162c5926222984a1d6dc8eddf32da8d711`

```dockerfile
```

-	Layers:
	-	`sha256:0952726ebc2cadc6a359ea455a6394535ed652d42d5c99bdb05cb92cead52875`  
		Last Modified: Tue, 01 Dec 2026 18:41:23 GMT  
		Size: 2.6 MB (2595273 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d9067c1d2637ef3ebd1f02efe4bc40ea2a3a15c8703ddb38990cc95d58c3cd8`  
		Last Modified: Tue, 01 Dec 2026 18:41:22 GMT  
		Size: 19.9 KB (19909 bytes)  
		MIME: application/vnd.in-toto+json
