## `eclipse-temurin:25-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:54808f2aacf1d94cdb655a6d3629043b9fa5fdac3a08b9217281f9d26eb74d9a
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
$ docker pull eclipse-temurin@sha256:0d2bd4895f1582c9cf33628f39916c71e8a48ea4883be42a257bb2baf5941537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.6 MB (165637409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4ac21e667ed7b05ca6326063ec0b9ce4b85cfb3e302975f8d6dcb5cbdbfb5a9`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:51:40 GMT
ENV container oci
# Mon, 30 Nov 2026 23:51:40 GMT
COPY dir:93c30c698c804eecc26888f75b2eebad9ba385bdd5823ab95b81de9ba66eca23 in /      
# Mon, 30 Nov 2026 23:51:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:51:40 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /root/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:51:18Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:51:18Z" "architecture"="x86_64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:51:18Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:41:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:41:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:41:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:41:48 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:41:48 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:41:53 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:41:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:ffe9628f44f92d3fbd6eb6d37ec2fdc5070b3677df264e1632311f6dce4746af`  
		Last Modified: Tue, 01 Dec 2026 01:29:49 GMT  
		Size: 35.0 MB (34984222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:484be4d5f94a2b3be86ed7ad1e8af5c7a3e6d9db84482aced8a7baac22c4478d`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 38.0 MB (38036502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ccd8bc1a292028143ecd49cecd036c79900bd059343a70dc708808c01dddf04`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 92.6 MB (92614084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a482f89c0ab9a3c9d8bdeb3f382c1438406898d1f09a281a662d9a63b12da6b5`  
		Last Modified: Tue, 01 Dec 2026 18:42:11 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99951fc67d3e4cb9163d3dc6173abe8b69f7723308817d8bf6e95ab005945eb6`  
		Last Modified: Tue, 01 Dec 2026 18:42:11 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:e5ee446aae70dc16c457ca93319eafb86e7d1f3091ba4b7d517c324d3a09e03c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3767520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a52f31b6ace74ffd04c61438f893b949ed601dae82b2d0d861918e1f92db78e2`

```dockerfile
```

-	Layers:
	-	`sha256:e2013a8da05e9868c9648ea76eaf0226af6ab1ff45a35ad356a4aed0d50ac8e1`  
		Last Modified: Tue, 01 Dec 2026 18:42:11 GMT  
		Size: 3.7 MB (3746183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:38d356f6b7fc8d2d4887380e76c7af0b5ecf1b95f1387fa0493e26a020894f26`  
		Last Modified: Tue, 01 Dec 2026 18:42:10 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:1f3ca44490aefdc345c5c258184fd6350729ef683d9823002aab8c8583770feb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.6 MB (162591988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b715675011d9adbd28235940f455c06c6a1bbe2e5814983c9398747b92a58e8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:55:12 GMT
ENV container oci
# Mon, 30 Nov 2026 23:55:13 GMT
COPY dir:e2a84473a56085c160b8c4a2910a9413e76c3040e43a2b926b7675f505888ace in /      
# Mon, 30 Nov 2026 23:55:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:55:14 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:55:14 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /root/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:43Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:43Z" "architecture"="aarch64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:43Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:36:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:50 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:50 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:39:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:26 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7c6153e3c74a04c1030ee1e9ccc9d64fd7ddf77dc403175150b4e4abc6017418`  
		Last Modified: Tue, 01 Dec 2026 03:19:02 GMT  
		Size: 33.1 MB (33075627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845ce6081d590cdba7ab434b208d24733890ca85dceea8c075fe6c890e5e8aab`  
		Last Modified: Tue, 01 Dec 2026 18:37:10 GMT  
		Size: 38.0 MB (37958849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec4428099816e495bd593aa6829c41b7350d7a42bfbaaf17b17a1095f1a91a7e`  
		Last Modified: Tue, 01 Dec 2026 18:39:45 GMT  
		Size: 91.6 MB (91554913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7942e8f3a8676018bedecb5fe2b002667e8515d7ed6e4225080763945894d7b2`  
		Last Modified: Tue, 01 Dec 2026 18:39:42 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c77291bba4f93fbdd5c104abeb018cfc25481177bb5f0856f45ef8cd58c84139`  
		Last Modified: Tue, 01 Dec 2026 18:39:42 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d07938fa881d540f3b1314402e4cd6dcde69e83e181d709e7979b0db633d71b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3767059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed4ed84b072a081d0aed15d1c610a784bbb29daf58b35411daf47aa76cd2e9cf`

```dockerfile
```

-	Layers:
	-	`sha256:8cfaf8efa08485db6beffbcf34e560404ac7b5c3cbebf26f0110f26bf3b489f4`  
		Last Modified: Tue, 01 Dec 2026 18:39:43 GMT  
		Size: 3.7 MB (3745606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a5cd6071699b643436c6dd769202014ae13f70bb815f63ba00eee0c1e0cae3f`  
		Last Modified: Tue, 01 Dec 2026 18:39:42 GMT  
		Size: 21.5 KB (21453 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:6d4b93b50a4fdd34418ed9f1940a35e7e8fe685196bc6e1cca6d342c46a8f081
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.1 MB (169062571 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5528058a4c033235cf6b3ba3313300343fa9426bec0a89d84a91adc4a6692efc`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:54:24 GMT
ENV container oci
# Mon, 30 Nov 2026 23:54:24 GMT
COPY dir:d84d64a7afd3cbdb16794d1897ff199b7a0d6e31c798f056dbdc9a5d30038fe2 in /      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:54:25 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /root/buildinfo/      
# Mon, 30 Nov 2026 23:54:26 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:02Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:02Z" "architecture"="ppc64le" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:02Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:40:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:40:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:40:34 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:40:34 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:34 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:49:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:49:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:49:40 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:49:40 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:49:40 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e1bb2508b21b441a47b0bc8759a0109223887fa10e8e6db35357b614b0fc5f9d`  
		Last Modified: Tue, 01 Dec 2026 06:22:20 GMT  
		Size: 39.1 MB (39134864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:277d29e60c9365e2e29abaedd6113e41426de653e81fe52110508ed931cf8e94`  
		Last Modified: Tue, 01 Dec 2026 18:41:27 GMT  
		Size: 39.8 MB (39803644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ec7bf21bfdd49c62e0c8224d3e1ea71d63c05e24d6cf47f72ef3229df42b1e`  
		Last Modified: Tue, 01 Dec 2026 18:50:17 GMT  
		Size: 90.1 MB (90121462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:509342fb5770294a6392c1bb5957f06f5f3ee4dd979cf203f76bfa09d83302f4`  
		Last Modified: Tue, 01 Dec 2026 18:50:14 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10a6f689ce97ac805fd84ecc89f24399afb5a3f0673541e8548b01fc87b9bc4b`  
		Last Modified: Tue, 01 Dec 2026 18:50:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:4313d6f83742c1af89c00ce7df64c4b664bce1b8637b0f6ac30678efabb781f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3735839 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf8c3de9ccaf3a3e14628875df862b776d6466d6e51e3ee4e44d18fa71c82181`

```dockerfile
```

-	Layers:
	-	`sha256:9641ea6a9fae765a200304ff3b8688036952d82dafc614c64a12864fd60df17f`  
		Last Modified: Tue, 01 Dec 2026 18:50:14 GMT  
		Size: 3.7 MB (3714466 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:453993352e5ff37de9d4bf09e3dd550fd5530bce07ea264864f235b64499bd0b`  
		Last Modified: Tue, 01 Dec 2026 18:50:14 GMT  
		Size: 21.4 KB (21373 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:09c8f1bfa2fb33bde24a7bdd30bdfe653de53e1b55986b49f01acff1c87e5b6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **161.3 MB (161298426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6d05b28a9e7d3b7c28f8a02639e57aeccd81171d7e26db148d4a118e0a94750`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 00:03:55 GMT
ENV container oci
# Tue, 01 Dec 2026 00:03:56 GMT
COPY dir:f0cc886bedfb0ec60f567f11c66f3487c29b08d615a87130b8a6525f46e4bfe8 in /      
# Tue, 01 Dec 2026 00:03:56 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 00:03:56 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /root/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T00:02:26Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-12-01T00:02:26Z" "architecture"="s390x" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-12-01T00:02:26Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:36:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:35 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:35 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:35 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:39:12 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b6d8f6ec3c57a9cf91481b2e5f49badfb993d01bc52b9f963999cd59d083eaae`  
		Last Modified: Tue, 01 Dec 2026 06:21:41 GMT  
		Size: 34.8 MB (34797144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e1f2185c04420dd3fc8a2d9a8c92991eec84a5a7904366d3afdaf4162712a`  
		Last Modified: Tue, 01 Dec 2026 18:37:09 GMT  
		Size: 38.4 MB (38424937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20f37841ecfafe905a5f17e03e5a3c828b84048eacf25bb0f884a0c75732c852`  
		Last Modified: Tue, 01 Dec 2026 18:39:43 GMT  
		Size: 88.1 MB (88073744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbedda28d41f60ec80b7343dab75cbd003540ab123dbc5255e51f931697270da`  
		Last Modified: Tue, 01 Dec 2026 18:39:40 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cbee5932b0c8b09f59df2519ac7b45eaa317b8e8dcf77d4bdf79eeca80fa0`  
		Last Modified: Tue, 01 Dec 2026 18:39:40 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d10589697615618a9d19070e931c2ac287a24440f31fb59bee2e774008b72dcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3735811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e782f36f9065cc43ddd895015dcea0739f28c431cd0908fc5f71258f14f251`

```dockerfile
```

-	Layers:
	-	`sha256:94be4c482cb54cd58572e070ff5ade13cae06088a01b1421d4f48b2456d3e30c`  
		Last Modified: Tue, 01 Dec 2026 18:39:41 GMT  
		Size: 3.7 MB (3714474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5aa056ae67140b861ce136c44b5eb01542037e322be63b42cd8a849e2ae1bde`  
		Last Modified: Tue, 01 Dec 2026 18:39:41 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json
