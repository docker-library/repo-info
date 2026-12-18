## `eclipse-temurin:25-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:fa216601b17938661cd2bfc036736021d6721a1aaae60ea0ac4546b6c51c94bf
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

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:4e0758c521f9600d972e51e591f9cc2287a02a6fce06f2cef3ecb7ec5a08dfd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.7 MB (165681266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34c9e6242cb623065e2b8bef46e824efd9ab59261bd629199b14fcca8c3ed4d1`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:46:46 GMT
ENV container oci
# Thu, 17 Dec 2026 08:46:46 GMT
COPY dir:2847b13abda71760763cfd9fb368ba6b465ee5ad5770cec2e555eb7e81e3f114 in /      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:46:47 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:46:21Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:46:21Z" "architecture"="x86_64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:46:21Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:28:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:28:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:28:02 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:28:02 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:28:02 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 18 Dec 2026 21:28:57 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:59 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:59 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f7e598e26ccad8d8dc720363bf07e36c206a75b636bd7e5f48306f35f03479cd`  
		Last Modified: Thu, 17 Dec 2026 11:42:00 GMT  
		Size: 35.0 MB (35011186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6022575162c56dfc7dc932da4009660d9a080703294c5640c3be229206215748`  
		Last Modified: Fri, 18 Dec 2026 21:28:45 GMT  
		Size: 38.1 MB (38053501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:123bc7ed7188c37906e6877343495c16c5b02491cf285a801895ab6b40022c87`  
		Last Modified: Fri, 18 Dec 2026 21:29:44 GMT  
		Size: 92.6 MB (92613979 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:401ed330f5245d894590a917df0eec428a8fdc9c76e3f0c454d3000666322435`  
		Last Modified: Fri, 18 Dec 2026 21:29:41 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1333ff93815642bd5cb6c51daeabb00f34a98be4e091e9437bfdb72a4bd0ea78`  
		Last Modified: Fri, 18 Dec 2026 21:29:41 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ea6850de2dea72ba0843daf334a9f9b57dbd412b34e54873ffb432bde6c986e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3815091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd045dd0b89ed1328ae82cfc8a99fbd6a7d03ebd4ae763277fcbda421c1d6737`

```dockerfile
```

-	Layers:
	-	`sha256:5bc072807133570175436d54f0572dd18a03e458295d3b4b0e3440bd8f4acca3`  
		Last Modified: Fri, 18 Dec 2026 21:29:42 GMT  
		Size: 3.8 MB (3793754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16e02095efb48e5eb85f52991910dd8655eaf07fe304d41851f38d6ebad1e7fc`  
		Last Modified: Fri, 18 Dec 2026 21:29:41 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:dc710be40a65a5397c2528d9d7282762ac3e6f591b983639cef1740486859126
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.7 MB (162704821 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f5d1d77585a82a4bfedeceaa6a680f135a0b9dec8d3096be196456fce976969`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:49:52 GMT
ENV container oci
# Thu, 17 Dec 2026 08:49:53 GMT
COPY dir:2e946d3cf8fc78881e6b163e86a45240079b3d1628d3b0d4729e6f94043550fd in /      
# Thu, 17 Dec 2026 08:49:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:49:53 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:49:22Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:49:22Z" "architecture"="aarch64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:49:22Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:27:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:27:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:27:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:27:57 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:27:57 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 18 Dec 2026 21:28:03 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:05 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:05 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:05 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e9decb61565f37024b545f5d50795b848df92cee11a4189e3f1338d44e136b16`  
		Last Modified: Thu, 17 Dec 2026 11:42:01 GMT  
		Size: 33.2 MB (33179479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90f26f6f27c020b2b99eed55f98cf78144d6a75c3a0f73d3b30fc5734155160c`  
		Last Modified: Fri, 18 Dec 2026 21:28:48 GMT  
		Size: 38.0 MB (37967826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3479c8094060a45b2e2a395c57a4014a84ef2d55dfdfe513a8fd97ba8712c32`  
		Last Modified: Fri, 18 Dec 2026 21:28:50 GMT  
		Size: 91.6 MB (91554918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cbac9859eb541c45a945233e5b2b48ebeeb3cc2ceafb2997758da02b92370f0`  
		Last Modified: Fri, 18 Dec 2026 21:28:47 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e81f9825fdb420dcf63ec910a4b340509f4e95fefd1651fd99ef2f38e7423991`  
		Last Modified: Fri, 18 Dec 2026 21:28:47 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:cadffe1c18626c6f29e46cf6ec61d4f6352040784652ae35b2b62db269e61f62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3814630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f6afed095cb6c069254c9c9db72b332c68cc923dcea7ea430b57ffd4ecd9508`

```dockerfile
```

-	Layers:
	-	`sha256:88aeffcd71cb8fc64e0c6fb09de77449cf7df1fe294f90ca147acbb4b3fb93ef`  
		Last Modified: Fri, 18 Dec 2026 21:28:47 GMT  
		Size: 3.8 MB (3793177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d61e3c6dad5efd657ab22b06fa3624b6627204980bc8b7aa9e02774ab8cf4010`  
		Last Modified: Fri, 18 Dec 2026 21:28:47 GMT  
		Size: 21.5 KB (21453 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:dea0c9867f0a45f602465a21e74cccaa7b23c7c185301219ddd76c71f8c62035
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.1 MB (169084967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:673a5f0970fb3606ce8f944e30a1e49200467b26a7d9c94c951192345fb981bc`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 09:02:15 GMT
ENV container oci
# Thu, 17 Dec 2026 09:02:19 GMT
COPY dir:fb52d1e8871fb639490fb7bbe1467812eda7b0b2e75f01e4fa9db84e625dbe3a in /      
# Thu, 17 Dec 2026 09:02:20 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 09:02:20 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 09:02:22 GMT
COPY dir:4ec1d4853825253f7c3cf315faee120cb8515692ee9f21fe73ba69c702efd49b in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 09:02:23 GMT
COPY dir:4ec1d4853825253f7c3cf315faee120cb8515692ee9f21fe73ba69c702efd49b in /root/buildinfo/      
# Thu, 17 Dec 2026 09:02:24 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T09:00:32Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T09:00:32Z" "architecture"="ppc64le" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T09:00:32Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:25:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:25:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:25:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:25:52 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:25:52 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 18 Dec 2026 21:40:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:40:12 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:40:13 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:40:13 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:40:13 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:967e83f8ea369bfe7d9ad2bb241d83a5536a622e23948610dc17aac914b38f38`  
		Last Modified: Thu, 17 Dec 2026 12:26:45 GMT  
		Size: 39.1 MB (39148776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06b33837eaebfe7158333234babea1ccd1b5eea8a337c81cb7bca7d8d900a9cb`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 39.8 MB (39812123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c32217be85ca642093bc16ac35246024f67750e386872034eadaddc741f67cc`  
		Last Modified: Fri, 18 Dec 2026 21:41:45 GMT  
		Size: 90.1 MB (90121467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94d0283780b8904436b5c6ef8457253e4f07f155893810d6932974bfd129f3db`  
		Last Modified: Fri, 18 Dec 2026 21:41:43 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a557e9d22d14d2307bc368a1e5c646ce27beddab979dfe818d4abae1107a43b3`  
		Last Modified: Fri, 18 Dec 2026 21:41:43 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:f5ea1fb31209d8f531cc14b79c4625233259dc3b2825d847de57d0df31e6099e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3783410 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a0ec4c9fcde70d84012f52c5f8d552f9fa60ff95a0e2219802238369c85549a`

```dockerfile
```

-	Layers:
	-	`sha256:47a249f92f79edb058309b65ebe325839b980742203b32cc6d1408f8c641c03f`  
		Last Modified: Fri, 18 Dec 2026 21:41:43 GMT  
		Size: 3.8 MB (3762037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1b885d39ac7d41ff5b89bd1d6c1b6b7f471c09d15f230cb6f2dd046c4a7b40a`  
		Last Modified: Fri, 18 Dec 2026 21:41:43 GMT  
		Size: 21.4 KB (21373 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:3b35c4e1e43f2152123469dd8f8c68acee27d2331e502fe8582f9d24f33343f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.4 MB (161383847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d1e7b354c9967997758c537b001b540af1d550f6c5f4b99fad1b173e123bda6`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 09:00:59 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 09:00:59 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 09:00:59 GMT
ENV container oci
# Thu, 17 Dec 2026 09:00:59 GMT
COPY dir:1ac2999b2fdc4afda4b6e21432855dd84946d43a1eb76e6e532df0728b8cb88a in /      
# Thu, 17 Dec 2026 09:01:00 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 09:01:00 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 09:01:00 GMT
COPY dir:c0af4f36d9f32c4eb612391c2b725dc69c9bb54dba592688407906974cb2f2e9 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 09:01:01 GMT
COPY dir:c0af4f36d9f32c4eb612391c2b725dc69c9bb54dba592688407906974cb2f2e9 in /root/buildinfo/      
# Thu, 17 Dec 2026 09:01:01 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:59:44Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:59:44Z" "architecture"="s390x" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:59:44Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:25:42 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:25:42 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:25:42 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 18 Dec 2026 21:30:00 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:30:02 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:30:02 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:30:02 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:30:02 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:8b75360a3b0cd3dd7f4b2b699532ca7fa68fd7b5b00179f3448d8dc37e732841`  
		Last Modified: Thu, 17 Dec 2026 12:26:37 GMT  
		Size: 34.9 MB (34869700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ce4c4e305a8fc54371dc71531670bbde55097a97c84398634b705942cb0aec9`  
		Last Modified: Fri, 18 Dec 2026 21:26:55 GMT  
		Size: 38.4 MB (38437832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:529d0c111b723b1cbd6c5f7706abdde308f43b75de4e5b9c312cec81cd8a7773`  
		Last Modified: Fri, 18 Dec 2026 21:30:55 GMT  
		Size: 88.1 MB (88073717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acf73043c523dfaa1e66b50b861ad48b3cabec7bf65b58dee4d82af6bb299862`  
		Last Modified: Fri, 18 Dec 2026 21:30:53 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7bd04f0280f26bdc1a9ff6b4d103ad1cc0ffe8925c5b96a6f55d2603ce8f07a`  
		Last Modified: Fri, 18 Dec 2026 21:30:53 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:8f0e6368aee49fcdbc29a7a500408573b77aeac598726cfafae15492b2882b42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3783382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2fff7c04a619389a6e0d57bb8e8299adc0eb5851573e84546034cd559496469`

```dockerfile
```

-	Layers:
	-	`sha256:aede3add8f5005108e24d997c4e1725f1a97df2cbfc9251647b25588d5849d22`  
		Last Modified: Fri, 18 Dec 2026 21:30:53 GMT  
		Size: 3.8 MB (3762045 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6aa83b10730451bbad4b25fdd0be640cb0331675bfd83169e3ba61492ee27f1e`  
		Last Modified: Fri, 18 Dec 2026 21:30:53 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json
