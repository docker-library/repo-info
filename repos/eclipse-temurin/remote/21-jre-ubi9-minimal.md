## `eclipse-temurin:21-jre-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:66d11c29e2d62f4a67a998f3ae305ed3d74df29939f41a96bb376d6df961c047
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

### `eclipse-temurin:21-jre-ubi9-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:4218bcd70a6e04b4feac961aaf0cd6dcf2d197c8f1fa11236499055b9278daf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.5 MB (121536493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c1bc07b8954d6d48cbe21099863a1ed09a7c64921d8812cac0bce60f1e678e5`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:50:22 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:50:22 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:50:22 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:50:22 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:50:22 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:50:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:50:25 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:50:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:50:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5085cb44618d09ad0b3893c8adcb5a758238989ef60566975a27f5a0aefee378`  
		Last Modified: Mon, 28 Dec 2026 21:51:03 GMT  
		Size: 27.7 MB (27659023 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e18829e5fb3eac1e4ada0f5ddc0cb551c531ee16b3682fcc4803153374b9f2`  
		Last Modified: Mon, 28 Dec 2026 21:51:04 GMT  
		Size: 53.2 MB (53225328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8e8dbfc711e3c1d1c4c2cc9186568440ca4033ff97537de82aecc88f25b201a`  
		Last Modified: Mon, 28 Dec 2026 21:51:02 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11bc18916a261cf17ebb2f9d311641a6db5d83fa622c8577bf79666af408a3b1`  
		Last Modified: Mon, 28 Dec 2026 21:51:02 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:ff6d1d7a92bfd3bc907dd2b80961d5125d45af870a5aaabb6fda820237783e3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2461924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d176110f56fbef783ce62c31fb6b3dbf53434aea9a0f7deafdc66dce8f68e3b3`

```dockerfile
```

-	Layers:
	-	`sha256:dcd8b3424157ddf9a843ca7a19b5c8a055ac726ee2ef246ac4856e8f6a720ac3`  
		Last Modified: Mon, 28 Dec 2026 21:51:03 GMT  
		Size: 2.4 MB (2441690 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:250da883add40b4408fb1edba007038e38679c5e304d184bed894ce43d1d1a16`  
		Last Modified: Mon, 28 Dec 2026 21:51:02 GMT  
		Size: 20.2 KB (20234 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:55cf6e8141fee2411bc031bd2f0cad01d4a6b20554ec2b65944d642e2a50b6de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.3 MB (119286881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36747750502cb013ffb90882895be0da993771475157d1486b70f907a2acad1c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:49:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:24 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:24 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:49:27 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:49:27 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:27 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:27 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34a690ea17837fc51ffd8e19eacce60e48e34287c8244168d748f9d7fd7ae884`  
		Last Modified: Mon, 28 Dec 2026 21:50:08 GMT  
		Size: 28.1 MB (28095489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f94f068436305a043a894c19412b4d4389fb08c59401ea2ac2a90d7334ec5a5b`  
		Last Modified: Mon, 28 Dec 2026 21:50:08 GMT  
		Size: 52.4 MB (52410241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b8fb29882b6cd448a0e0bd2204fce127829befbcf8f3c5e24ee1db4405e30a`  
		Last Modified: Mon, 28 Dec 2026 21:50:06 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8119320e337f497e267be64022ae6c025b840bd58bfa4cb849c2ffa22aa5e156`  
		Last Modified: Mon, 28 Dec 2026 21:50:07 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:e645573e7bae5bd5aace9042fb744ade2d738d872a3166f745d0d821253ca936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2459604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbf6e53f5dcc2e601ab828a2f8393d25230a8648d81bdd863224c8817bcc90ec`

```dockerfile
```

-	Layers:
	-	`sha256:8bee4ca39cd663d940eb4875efd706ddc6bebf053e7a89911fe21f46222dceee`  
		Last Modified: Mon, 28 Dec 2026 21:50:07 GMT  
		Size: 2.4 MB (2439266 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b7f57449643318dca9e258b16bbbb32e2e7f414a89144c1a65dbf9cec6e5612`  
		Last Modified: Mon, 28 Dec 2026 21:50:06 GMT  
		Size: 20.3 KB (20338 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:6067f43932237bda4ecc91246819ed40bb5e47cf1b91e6d240c154b4ea92f3a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.9 MB (127854903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c2a814c739e25f4c2fcfdb354554c885626c96369a83255c41a0f646ff816b8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 08:46:30 GMT
ENV container oci
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:d1d8ffb0863e913180a1301d5109c8517b539bec8ee20d8e30a2b94561a6939f in /      
# Wed, 23 Dec 2026 08:46:31 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 08:46:31 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:f5004eeb948828614dcdf9ded97ebadf8d5b98117f5e1b65c70931f3d808d7b0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:f5004eeb948828614dcdf9ded97ebadf8d5b98117f5e1b65c70931f3d808d7b0 in /root/buildinfo/      
# Wed, 23 Dec 2026 08:46:32 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T08:46:11Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T08:46:11Z" "architecture"="ppc64le" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T08:46:11Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:44:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:11 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:11 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:11 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:57:07 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:57:07 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:57:08 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:57:08 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:aeb7fd6247601ce6523e96a35d840e309cfb27ec032bd4ac5da312b6d4f3369f`  
		Last Modified: Wed, 23 Dec 2026 12:16:26 GMT  
		Size: 45.0 MB (45031029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beddc67fe9ba8fdccfa86081f22a1b0b4fa44b6deca55e18b984d270e2a20b5b`  
		Last Modified: Mon, 28 Dec 2026 21:45:57 GMT  
		Size: 30.1 MB (30085940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae2767bcf390f603d3e7938e14228a7449eea7f33a11b2a7f7a7f9d0db60b0f`  
		Last Modified: Mon, 28 Dec 2026 21:58:14 GMT  
		Size: 52.7 MB (52735334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873630f53726dd02e0ab7c83697a24315e5573e35b78d277ea7fd60fb894b27b`  
		Last Modified: Mon, 28 Dec 2026 21:58:12 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee81fc6c816f2460672f4c1a750de6677cbd4cf274094a9cf6b1620c2ce3d3a`  
		Last Modified: Mon, 28 Dec 2026 21:58:13 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:246d40ee2fdf6be51eb1291f7bf7e97a8ad1bcc116b974c3099a3c5fa7078816
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2459071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543aec120323bb25369aee155bc92188047bad71a7048ad6842288a4998c2ea9`

```dockerfile
```

-	Layers:
	-	`sha256:e2dc7318e5c773c892a6154db124de0cffa0048aefe620ea13d21b8cd916a868`  
		Last Modified: Mon, 28 Dec 2026 21:58:12 GMT  
		Size: 2.4 MB (2438807 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b13c5d5ec9f5f65cb8cbf244fab92720fad62a865e551ecc641ddcbce9e061b`  
		Last Modified: Mon, 28 Dec 2026 21:58:12 GMT  
		Size: 20.3 KB (20264 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:21-jre-ubi9-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:49eb81118daa595612b15ab99caddd97d9bee47bcdb19d60eb4ff00f71d3a281
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.8 MB (115811622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9cebfe791d74c8e71f362029c26e00c2170addf56c3b957b2a67aa6afa73b17`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:34:49 GMT
ENV container oci
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:e2ef7c87dc44dd030304968306ea10804eb3cdf52588b26b1b32c7639f6b03b7 in /      
# Wed, 23 Dec 2026 07:34:49 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:34:49 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:c73ba441a8544aa0aa635d746174a1e08ab3c65d6bcc1993902efd42ddf78d42 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:c73ba441a8544aa0aa635d746174a1e08ab3c65d6bcc1993902efd42ddf78d42 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:34:04Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:34:04Z" "architecture"="s390x" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:34:04Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:44:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:26 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:26 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:26 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:47:22 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='52bc58323d9266538a6361a3cf8365fc1186dd9510d7f33f623681c4aabb7e72';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='7fbeba1a2ba03533657bf16655e642de7b32c1bf074a3e2eb406f7cfc0f29a14';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='bd196e3e017243173ad9a4fcf54abb5da91ebc9fca960578b1451dc6a3d6c48c';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='18f44fab9065217f3ba61d0eef8a7b5f3c3713aa7293001b0d4ac10ede3850f0';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jre_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:47:23 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:47:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:47:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:b59d5fa5be144fefaab94257928dffd64a72acabde6d71351075d2db4f82298b`  
		Last Modified: Wed, 23 Dec 2026 12:16:21 GMT  
		Size: 38.7 MB (38744761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08db4a7fc5f54adc1dda132fbc3a6f9a234e59b13fd81268be4dbcec72c20f5e`  
		Last Modified: Mon, 28 Dec 2026 21:45:35 GMT  
		Size: 27.7 MB (27688570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a4ed5de96974d85de30e5be357f10ac570102e4b594c55f625f3c50167d1fc6`  
		Last Modified: Mon, 28 Dec 2026 21:48:09 GMT  
		Size: 49.4 MB (49375691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc2159ce1c24edfe57d2ed1c224c773dffa5f32337bf8fcd04575878f0b71e9`  
		Last Modified: Mon, 28 Dec 2026 21:48:05 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df0d4c05623e756ba2c7adcba5c5c371cb55883a721b5fab7183849514aa1dd`  
		Last Modified: Mon, 28 Dec 2026 21:48:06 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:21-jre-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:a31aac34c2aecf7e736dae306bbc9198a13ea77600df1d890cdab3e8de78be22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2450686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75371868bdeb69948de450a8692981c46eb2be3570537e74e991f4567661a721`

```dockerfile
```

-	Layers:
	-	`sha256:5b757d7fb1d242ff58ffc114b4e47806bed7b107e9aa54c00f9a6b3531956e3a`  
		Last Modified: Mon, 28 Dec 2026 21:48:06 GMT  
		Size: 2.4 MB (2430454 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb9a1d4d9e9585c405d3dd8620d4f79c025986747626f551480ca263d680b11c`  
		Last Modified: Mon, 28 Dec 2026 21:48:05 GMT  
		Size: 20.2 KB (20232 bytes)  
		MIME: application/vnd.in-toto+json
