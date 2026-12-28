## `eclipse-temurin:27-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:71a88e614a82ca1c17a8da8fd54d034d6432026709c7786d3b40c7a66396d957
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
$ docker pull eclipse-temurin@sha256:ddb75e8e42c3b73e87474637ebfdddf56139e37ffe8ed53d9e1f91317d6ddc07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.1 MB (151064683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10c44e575417dccb8cf3d27f7645f2ac991fbe2e04fe6d9ab50c1b2f32cdd892`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:29:01 GMT
ENV container oci
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:732338dc385b78590e0e1fb350991a757e80a1fd8536a5c53661c25aa08d67e2 in /      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:29:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:28:40Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:28:40Z" "architecture"="x86_64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:28:40Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:49:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:04 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:04 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 21:51:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:51:09 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:ced1ca398d72f65863e4b06485edfdec687296431ed4471452505c5e70d07589`  
		Last Modified: Tue, 22 Dec 2026 18:10:45 GMT  
		Size: 35.0 MB (35020897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0226d50ac8a3b6fc44984cc7313fec9440bf182fd212c88ac65176caabcb80f0`  
		Last Modified: Mon, 28 Dec 2026 21:49:46 GMT  
		Size: 22.4 MB (22390902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65a9c0daab276ba4beb0336f414b1a8f87fc5cd859208590acd634f2e447444`  
		Last Modified: Mon, 28 Dec 2026 21:51:50 GMT  
		Size: 93.7 MB (93650285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f97682bec6df19095395822fdaffe3e4fb797b0e67903045737b9636ea43edf`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbf028778c67e9c79b7e35da3016e36dc106f165d910dea4eae2e4d99342a400`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:680c88de15c1910c1618b8bfb3abdd88e6e8bf110e9b2adb88b2c970fae58bc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3058266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:140f1d3b3d47e40e62cd9ba04979b122492459bbd4d3ad4d174659f725ce1d9f`

```dockerfile
```

-	Layers:
	-	`sha256:27544c9e646cf25f10fc6ee7ec2e13de4043b34633261e58a08d6b68984cf189`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 3.0 MB (3036929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b129ddaac1f903a412e71e06fd567de091bd4d2f68b0cc38d4d0249328930418`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:4a144646182ec86ee5802e3fc980886dae2f0862695c9896dda24b64e899e557
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148490695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:777ca2d249ec7fcb2fea600f8b0edc4d5c366f71ef33cef8d9de34db64380b56`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:32:35 GMT
ENV container oci
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:8f60e79770a619023bad870d62d31d144f4879f49c9df9ddd074405356e0e1d7 in /      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:32:36 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:32:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:32:14Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:32:14Z" "architecture"="aarch64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:32:14Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:49:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:29 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:29 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:29 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 21:49:35 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:49:37 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e2ea104ebf35a43122df6f9e7a57a388e00dab29820d57763f5fbf61a15707a6`  
		Last Modified: Tue, 22 Dec 2026 18:20:21 GMT  
		Size: 33.2 MB (33179748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a1c71ea912fe045a7b4fd3633ac6cd0cb1e4ce554dd0a118f34252bc36cb8a3`  
		Last Modified: Mon, 28 Dec 2026 21:50:21 GMT  
		Size: 22.6 MB (22644332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af11f692776a59210b0f43e2dfd174ba1ee0094f256ad9881f2eed413bf08f4`  
		Last Modified: Mon, 28 Dec 2026 21:50:22 GMT  
		Size: 92.7 MB (92664015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97997671bce115b11617f7978ec49f4c2a60cc6c28dfcfcf3607b07098653713`  
		Last Modified: Mon, 28 Dec 2026 21:50:19 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f128510f03c662634a14fd1d0ba2b024636e4477cf863c90dc0ea9832244ce2`  
		Last Modified: Mon, 28 Dec 2026 21:50:20 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d1d1a4aa25e8677b141affc0d5406f45e1ec63167692240c4c9137e4c75d4063
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.1 MB (3057805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4fffb44311f0228880783946e027ab52ce7041edbf9980338bc5115e73b735e`

```dockerfile
```

-	Layers:
	-	`sha256:f54e01a250aeae80a3ef58da16572144275db81fe7f8554dc622dae1567977a2`  
		Last Modified: Mon, 28 Dec 2026 21:50:20 GMT  
		Size: 3.0 MB (3036352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:edc1869bd949717af59afaf97c5b988dacf3457e2117d528d3165e40bc87af50`  
		Last Modified: Mon, 28 Dec 2026 21:50:20 GMT  
		Size: 21.5 KB (21453 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:2926f7168f99c3374128bbde811fd69e00a4b59e32c38cb1dcff1dd1875a5dd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.8 MB (154802120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9d47eb54ee0c98a18b615d00f8511f2cd8b2f34cf5e4acac36c307178cb16ea`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 15:24:39 GMT
ENV container oci
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:2de6fc66f113da4002cdd9f832dab741c5efdddaa5f0bbb1b3e5e3a6b19a7335 in /      
# Tue, 22 Dec 2026 15:24:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 15:24:40 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:c978154acb5ff2be3825c628fab1274236d32713bafb1d39be1b05e4287c6563 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:c978154acb5ff2be3825c628fab1274236d32713bafb1d39be1b05e4287c6563 in /root/buildinfo/      
# Tue, 22 Dec 2026 15:24:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T15:24:15Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T15:24:15Z" "architecture"="ppc64le" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T15:24:15Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:44:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:12 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:12 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:12 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 22:00:19 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 22:00:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4689e5c113b8dc470c1b6475f7d0b78210f0a5af56afbab6b96185f79e93ac7c`  
		Last Modified: Tue, 22 Dec 2026 18:20:36 GMT  
		Size: 39.2 MB (39176131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12cef072b94e9761bbb3dd9532b298fb5b5ca8c03357d99c951784dc90f576d9`  
		Last Modified: Mon, 28 Dec 2026 21:45:56 GMT  
		Size: 23.7 MB (23689218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39ce3a0364c8a70887022f74694e2fe48db534e06aec56ee47fda4e6fa120672`  
		Last Modified: Mon, 28 Dec 2026 22:02:05 GMT  
		Size: 91.9 MB (91934170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ac96146a384be4d0e162f5d76fe33779b0008b5aa5e081461cef828549c1f91`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:973d1ba5e33f6d134d6e46e75d3ea6c967460d7b040b8f6865dd315d31908bce`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:105aa2703e1e03d54ffb3dfebd66cea04756e02f011b40e429683ab293e75952
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3034132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:897431c8592c52d8cc59db718cbf957ba7006c1b628b4220a9e26bcc286334f8`

```dockerfile
```

-	Layers:
	-	`sha256:1dbdd4e13bd0fd05912ac7b8f53fb188b2cd2aae5e315cdf823eb6caf12bc293`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 3.0 MB (3012760 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81447a09c181322f5118507415722e385e9dcd1200b15756802625ea73c835f9`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 21.4 KB (21372 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:a3cd07d3b55a63f31143dd5cb33001f44ba4662784bdd21527417cf6d3d0f61b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.7 MB (147701891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42d5c83383fe60c1e568bfd7b5970564301d25f3c54fb494a444d48e012b4b3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:36:52 GMT
ENV container oci
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:41e64757722778b5119f33746153a59f5b4b8b5b6bea06014f009a52d18bed5f in /      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:36:53 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /root/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:35:48Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:35:48Z" "architecture"="s390x" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:35:48Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:44:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:18 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:18 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:18 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 22:03:09 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:67047921b1262718a79a4b71e75377955583cb94fb6e8694ddf19010d7c92aae`  
		Last Modified: Tue, 22 Dec 2026 18:20:29 GMT  
		Size: 34.9 MB (34883967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:757caafc691c459173ce70b1568b2809fcc4082367ddcdef8dcea43626fcbe56`  
		Last Modified: Mon, 28 Dec 2026 21:45:11 GMT  
		Size: 22.7 MB (22736697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d859c0e8cb1e058984d693bafe155f598be2fe32d3227179ff795f03bebcc25`  
		Last Modified: Mon, 28 Dec 2026 22:03:56 GMT  
		Size: 90.1 MB (90078626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a1025d0b3332112e9457db366077da0b1ffaae917b840d569b0170d920217b3`  
		Last Modified: Mon, 28 Dec 2026 22:03:54 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f99fcbca161262637600e89439074a5fc28b6e026a936e7e397de6cebd036aa`  
		Last Modified: Mon, 28 Dec 2026 22:03:54 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:2d3c618b030e45852e7b92942c051d8e7b56da0bf921e691745d260a86341fc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3034104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74d5874e1d0825e0872e038f1e999c5cb5d42fabdd0ff8524d12748df401d34a`

```dockerfile
```

-	Layers:
	-	`sha256:40331793f90f099fc0f2e7b0814d035acc20079d2d4065ebaf95a4548d9a0746`  
		Last Modified: Mon, 28 Dec 2026 22:03:55 GMT  
		Size: 3.0 MB (3012768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b336269d0297260a0f25f14fa9e497456c449e8ad30460e425726c0e0d3b40d7`  
		Last Modified: Mon, 28 Dec 2026 22:03:54 GMT  
		Size: 21.3 KB (21336 bytes)  
		MIME: application/vnd.in-toto+json
