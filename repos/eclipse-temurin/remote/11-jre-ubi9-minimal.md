## `eclipse-temurin:11-jre-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:2596167b39a48447eef682008fe6a27ee7f8ab160caebb025eb5fd7fd3cfa61c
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
$ docker pull eclipse-temurin@sha256:dd261d8a84b98dadd906cb4b23e1546e2bbb4aa0d5688951d79be54e6bb1e5ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.7 MB (112692140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4354d226aa337fecac45c06dfc0ae029548d3feb7695002702c5a20b714550e9`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:56:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:56:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:56:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:56:57 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:56:57 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 19:56:59 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:56:59 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:56:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:56:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23de359bf7067f2e36fb7071777cc929f355e7b187fbebd43708bfcdfa05dbb8`  
		Last Modified: Wed, 02 Dec 2026 19:57:11 GMT  
		Size: 27.7 MB (27655965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548fbf9d60804f1f80f5d59ce703d7f0c7246e726971733c74343c15ffe56228`  
		Last Modified: Wed, 02 Dec 2026 19:57:12 GMT  
		Size: 44.4 MB (44371782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06c33a01685ef48d1661e0a5489aa2562a13835e3b454727d834c7b6f8c7d63`  
		Last Modified: Wed, 02 Dec 2026 19:57:10 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34536cf5260b3f071ef783fb1d16240646a341fe57170ccbced18654c3653831`  
		Last Modified: Wed, 02 Dec 2026 19:57:10 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c2e3423ce0b44568b3c39f1051e978508edcd1d75cf4df1c07cc0d52d5f92b57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2425599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8316ce75687a04e3a1c2c1856ba36ae43dde808ce6e4d43fa413663306ab79d2`

```dockerfile
```

-	Layers:
	-	`sha256:a28854de1a236b1900bd72cd67503b8bbe05700b8aaf25ed05343bae373c3ae8`  
		Last Modified: Wed, 02 Dec 2026 19:57:10 GMT  
		Size: 2.4 MB (2405365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca01af594c0d0f78a264ac63b5e34d65ba7d6043fa4c403d8445ec5a9963b042`  
		Last Modified: Wed, 02 Dec 2026 19:57:10 GMT  
		Size: 20.2 KB (20234 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:7f8870b278d4bb04c96126c83f07b795b006019b9e4318690f422aebf684e936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.5 MB (109520308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d058d29ae22de978a9fdd299832707ada5513abeca2922d37d50fd6ed9255b32`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:54:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:51 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:51 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:51 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 19:54:54 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:54:54 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:54:54 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:54:54 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026addcc95cd737782437a06923c52dcce4481bcdc9bfb14d2388fc9df789e48`  
		Last Modified: Wed, 02 Dec 2026 19:55:07 GMT  
		Size: 28.1 MB (28089473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7608819d7302e0878b5e903e7a29d9158b3e8061f46d44efe079d66367f8a48`  
		Last Modified: Wed, 02 Dec 2026 19:55:07 GMT  
		Size: 42.7 MB (42685426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95895864fb03bc439eb8fdca774e0c5aba79eda600dd4f858e18573ad15d3851`  
		Last Modified: Wed, 02 Dec 2026 19:55:05 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f92c7281fe7f91a3859677e70982b46755d370f50469b7766345b51a416c5924`  
		Last Modified: Wed, 02 Dec 2026 19:55:05 GMT  
		Size: 2.5 KB (2467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:2180da2c7dcce6b5ff977e21e269a3b9bd93cf07d294da5c9d0285bf63312ace
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2423897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5a19e7b93fc53082d1a6b67b91c275a2bed88a520827dae1af09420dd32bf19`

```dockerfile
```

-	Layers:
	-	`sha256:55851b0bb7df469bece9df9c5be14fff23ba1ee464bec512422958dae3c2dbdd`  
		Last Modified: Wed, 02 Dec 2026 19:55:06 GMT  
		Size: 2.4 MB (2403559 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a535f6349c5cad5a22c6e89e954569f6d8693d96a65dd5d2a05d3664d1c1e0c`  
		Last Modified: Wed, 02 Dec 2026 19:55:05 GMT  
		Size: 20.3 KB (20338 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:9a8129552c5d7f2df6b6d17f5d3693369b955b1e4f2684dc15ee8eea3f55d8e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.6 MB (114579958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6b2d03782e5be14f86a0c86515df7aba927dcc8091d0cccca36af09b048e975`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:37:23 GMT
ENV container oci
# Tue, 01 Dec 2026 21:37:23 GMT
COPY dir:5016add4d2f8f2c9f05ff50c0b7b8a7e45c87ae377726f7084d31d5eb4390772 in /      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:37:24 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:37:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:37:00Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:37:00Z" "architecture"="ppc64le" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:37:00Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:52:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:52 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:52 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 19:56:05 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:56:05 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:56:05 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:56:05 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:ee79b787962d7bbe9d3ac3a09796a1096317192716bef39003059af1cf123111`  
		Last Modified: Wed, 02 Dec 2026 00:15:37 GMT  
		Size: 45.1 MB (45055537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0044f00bfcedf7b74e6f05986d34317ed0a49fe11a9ab57a11d4def2a03176b`  
		Last Modified: Wed, 02 Dec 2026 19:53:49 GMT  
		Size: 30.1 MB (30080960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a341be0e68abaeb4b33ace587d1c0969ac857b404fbfe0d7f563625533976c2`  
		Last Modified: Wed, 02 Dec 2026 19:56:33 GMT  
		Size: 39.4 MB (39440863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c774a637377069745d07b270d81918bd1ba3699296cc6eac4dfe6681eeeabead`  
		Last Modified: Wed, 02 Dec 2026 19:56:31 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688b099c1a262c91382ea2a6f216966bde97e6fbe51c7f2893955b95d2c98b91`  
		Last Modified: Wed, 02 Dec 2026 19:56:32 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:a642a288580792644117232592c7c15bbdb201cd13dbcb99f212ba4d80b938c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2422650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e198677f10d2644901fc1842135953c7d0daf9f5f6ee7112b58e17c049e9cbc4`

```dockerfile
```

-	Layers:
	-	`sha256:8b3f746a667957311697bf4fb6cb43b26c1ea636a0a6b04a5fe895fa3f8d4cae`  
		Last Modified: Wed, 02 Dec 2026 19:56:32 GMT  
		Size: 2.4 MB (2402386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f184f9af5205ec518af612278302d8006433a3b63d3c27c9ff5b0e7d2893cf1`  
		Last Modified: Wed, 02 Dec 2026 19:56:31 GMT  
		Size: 20.3 KB (20264 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi9-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:e4cdf1729500f2d9808125752ea1166a96fe4ec6a1346d3a9a3158fcbd8c33a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **104.4 MB (104396069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98630aed1c685b752e8dbdc25e3ed1faeba1e70bc469b0e242942c9032103c57`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:42:15 GMT
ENV container oci
# Tue, 01 Dec 2026 21:42:16 GMT
COPY dir:2338dc94941f441be80bf2bb2aef690c413a0ac835aa836d74a79cec92049341 in /      
# Tue, 01 Dec 2026 21:42:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:42:16 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:41:25Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:41:25Z" "architecture"="s390x" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:41:25Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:52:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:50 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:50 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 19:52:54 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:52:55 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:52:56 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:52:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:15e5984013c41367309520f32ab9a78194940d84ebfb13c24de8234fa07412ce`  
		Last Modified: Wed, 02 Dec 2026 00:15:26 GMT  
		Size: 38.7 MB (38701367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a495d846a9d3a9793d3d9c5f78f300ebdf21ccb8cdaf8d44ce6e01b4c36b9de5`  
		Last Modified: Wed, 02 Dec 2026 19:53:32 GMT  
		Size: 27.7 MB (27685210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2efec454ca99a9b7b09d934c56624d3cfd8fea2425a49a8cbadad9007a9b662`  
		Last Modified: Wed, 02 Dec 2026 19:53:33 GMT  
		Size: 38.0 MB (38006896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4667b3eb49197218790ed7d1939553d053ca71318e7e0578eb77efa6465d4cf`  
		Last Modified: Wed, 02 Dec 2026 19:53:31 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1994d61774ec663090abd7799c31615151e5f9ede196a9765509eefcae23e50`  
		Last Modified: Wed, 02 Dec 2026 19:53:32 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:aa96e64f34f5de8df10596f2d0c582ccb52f37e1d51547f1e4612c4557edaf12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2414369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07fd8921f95901250aa9bc8e428303d8c34e839eb70ccbf516f6d76974e65adf`

```dockerfile
```

-	Layers:
	-	`sha256:bbf28e26074ba927ed25a7e82a4a71614bd6f4a9a4dbf070388ae21f80d55bfb`  
		Last Modified: Wed, 02 Dec 2026 19:53:31 GMT  
		Size: 2.4 MB (2394135 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68170f1785f338e403db1a6793dbbb5a0c17270e4607396c60334fe09f61f641`  
		Last Modified: Wed, 02 Dec 2026 19:53:31 GMT  
		Size: 20.2 KB (20234 bytes)  
		MIME: application/vnd.in-toto+json
