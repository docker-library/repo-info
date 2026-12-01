## `eclipse-temurin:8u514-b01-jre-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:50957133b8c04c26295e8ea4193b02c0ede2d79bc347d9ed2a523add18bda79c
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
$ docker pull eclipse-temurin@sha256:df9a5c4c6bf87884cdaeb648496196fc1a05d7dd35d4a765d03b2d91b1b193fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.7 MB (110675807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f021674779cd09851d90544eff043214c66ec28875d5d35bdadfbd1ade26779`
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
# Tue, 01 Dec 2026 18:39:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:39:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:39:49 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:39:49 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:39:49 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Tue, 01 Dec 2026 18:39:52 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 01 Dec 2026 18:39:53 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:53 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:53 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0a95df9ae90caca4770721fe4961e8485cc93941fc25ec5d0c3a3775ef1b9b5`  
		Last Modified: Tue, 01 Dec 2026 18:40:04 GMT  
		Size: 27.7 MB (27658352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47ded746d010d3f7edba22236dad27b7f6e454523cd6fa850a13af1e00a28f00`  
		Last Modified: Tue, 01 Dec 2026 18:40:05 GMT  
		Size: 42.3 MB (42349934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daacdbe8089b04d73b7becb8e18f1c2d73400c21a17bbe92c1ddfd0f2de08474`  
		Last Modified: Tue, 01 Dec 2026 18:40:03 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b79a8a84154f591efb665db2300c54e05b39c47e638e444074a2f790e127b2d`  
		Last Modified: Tue, 01 Dec 2026 18:40:03 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:8eeb3ce9dd5231b5435759a82aa0b6f8f94080f7aacb462f545c9dda34150be8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2441691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32f58f5014c03e2a38b50d417a5c05fbe24dac639a3cf15305d870853574e521`

```dockerfile
```

-	Layers:
	-	`sha256:c52d372dd8cc499f7a239cd36b20ebd0c04879f9999e376317e5cd18cc671bb2`  
		Last Modified: Tue, 01 Dec 2026 18:40:03 GMT  
		Size: 2.4 MB (2422344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f85f6f99ed7d3d2b211ef97acd08320e2013a5f3379b91c1523cbb9488efb614`  
		Last Modified: Tue, 01 Dec 2026 18:40:03 GMT  
		Size: 19.3 KB (19347 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:94c226700df52e0ebd08d60ff63ac44dcf4a913aa8f467decf326f7a2b84c879
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.1 MB (108120915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:746daffd7081a146285b8a175f3e7031c3b6f1fbe17dae25d407b331a27b454f`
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
# Tue, 01 Dec 2026 18:37:16 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 01 Dec 2026 18:37:16 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:37:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:37:16 GMT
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
	-	`sha256:54180bea782aa33a43269c8b0f5378defd6c825a2a9b7ef778f8386673592275`  
		Last Modified: Tue, 01 Dec 2026 18:37:28 GMT  
		Size: 41.3 MB (41332475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f99b82331eac6f2ae87a5ffd618f984241d4dbddec0e4254f6b688346e1fc25`  
		Last Modified: Tue, 01 Dec 2026 18:37:26 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa20a015d8f5c876e637785bc34f9bf11cdf54e1ec305300c2b34c5ef571870`  
		Last Modified: Tue, 01 Dec 2026 18:37:26 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:55b07783ae45d7fc25a34c5df5a26a5bc0594d4cfeaa9dcff25d2701b8622740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2440063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa94c8f13bf73b73ea99a560dc86b383ad86ef08a477e7f8e84cc2c026b26ec2`

```dockerfile
```

-	Layers:
	-	`sha256:cd43f74db90dcdfb9de50c44a7bc6909ddf8dcc4eaab184eeb842de64bcddd68`  
		Last Modified: Tue, 01 Dec 2026 18:37:27 GMT  
		Size: 2.4 MB (2420612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9fc3fdd196c18f5df47c2b6272e312d83aec880c9cc3cd73261741b3b959ab1`  
		Last Modified: Tue, 01 Dec 2026 18:37:26 GMT  
		Size: 19.5 KB (19451 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:42646c37e44e10e492bfc36b74ab28bcc1e8b62e59a0db8bf7acc9c7818815a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.9 MB (116886697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce8df62e8047a797ca495961dba02a699d56358ff6d241ace98bb6bbfa4c91a8`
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
# Tue, 01 Dec 2026 18:41:43 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='5669548cd06075421e2c1f8c9e9430f4f5c25179f1a72ed3bb25358f8070ad74';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='2aa08df60fe2bf70a278d6ba82256e2dfca61232e199e21d8efe6b09bc657238';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='b3e38dc60261a548fe83d297bf6faf7880f1b84f7d48e5741f3c6f3c3021cd4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jre_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Tue, 01 Dec 2026 18:41:44 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java -version"; java -version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:41:46 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:46 GMT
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
	-	`sha256:5abaa6891c31f6274fef546d74e284726f2baa3188e25434659135a275c09c80`  
		Last Modified: Tue, 01 Dec 2026 18:42:15 GMT  
		Size: 41.8 MB (41776229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d003b318636d06eb81240d061910ad8fefe6257c4718bdde3c709e5a0fe1c`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28e800d6829d1d04459c101318cf036c4fc5cda94b64d55a05885622649052e2`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:fa80ad075109770233875bcb128a49fc1048f8fa26759d5ac1afb69473f5c33c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2440674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5d0aca8deb6a770cf421de6226c093665a570c260b4a9706fe0625740aca10b`

```dockerfile
```

-	Layers:
	-	`sha256:5b985f0e4b0baa6b1114fc55ec730515fd0a945dc11d607b5851312a118247a8`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 2.4 MB (2421297 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6beb2eed4069f432ca63ecfc51588d8bcb3df2e3a60dcafce13eef283dcdfa91`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 19.4 KB (19377 bytes)  
		MIME: application/vnd.in-toto+json
