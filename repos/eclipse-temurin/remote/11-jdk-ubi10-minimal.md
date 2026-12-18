## `eclipse-temurin:11-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:164b08faab6a00fd9084ad1edae0277fc413b0acf0185f339228e9b278836b73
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

### `eclipse-temurin:11-jdk-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:977f4b39f7c257d9b545f21b7225100349c15c37ab31f3bcbc06e2364fc9e3a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **215.5 MB (215473888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b6b9a654b48e6e08cff01656a00e4639912405e329351500fd1c30cebd0df82`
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
# Fri, 18 Dec 2026 21:27:53 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:27:53 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:27:53 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:27:53 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:27:53 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:28:01 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:02 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:02 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:02 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:02 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:f7e598e26ccad8d8dc720363bf07e36c206a75b636bd7e5f48306f35f03479cd`  
		Last Modified: Thu, 17 Dec 2026 11:42:00 GMT  
		Size: 35.0 MB (35011186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b352cabb38a1a7faed7abab9a45a2dca4f0601e293b1c76c3af46512054ba2`  
		Last Modified: Fri, 18 Dec 2026 21:28:41 GMT  
		Size: 38.1 MB (38053446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95f0151074da19397645cf0fd8ff11a2782e746fd6ab448f61e94969847d9ffa`  
		Last Modified: Fri, 18 Dec 2026 21:28:43 GMT  
		Size: 142.4 MB (142406658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbef4a6ed9f97145af5024e56f769eb753019fa14a71b38d011b81831c7e6156`  
		Last Modified: Fri, 18 Dec 2026 21:28:39 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba3511bb8f8b11abb58a48b39c5feaeeb1c99d694b64626755d8c205376f984e`  
		Last Modified: Fri, 18 Dec 2026 21:28:40 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:6b7a27d562132599c66348b3911004b8fd4385e9eb0be4d997a5e0c53a0e9589
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3866615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d7a8619553c11efe80cfa946ab84b1b659e685ca00db7997d5eff497a606791`

```dockerfile
```

-	Layers:
	-	`sha256:f8aa765352f35ae5460067caaaeecac0540d61bee524b41d600537629b50bcce`  
		Last Modified: Fri, 18 Dec 2026 21:28:40 GMT  
		Size: 3.8 MB (3845251 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1200aeccc28297af41a2b262747a5ccc331a4bc3670caff020b0959d55f5e59b`  
		Last Modified: Fri, 18 Dec 2026 21:28:40 GMT  
		Size: 21.4 KB (21364 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:4108b25f49a8ac14ef45d37180c54bb5d9bfbac2acdc82b1a366e095650e03f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **210.3 MB (210272060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38382c2e65bfc380ec7872212a174deb683dc6ca835660803f76f0f461773c79`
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
# Fri, 18 Dec 2026 21:26:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:26:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:26:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:26:50 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:26:50 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:26:57 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:26:58 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:26:58 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e9decb61565f37024b545f5d50795b848df92cee11a4189e3f1338d44e136b16`  
		Last Modified: Thu, 17 Dec 2026 11:42:01 GMT  
		Size: 33.2 MB (33179479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f5cef5038f7359bde920c004b547bdf6794fa1dee8af8d0c36709b135932a32`  
		Last Modified: Fri, 18 Dec 2026 21:27:44 GMT  
		Size: 38.0 MB (37967610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5391bb16e5f308f8c9cbd9b24b657873b58dc6ecc58753ac89c03029659a32bf`  
		Last Modified: Fri, 18 Dec 2026 21:27:46 GMT  
		Size: 139.1 MB (139122372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e153150bd47b6256ca83313487247f6df15aa4279670fe10a8c00496517191b5`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a992e76c162410393ae5efb2aaba593aa4fcf218512fcfac1e42432abf24cae`  
		Last Modified: Fri, 18 Dec 2026 21:27:34 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ea0ff0eccc743b8121792e20aee4011e6338f97968d088e97480a170c316591a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3866773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:592f2467e96af037cc948cf0d107d1ecee521c8864bcd8228add31933c6df6d3`

```dockerfile
```

-	Layers:
	-	`sha256:3eb3d88b6e879de0040a033897a75bd172f846a5285db6ef480467dd00f646d0`  
		Last Modified: Fri, 18 Dec 2026 21:27:43 GMT  
		Size: 3.8 MB (3845295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3d6255673d2018d2e57bb96727952d8e375865434bf9941ce24f69b1c00179c`  
		Last Modified: Fri, 18 Dec 2026 21:27:42 GMT  
		Size: 21.5 KB (21478 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:08bceaa8bde83bf0f2fa8802d1db92c085d52b9bc41791d3993a871d6dfb405f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.8 MB (207778630 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c75ceb9851e27bfddc4edb95a5cbd607f925aea36dff4d7633d917ea016e433`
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
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:29:26 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:29:29 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:30 GMT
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
	-	`sha256:c9579ab78cd469c83e7c6026e5b074945e4d0c12b99fab4b74d9391b89fc4f9b`  
		Last Modified: Fri, 18 Dec 2026 21:30:44 GMT  
		Size: 128.8 MB (128815129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7fdca223e93346e53204a5327e2a2acb7fcfb57f9f8afdb9c9b61cddf965ca6`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65c5a6c1718e450f28338f6c58c4c2b6fcf491a9a3394dc6f4b0cb7db0a8a8fb`  
		Last Modified: Fri, 18 Dec 2026 21:30:41 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:0b6e2a843b03f70af9d016670fe0e85dd51d65e01fdc59d6ea51854f45ecbbf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3851621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:542b2ec2b33e502f8baa5ef76539a2dbb52b9687cfdff83d97cd3424e947529b`

```dockerfile
```

-	Layers:
	-	`sha256:e2d3867461c62e70a13cf4440789f9e3eda24ffbd47989573bbe133af479bd76`  
		Last Modified: Fri, 18 Dec 2026 21:30:41 GMT  
		Size: 3.8 MB (3830222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:162ef3a0d5a755ef1bb1ea0cd4e7cd74d67b5de78cec5575b0231e73765bda94`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 21.4 KB (21399 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:2bbe985c2d17f94a84a69fedb280c31e2b2d7090b8a2f71fdf53651bc5479af4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.8 MB (195770359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bba1dc042518d22511f2821b2a5f738dc5969a628ebd5fd5625d73f13d3b108`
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
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:25:46 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:25:48 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:25:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:25:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:25:48 GMT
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
	-	`sha256:e7325b67eeec544214b6c9a3bfe89e810332a7e913aa2ae0a6f40b6d7ec884bd`  
		Last Modified: Fri, 18 Dec 2026 21:26:57 GMT  
		Size: 122.5 MB (122460227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:528a6819b59e24b495adf528e202256b952e358d7fc88069efbbe46961edf0fb`  
		Last Modified: Fri, 18 Dec 2026 21:26:53 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de5f2cd0415826c65762a383e0b408ad5bf411f75e937dbf1585da936becd98d`  
		Last Modified: Fri, 18 Dec 2026 21:26:55 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c9997afb8c2281c1c7834d6742d8a43c5b449533fd43ecbe3b84bc963a160d15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3850963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1d5ffaf4df11c4e6eb9fd7a45124cf9ec5e427a617674d2904e1fa07750746a`

```dockerfile
```

-	Layers:
	-	`sha256:9ebafec876c7d322f1048f6e856fc1e4b9e1de9b7ac7dff240df0435b0177fbb`  
		Last Modified: Fri, 18 Dec 2026 21:26:54 GMT  
		Size: 3.8 MB (3829599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2bfdbe3bd7540e814a654b785ac03276bf2c3b98fc8589daf04b26086fb08a1f`  
		Last Modified: Fri, 18 Dec 2026 21:26:53 GMT  
		Size: 21.4 KB (21364 bytes)  
		MIME: application/vnd.in-toto+json
