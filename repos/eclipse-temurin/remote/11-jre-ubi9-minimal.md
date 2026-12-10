## `eclipse-temurin:11-jre-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:dd47ee54fff0334981c1c0b6bf44fd1dc3cefc2c38c292f9ad3c773dc1264208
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

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:05af5735eeea9a95d53fc33b8a7935d5f3abdb1acb8809f0878f97d6524512ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.9 MB (115909812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dda95982dbb3630d44043940cc09d06e51dad1eaa077ba075bbcd985ac2cad4f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:36 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:36 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:36 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Thu, 10 Dec 2026 00:25:38 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Thu, 10 Dec 2026 00:25:38 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:25:38 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:38 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25442e96e0bfefb25c8637b8e4d80c07bc1b949fc6b84e4a9284faf4e57fd6b2`  
		Last Modified: Thu, 10 Dec 2026 00:25:51 GMT  
		Size: 30.9 MB (30885878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b1ef9f4e80e1f1a930fb3bdca3751baa38bc726ec9799ccd554433f7a9c89b0`  
		Last Modified: Thu, 10 Dec 2026 00:25:52 GMT  
		Size: 44.4 MB (44371806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f1af62ffb85fc82eb944f6b0928267f479433051c43434df6947c3a1a14db13`  
		Last Modified: Thu, 10 Dec 2026 00:25:50 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d447f1eeae5b1ff12aafb57e089b031a0cff72fd1d50fe6d18b45a52273f989`  
		Last Modified: Thu, 10 Dec 2026 00:25:50 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c1d8f8ec9b21f5519301a29ebc5e0ceb3e2b26079ed00c2f1c13ac2f8d81f23b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2425631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508df4491de026f3cddae05e58e8ccab715b446bc60ef0d47c0d4283154a14d4`

```dockerfile
```

-	Layers:
	-	`sha256:48485d2e04393a707ad3d67ce7679542b4f19d0f282016341955be4ebf3bbdf9`  
		Last Modified: Thu, 10 Dec 2026 00:25:50 GMT  
		Size: 2.4 MB (2405397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5e234b65e1c12405cf0792f13414cb47a6d62fa6f44e39fdd349fe6376312cd`  
		Last Modified: Thu, 10 Dec 2026 00:25:50 GMT  
		Size: 20.2 KB (20234 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:8d78ffb1999a0a2c1cf086dad8188da11d9b214b81bcad99255f0096251a9a94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.2 MB (112188426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1be4620f216037c85f082f5220e3145dbda2d1598490f971239ca9616e2ad9f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:12 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:12 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:12 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Thu, 10 Dec 2026 00:25:15 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Thu, 10 Dec 2026 00:25:15 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:25:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d0ca09706eb35b2785f350382de0f3dcabf4ba49884b826532554eb33fed155`  
		Last Modified: Thu, 10 Dec 2026 00:25:28 GMT  
		Size: 30.8 MB (30787041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80f71988aecafc9fa60c3b21f5f8016f98d8538125b12bb633a2ba2828e853e0`  
		Last Modified: Thu, 10 Dec 2026 00:25:29 GMT  
		Size: 42.7 MB (42685396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6f7ada8d11112c488bdda3651fb528e09c8d590e4db15985b2d5647a7083a99`  
		Last Modified: Thu, 10 Dec 2026 00:25:27 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f4935f09e36cd0f83f7767626aabc819488d3c520c135865d28c7e37dee6516`  
		Last Modified: Thu, 10 Dec 2026 00:25:27 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:adb66cda381e86a1d87021ac75cde9d577a4633bacc5eb115a37a8f5b07e6f6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2423929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29d1228e9cd8d6fbab0ab3b483b6364c80830539e2d1d6b30b9f388eb190060d`

```dockerfile
```

-	Layers:
	-	`sha256:b5f94c4d5f34bb796ca017cae514c077bc9240a0f4cb08c18a076ba308ebf3e9`  
		Last Modified: Thu, 10 Dec 2026 00:25:27 GMT  
		Size: 2.4 MB (2403591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2858c7f0691aa791a65612938985e524d16f5e1c9d34a5bea620ed6b6cd1505`  
		Last Modified: Thu, 10 Dec 2026 00:25:27 GMT  
		Size: 20.3 KB (20338 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:c0185ac8959d4f007e076d8a36a0b5fa1ea6ac8222591bac51096e4f5c0490da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.5 MB (119511595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3908ab60c6829c986d39a90afed26138d532cc6428f8246296f5f12710e6832`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 19:15:38 GMT
ENV container oci
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:4c6e3d040b3fbf16dfff0efbe1ff05900d822187f2e3f12e8152db5e947483de in /      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 19:15:39 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /root/buildinfo/      
# Tue, 08 Dec 2026 19:15:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T19:15:08Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T19:15:08Z" "architecture"="ppc64le" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T19:15:08Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:41 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:41 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Thu, 10 Dec 2026 00:24:42 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Thu, 10 Dec 2026 00:24:42 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:24:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:24:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:441618a76a1a0fae25348a7ba3a576bba9ec03d1309b72d7e8697f83d5818202`  
		Last Modified: Wed, 09 Dec 2026 00:14:19 GMT  
		Size: 45.0 MB (45039336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a794ba875c89ffb50cbba75573dd9b458e706a8b69e9c7b1d18eb173e0b362ac`  
		Last Modified: Thu, 10 Dec 2026 00:24:19 GMT  
		Size: 35.0 MB (35028779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e26a77b8f3c43fb7773f50ecadc4f4816a09f1a384552ab9236ffde435fe55ae`  
		Last Modified: Thu, 10 Dec 2026 00:25:07 GMT  
		Size: 39.4 MB (39440883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada57b9a074a120b14babf4e11c1ff8519ff5d1e75f5b801b2594b741f460c07`  
		Last Modified: Thu, 10 Dec 2026 00:25:05 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:112d3bd4de54bbed79874e958f3a5939e03d83f8f40ed1412c3ce758fda6669e`  
		Last Modified: Thu, 10 Dec 2026 00:25:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:8281d3092b4c2dcea7772ebf1cce9b1f3f5fbfff4505fde66dfe0851a6f95f63
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2422681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ce1544a6874605a03cc7d58673ec8164bf5e97b4cd7e1747102e976a06c52a8`

```dockerfile
```

-	Layers:
	-	`sha256:339ca04271efd7fc3e8ae23866390266aee0c596d52025bcba413ff7c142236f`  
		Last Modified: Thu, 10 Dec 2026 00:25:05 GMT  
		Size: 2.4 MB (2402418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a882846a8d68cac29f2fcf0cd10581def06694968e6eaeaf4e80778d2a8fdfee`  
		Last Modified: Thu, 10 Dec 2026 00:25:05 GMT  
		Size: 20.3 KB (20263 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:8d17cc95501426fee884ba69351dbec39a90be50a48d8c80a13ae0944ed68b5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.1 MB (107102555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d44d5b14e143b9bb54ac360d0b58ce608a5196c45cf101c02cc1f2efa3c7a15`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:50:05 GMT
ENV container oci
# Tue, 08 Dec 2026 18:50:06 GMT
COPY dir:ae1f5dfd8765e0e279345e91a38ee3da73feda35e78b01248513e8bddf304b59 in /      
# Tue, 08 Dec 2026 18:50:06 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:50:07 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /root/buildinfo/      
# Tue, 08 Dec 2026 18:50:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:49:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:49:06Z" "architecture"="s390x" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:49:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Thu, 10 Dec 2026 00:23:43 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Thu, 10 Dec 2026 00:23:43 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:23:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:23:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:a3b8c5a3d01ad9dbab90c526519709f86d344f63051b734432794f5424efb669`  
		Last Modified: Wed, 09 Dec 2026 00:14:14 GMT  
		Size: 38.7 MB (38680255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5910826ce2df4dc022a1c2e5cb88e0283896a5336977b0c74bd47d0f59d9cb28`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 30.4 MB (30412786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf6704b2c038d9a6394f1dfd47995ee422135ce4fbfb2dd02c4578deda092323`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 38.0 MB (38006916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1253863714d1a2231052493fbd75f45bc11063bd71c0a5611ab44ab001b07fd`  
		Last Modified: Thu, 10 Dec 2026 00:24:04 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f235a54ce06df8cd63adde9b933b384b499278fa850b58da9f9da9bc3851a4`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:57e97a0105410a86e40e39a2c4f93f26fe95079c3c65bfaed460e80ce4d44bb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2414401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:992ae80384e26fc7a09174b116fa47e58c886890e6ee45fbc59d5fd41e54abe8`

```dockerfile
```

-	Layers:
	-	`sha256:08e38fcdec29d90d587aaeeb30a5488586fa83485ee67af31daa6c589746d4e4`  
		Last Modified: Thu, 10 Dec 2026 00:24:04 GMT  
		Size: 2.4 MB (2394167 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e4c862ba625cceb78c1d3937abfd421811214a2519c0aacd07a185a91a2bd92`  
		Last Modified: Thu, 10 Dec 2026 00:24:04 GMT  
		Size: 20.2 KB (20234 bytes)  
		MIME: application/vnd.in-toto+json
