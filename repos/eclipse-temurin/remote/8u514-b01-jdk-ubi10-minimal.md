## `eclipse-temurin:8u514-b01-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:45a25c10bc8495ad1e3fc4742b2f40b9ed6c3dfee1cf48a139796e4399e90a9f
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
$ docker pull eclipse-temurin@sha256:8d43e61076dec9034dfdf686d07a0051659a787c055aaad08375de791ba4c35d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.3 MB (128267315 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7304184bddb663cca4d784166d92a47b6e82bbfe88765c44bf758c5071f87dc0`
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
# Tue, 08 Dec 2026 17:56:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:56:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:56:36 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:56:36 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:56:36 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 17:56:40 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 08 Dec 2026 17:56:40 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:56:40 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:56:40 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5e2184c49fd11fb0f91bb1ec78f46ec00e714c3308a7bc1f9916aef807826e46`  
		Last Modified: Mon, 07 Dec 2026 10:20:05 GMT  
		Size: 35.0 MB (35000960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bedcf830aba8ec0657abbfe019a39547992f2cebff7150b0ea16c5bc9c7f2f5b`  
		Last Modified: Tue, 08 Dec 2026 17:56:57 GMT  
		Size: 38.1 MB (38052992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2004e700ed534505f0d6f57e702241ddc0714cd79f7dcf08d4400b05427d3219`  
		Last Modified: Tue, 08 Dec 2026 17:56:57 GMT  
		Size: 55.2 MB (55210748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3edb3d16070978b1b2eb8eb9d90a09e7ca6bb1553f8b0007adb025eacbe80ac0`  
		Last Modified: Tue, 08 Dec 2026 17:56:54 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f5940c2fd9ddfc55491bb24774f1ac32915b98c3a175adcfe89e6c55aae17e0`  
		Last Modified: Tue, 08 Dec 2026 17:56:55 GMT  
		Size: 2.5 KB (2489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:9eb9a1dec9f7853d8f12923cee50998cba8f42eef5f6c9a59d3f9e7836ec4d41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3919203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f47e724df92fb4046f73350afcbcf38c3f6f43729b66591ab8cc647f0d6e97fb`

```dockerfile
```

-	Layers:
	-	`sha256:8e28765b880ee56a7f99cc78a3c4ebf81a6c09dfe63f423b4105c3282e32989c`  
		Last Modified: Tue, 08 Dec 2026 17:56:54 GMT  
		Size: 3.9 MB (3899165 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5e71e7242ca5d6b451a23fb1aaf39cc7b44b44020d13d080ea5938da1f10ec6`  
		Last Modified: Tue, 08 Dec 2026 17:56:54 GMT  
		Size: 20.0 KB (20038 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:7b161ad161f22c59352dbe685a9b4a183356dee7b15f16742bcb74461cf036ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.4 MB (125411225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24cfc57f4a67f3ce319ce608f2aedf3587edc1d80ded550f53b25ed2c843cdbf`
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
# Tue, 08 Dec 2026 17:56:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 08 Dec 2026 17:56:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 17:56:25 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 08 Dec 2026 17:56:25 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 08 Dec 2026 17:56:25 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 17:56:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 08 Dec 2026 17:56:30 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:56:30 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:56:30 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e41fcb3fb570511550f83a65981cfbbf5114048bcda8cacd52f3a069f2677cf1`  
		Last Modified: Mon, 07 Dec 2026 10:20:09 GMT  
		Size: 33.1 MB (33113723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bdd1068864eca377f916e6f8c3c01dc41309bc42a9282a9b002228d20e3a521`  
		Last Modified: Tue, 08 Dec 2026 17:56:45 GMT  
		Size: 38.0 MB (37987885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4557c1bb11107f02e0cb85690a2a0a32b3009e8f6b2c07b3b6ab536561f96f4`  
		Last Modified: Tue, 08 Dec 2026 17:56:46 GMT  
		Size: 54.3 MB (54307000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595e8c82619284244794844f321fef246f181bbc8abae14c7e2f6f25bc40b1b0`  
		Last Modified: Tue, 08 Dec 2026 17:56:43 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:594020db0e7ee39dd772ca62c5680ca8cc18fcc449782b9c68722cc58f04065b`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:3beeaf5cd85e7cf4aea81c9a697e35fecb8aed42080817b264bca6fb975f1aa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3919446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77aefb92ca69d177773182b46c3073f373f350e3c363ae9a627479fb17d605f7`

```dockerfile
```

-	Layers:
	-	`sha256:daf23696df28ae033db54522cde95f5bb7073774b1631ad399ef180b7a909c07`  
		Last Modified: Tue, 08 Dec 2026 17:56:44 GMT  
		Size: 3.9 MB (3899291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c55df99b137cfe295f3b849470e9e6c775ff345f56be7ae278c6c8f7cec5c7bd`  
		Last Modified: Tue, 08 Dec 2026 17:56:43 GMT  
		Size: 20.2 KB (20155 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:c713d1ca0364edc84d48502d3176653428802a14f007f46c694b0c1fc6abd829
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.7 MB (131658656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84696f10519665c8303d2f9ae3d83f9c53a402065d91a7e433e9b5219f2212cf`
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
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 08 Dec 2026 17:55:52 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Tue, 08 Dec 2026 17:55:53 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 08 Dec 2026 17:55:53 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 08 Dec 2026 17:55:53 GMT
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
	-	`sha256:8f543c1fd2cd76ad684b986e003c5666dd296f3dbfecbaad832d258845677863`  
		Last Modified: Tue, 08 Dec 2026 17:56:23 GMT  
		Size: 52.7 MB (52707057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:633c0418441ec224b3ca671fa3d6bc85079aba0b4d0b997c33657c1ed2e5d495`  
		Last Modified: Tue, 08 Dec 2026 17:56:20 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad7f97900ee0fcd34807d6815189247e0732ec7c6f1ee2ae6bdbcb9863bf63d6`  
		Last Modified: Tue, 08 Dec 2026 17:56:21 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:0f5c386d7ad151a998995ede622fd2e858db22dfc472f0a4de47a943198442f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3906666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d698a942fbdf9ef2a89fe11940531cdad8e1ad45ffc816802e14df13475b012`

```dockerfile
```

-	Layers:
	-	`sha256:4c7436904fdcd504dc03b248dc473e0837053f3dc1c715373b183354f614b7e2`  
		Last Modified: Tue, 08 Dec 2026 17:56:20 GMT  
		Size: 3.9 MB (3886592 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4f899fd015446f9933c2c9e15441de212d66af99cd4f42debf8878299de65b7`  
		Last Modified: Tue, 08 Dec 2026 17:56:20 GMT  
		Size: 20.1 KB (20074 bytes)  
		MIME: application/vnd.in-toto+json
