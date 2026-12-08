## `eclipse-temurin:21-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:44b69ab129c11b43911a81bb02266a4b4d128311693c486cb304f6e506424e97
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

### `eclipse-temurin:21-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:9362be2df4ca3a290322992a23eb9be9224c0ee2dde970185a1fe71fccc3dccc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.3 MB (126281745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9379f80d109c9bc47f35671b65357558d3c2dd6dba6f578e991b978d778826a`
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
# Tue, 08 Dec 2026 17:57:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:57:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:57:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:57:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:57:28 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 17:57:31 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:57:31 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:57:31 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:57:31 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5e2184c49fd11fb0f91bb1ec78f46ec00e714c3308a7bc1f9916aef807826e46`  
		Last Modified: Mon, 07 Dec 2026 10:20:05 GMT  
		Size: 35.0 MB (35000960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0902051917458413693e73cf6bdcbfb6e56ed4a468f70e95a72df5736a933409`  
		Last Modified: Tue, 08 Dec 2026 17:57:47 GMT  
		Size: 38.1 MB (38052806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591bbc22b263765c55733e74bf351d06ec7db66018dac0b274cd058aabfb7c42`  
		Last Modified: Tue, 08 Dec 2026 17:57:48 GMT  
		Size: 53.2 MB (53225380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba06a753156d840590fcfcddf6978327cc17052026cb6a1fab26f6f293f3216d`  
		Last Modified: Tue, 08 Dec 2026 17:57:45 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52e4df53ecfdd69ff1a87d466f64785bdc940b46d22812437e327f70dbc0cd08`  
		Last Modified: Tue, 08 Dec 2026 17:57:46 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:66ab89e406dedea688889e2f5ca3db82b28ede7bbb93ad84f2a86a98e1647431
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3715979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dd44c9630b910e09fd3f89c95a2d0c7b2d784ec0761f37aaa612e27cc865002`

```dockerfile
```

-	Layers:
	-	`sha256:3fc654aef544b996e5ab23a22816b2ec2d63c127d892d23ccbca4aae88edb671`  
		Last Modified: Tue, 08 Dec 2026 17:57:46 GMT  
		Size: 3.7 MB (3695578 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb2e357ecfc135755098d2723d80a62a1aa22005cb1421d3a353d8ab9ab771f0`  
		Last Modified: Tue, 08 Dec 2026 17:57:46 GMT  
		Size: 20.4 KB (20401 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:73f88fc3eb126496efc6c2b250ffa2f05ea9a6c3bdb4adaffe9632f2bd73473d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123514479 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffb25caaa559ccf82b665c40a1944d705bb20f18afdfad638cbf10ff48a9e4a7`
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
# Tue, 08 Dec 2026 17:57:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:57:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:57:18 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:57:18 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:57:18 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 17:57:21 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:57:22 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:57:22 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:57:22 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e41fcb3fb570511550f83a65981cfbbf5114048bcda8cacd52f3a069f2677cf1`  
		Last Modified: Mon, 07 Dec 2026 10:20:09 GMT  
		Size: 33.1 MB (33113723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba549b5a82413dc5ecc7ac1ce37aac056661f965b4d9193a146518cf4a6bf17`  
		Last Modified: Tue, 08 Dec 2026 17:57:37 GMT  
		Size: 38.0 MB (37987889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:914414798fc32f7f9c8e0f7519d1c3af78ac4f1a1f8947580fc37b5c30a6ef57`  
		Last Modified: Tue, 08 Dec 2026 17:57:38 GMT  
		Size: 52.4 MB (52410272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ac18b998ce5359ba5de6039e85e3757da0ce6c33a284ce4faa9361176f10eba`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c744c7885532f133c05efb3c1051c468d410053d0880338a4cf7dd810bfbb719`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 2.5 KB (2467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:6482a8c5274099df2ca01808ad0d06895ca80d86511ea93c8b653bb48f875302
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3715498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:756484a8aec502c9d35b51f13e4681af155a1c65b93c49bc167ff91b591eff00`

```dockerfile
```

-	Layers:
	-	`sha256:c8cf2fe0399a4e3be2fa1347feb942aae05217393d5de8b6976575e8a49ac668`  
		Last Modified: Tue, 08 Dec 2026 17:57:36 GMT  
		Size: 3.7 MB (3694992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b4ee5f7cf182d0b9688355d2042561ffdb3998b6143e738ac7b22d8735a0528`  
		Last Modified: Tue, 08 Dec 2026 17:57:35 GMT  
		Size: 20.5 KB (20506 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:e7d340f5beecba2ff09db37f70fbfa86c106f041074e11b3589282330a7c820d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.7 MB (131686914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b8ba2b091d6b0ae5f4bad8891413652cf86abe56ed0a64bbc231285e1683a16`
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
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 17:58:38 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:58:39 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:58:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:58:39 GMT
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
	-	`sha256:8b2be2f06dd3982d5e0d6ead460f8791361092a15269249f8462883707a4b56d`  
		Last Modified: Tue, 08 Dec 2026 17:59:12 GMT  
		Size: 52.7 MB (52735335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:401b767eaa10ee727c6c15eba9cb837750d38418283788e2d767f9df1a09df80`  
		Last Modified: Tue, 08 Dec 2026 17:59:11 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe23a20ba98cbb6ec17f06c9964414d423cbe248227404f42975baed21f7a464`  
		Last Modified: Tue, 08 Dec 2026 17:59:11 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:cb6d3de498561e1d10e628b651e828fca79fd25c599ba26c4b67c5065a8777a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3703509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba1eeb2e90590a81daeed67c915e9006f58a7717659fb2abfb60dbf0f726cddf`

```dockerfile
```

-	Layers:
	-	`sha256:517b7dc626354e3990f2165361f394eabba28ecfc1a9da366a9b7f04c35e2fc6`  
		Last Modified: Tue, 08 Dec 2026 17:59:11 GMT  
		Size: 3.7 MB (3683077 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:27568d78beaa27dd8bd051d34a682475b69860bdfec32e6c194a8fef7cbd72ba`  
		Last Modified: Tue, 08 Dec 2026 17:59:11 GMT  
		Size: 20.4 KB (20432 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:a4f8dcd9f0f0254bc31e217af5d628b0cb648928b4311a039cf59e196d12dad9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.7 MB (122660173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb8ac3f0b0850bbea71d42d3128d47492a2ff4328e8fc0903e44eb6fe11bc8f5`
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
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Tue, 08 Dec 2026 17:56:24 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 08 Dec 2026 17:56:24 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:56:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:56:24 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:6040f7ece959d1d8a8668ea52a5e03f450a81c2bc30b4a19da08993211ceed23`  
		Last Modified: Mon, 07 Dec 2026 12:25:27 GMT  
		Size: 34.8 MB (34848705 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e956fbe2dfab7e61931a128478ade494c33ddfb17990d9a7f76fc61248bea03`  
		Last Modified: Tue, 08 Dec 2026 17:56:03 GMT  
		Size: 38.4 MB (38433095 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd45b75fdf5094b4fc6ba299e017e0983168dbacfb888bb422c46b42b978f8c0`  
		Last Modified: Tue, 08 Dec 2026 17:56:45 GMT  
		Size: 49.4 MB (49375774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb42f00718c9919d3f81316d57513a222763c4326c489af8834f00968308cf3e`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3480d86c1be10e5a6d2e06b4b42261e6a8e40b1812e77cca782f544e5c15dfaa`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:f70fed007157270319c52126aa14e4bb3392f398622123d048d8065b1b37516f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3704724 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55e44e20b182a5e23c04883075b27cb84d3dd4f401c0fca666a4ff6c28d5ecdf`

```dockerfile
```

-	Layers:
	-	`sha256:e2faf3a6387a60c27de5755e7bf035df355dfbdeffb51f99151d908d50f9d49e`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 3.7 MB (3684322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76c435c8ce0f555408c96b9c637461c9e27d94c3e0e7c07a2f5697257309053f`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json
