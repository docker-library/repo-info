## `eclipse-temurin:27-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:87c4ee1ed471a303dbbcb837087ddeb0d99d3d1dd9397d9d2103d3548eeeac47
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

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:4006264a44259971df8dbb5b4c163e31909b899af1b64e6215383c70d98beb2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.9 MB (153921344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d68057c566b680f42ad4e5e39033ff112d6d70183b519b5969ae14361dfb1b7`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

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
# Fri, 11 Dec 2026 00:30:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:30:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:23 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:30:23 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:23 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:31 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:2c68a302c0fe515f22bf7e4d4c5cc9862dce15b12b76eaa8787c460e894e2462`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 35.0 MB (34994334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1460d54a633fb97fe7f2bc8c4491c0477cb20d3ec96e7ac0e252f0dea3110ef1`  
		Last Modified: Fri, 11 Dec 2026 00:30:49 GMT  
		Size: 25.3 MB (25274168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:080fe9a5ee175e4a82ab3e9cbf67b6df0acfc4df292056809bd7e68091b1294f`  
		Last Modified: Fri, 11 Dec 2026 00:30:51 GMT  
		Size: 93.7 MB (93650241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f25bbfe1f425fb04bbaf9ce8932b9deb4aa31f2217d2d93c891be41b052e1cbc`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9632a6645b04ffd7f55cea81fcb9f239fab62e4ce52645cd9d42dff9f81bbeb7`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d6ae56f1eb4eb92ed3abe0bb55d126243c978089363f43e10a118038c34f6936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3020532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa3aff177ead253acb110988124f036a1cae5e32649646f7238c6a4040c17722`

```dockerfile
```

-	Layers:
	-	`sha256:d3e022e553e6240653b66f9b773a1e43d7a74b4baafd2992a812b22cc27f76f0`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 3.0 MB (2999196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ba657f39aeb3d4027e41f1308bf282a17a2e074a86cc42ebdb348a2ad12314a`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 21.3 KB (21336 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:11151e976b021a91026160da0323068aaa7a311ae6b3e9ba3a3630f4d2873f30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.4 MB (166426026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff0e244bacd99514ca980062a70089393dd2dd71ec03880816959af388086c85`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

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
# Fri, 11 Dec 2026 00:29:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:35 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:35 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:35 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:29:46 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:48 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c2cc2fe3107620cb17274d83d52539859c2a438bf8a0791e75f2c316440f527b`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 33.1 MB (33104225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bf7d45539d10fdb348b881416b4d778d8d2d154e617eaccbec881152032bf9`  
		Last Modified: Fri, 11 Dec 2026 00:30:07 GMT  
		Size: 40.7 MB (40655190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dc16e0e9700042092293e653ea33ec05e7c8d5cb5316f8ce89548e47c0b8ef`  
		Last Modified: Fri, 11 Dec 2026 00:30:08 GMT  
		Size: 92.7 MB (92664012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a52054170cca4e608a52816c5f41a61737730f865dcca8dab18974ab96f57af`  
		Last Modified: Fri, 11 Dec 2026 00:30:06 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b1791c8ef0bd731639ce902cb70a914397bf85a0db5b334220760f338648c8`  
		Last Modified: Fri, 11 Dec 2026 00:30:06 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:7ae08ef7f1c9099cf9198e4f8d12916db5ef4a302a255bb134445ea0376c9c17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3763355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42f4874a9c682b8fbce3a35c7e620282ef2297ea0c71bdffb8201085fdfa2343`

```dockerfile
```

-	Layers:
	-	`sha256:13d228e7677ec39fdd89759889444e96450aeead261d5c1cddbb0059af5bd786`  
		Last Modified: Fri, 11 Dec 2026 00:30:06 GMT  
		Size: 3.7 MB (3741902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bfc5ec332bc0930f7d3bdb48ea4a4160b1e118c7bbeed53d9371d7211170918`  
		Last Modified: Fri, 11 Dec 2026 00:30:05 GMT  
		Size: 21.5 KB (21453 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:3e340afadc4fb939365566f68c899e33d9d034af7dfe588dae7adb28fc66c926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.9 MB (173900203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b7a9f9c9e127174e8a362fcf9953608d84d39f2b66497c00314ef0c8e470c57`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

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
# Fri, 11 Dec 2026 00:35:13 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:35:19 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:35:20 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:35:20 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:35:20 GMT
CMD ["jshell"]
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
	-	`sha256:2dd76983d578c580f276d5fdf618b86ee632f7e9a810c3ec63bc87054ad52499`  
		Last Modified: Fri, 11 Dec 2026 00:35:56 GMT  
		Size: 91.9 MB (91934173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a342115c4144773aa7ab2dd2bd8ce3f9cda5b02d24a858e3db5e5e723cf68a56`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71ce7134c61981eda52d2c62268edb6fd112bc7fad67a09643e7d4ed11100f9`  
		Last Modified: Fri, 11 Dec 2026 00:35:54 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ab1f4ecd882110cd806600932e55468ca0eab84bd975bfa1b801075a2453f2f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3732759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89b5c4cb549884cb6a475b1041814f53e165f9afe2862d68def55c0a576fd666`

```dockerfile
```

-	Layers:
	-	`sha256:01a6d95abae10a4edad21f0831f1013e3101932709d2fd37b1243e4a888c40ab`  
		Last Modified: Fri, 11 Dec 2026 00:35:54 GMT  
		Size: 3.7 MB (3711386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f45fce481d25fcf3367fc458e13572d2c4fb5980045fc131b305e0e2f778816c`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 21.4 KB (21373 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:abaffa940929a325127dfd766049cbc205918b36d9489dfd1f03c9f8935b73c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.0 MB (166035339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:146cfa26ce3e21f99a63b06e0acbcf7a1d21ad8f217e830baa985940233d2e3d`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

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
# Fri, 11 Dec 2026 00:27:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:34 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:34 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:34 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:39 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:abb6f23c8f7094e3c5e3e2ffbbf68b70bc4e0f4bc5e3e27c7d40e9ca74ad0bac`  
		Last Modified: Thu, 10 Dec 2026 18:20:07 GMT  
		Size: 34.9 MB (34866537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f1f67bd07df8b93e630e48c47325970e136bc35b270fd38dfdd170fd44c6bee`  
		Last Modified: Fri, 11 Dec 2026 00:28:22 GMT  
		Size: 41.1 MB (41087566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8601f7f3570be94706b45fd4fc20eeb24ae6fcc0d89731b7ad995422253f07d6`  
		Last Modified: Fri, 11 Dec 2026 00:31:09 GMT  
		Size: 90.1 MB (90078636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96dfad91e08b182005473ddc95274fabee2ff5df087f6b7debbc1179c778215`  
		Last Modified: Fri, 11 Dec 2026 00:31:06 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fc56dbc420b5ef4c7ad966bcd921acab822b77132e5ecedeb9148a55f8c7470`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:168224ebe965280643ca562f67e697a59fe83f474570ea4c2c7941b493be51fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3732731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:970e05189ef2bfd8adc15972f5e7c502576ae33c5f7eff1157da7ffff98b8504`

```dockerfile
```

-	Layers:
	-	`sha256:668dd83a7c8ac0f20bebbc0de4fc44e0da6f008a6d97a4d2a2f3df15c3d071aa`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 3.7 MB (3711394 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2b756b8f263c469e71af56aede6d8c875421a00f622d8f3a7280f87599e1139`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json
