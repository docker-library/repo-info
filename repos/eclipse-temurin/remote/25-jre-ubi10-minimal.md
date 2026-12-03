## `eclipse-temurin:25-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:df06175c274696ba2a0a61d82532a310dcde7b0d43c361467460f281e941cc86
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

### `eclipse-temurin:25-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:a4bdb1d596f6e02a926535b2e5b6becf578aaedc137a8d7c9f2ce083e21b6671
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.0 MB (135964468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:685fcabfab97e579b9fe41952a7424a2fcf4dad6b83a0026080dbd36439a87b3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:51:20 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:51:20 GMT
ENV container oci
# Tue, 01 Dec 2026 21:51:21 GMT
COPY dir:bc41c94934bdd8f07952d4625d58cb57ccdfe4bb55837975d04734f404bea215 in /      
# Tue, 01 Dec 2026 21:51:21 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:51:21 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
COPY dir:59dd8135599a886c85206c40d41a603c1c8f9379ad96d1d72514fb6a2053d5e3 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:51:22 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:50:59Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:50:59Z" "architecture"="x86_64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:50:59Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:57:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:57:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:57:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:57:44 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:44 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 02 Dec 2026 19:57:48 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c6161dcfb365024fbfbcda265343d562d6f821c78dd8e7aeaeaf294893f6ff8b';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cd4e122c3d32cf0d4a19cf283ab06a99a0bf6694b7d11444c0ea046aaa17faa7';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='4bc1628ef796f26aa31b98698fb1d0a222b20e1c264665d4761646902855acca';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='2edef9e4f81ec5ee426d023336d4cfbd7b4644e99884e7a73a6a867b70b17acf';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:57:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:9c13e916709c57f1c3ce268f6b3b5c08e68568486efa51249873955d6bfbb47e`  
		Last Modified: Tue, 01 Dec 2026 23:16:38 GMT  
		Size: 34.9 MB (34944513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e23e115aaed8d5d15362f8148c52b8a768de710dd5a31087c17accd41fae6d9d`  
		Last Modified: Wed, 02 Dec 2026 19:58:04 GMT  
		Size: 38.0 MB (38037186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6043b994f26a00d5970be04f0f70446cbd9292745890197d1d0a503ab46b73e`  
		Last Modified: Wed, 02 Dec 2026 19:58:05 GMT  
		Size: 63.0 MB (62980172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af1d1036cc1fece299a253c4ddc522a518656873bf01641318ece689d1bfb3d4`  
		Last Modified: Wed, 02 Dec 2026 19:58:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7cc40c66cb87e3f6b58ec8a647e66b0d0434274c5201c42ffd564776959ab2`  
		Last Modified: Wed, 02 Dec 2026 19:58:03 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:36cc8e52b74b3da90888df161d5f470bd93fdbab236eaa72a075ec2d9edcdfe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3722262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96aecae5435a1041a276c866edebf645dc0e1702e48bdebee445638b7f2e0907`

```dockerfile
```

-	Layers:
	-	`sha256:ae8cee4f6ba9081ca0d21d4e0ba7eb80178865ae6bea04e4d456334836434600`  
		Last Modified: Wed, 02 Dec 2026 19:58:03 GMT  
		Size: 3.7 MB (3701884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d15b61edba44e4312e6c02a0f861eb1223ada419e9271ff7a3ca3007609ba262`  
		Last Modified: Wed, 02 Dec 2026 19:58:02 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:ba6976ca2f4ceaa1d317b6fdad9712c45b9200a2da6be27a8681f039e3f23164
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.0 MB (132959326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da2c53a8cd4fd77c56ef9fb4954342f949689a7183085f8192b4cd57fe21f91f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:54:03 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:54:04 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:54:04 GMT
ENV container oci
# Tue, 01 Dec 2026 21:54:05 GMT
COPY dir:5c9ebe77b96621f6c0cc6168f476be13d486b70d1dcd9eba590240ce72374d5f in /      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:54:06 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:54:06 GMT
COPY dir:668c338d7742c7bbddb2ef0bdaaf65702d0bcb3da08f8e31ca6efe3d51dd6474 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:54:07 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:36Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:36Z" "architecture"="aarch64" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:36Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:54:59 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:59 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:59 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:59 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:59 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 02 Dec 2026 19:55:27 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c6161dcfb365024fbfbcda265343d562d6f821c78dd8e7aeaeaf294893f6ff8b';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cd4e122c3d32cf0d4a19cf283ab06a99a0bf6694b7d11444c0ea046aaa17faa7';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='4bc1628ef796f26aa31b98698fb1d0a222b20e1c264665d4761646902855acca';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='2edef9e4f81ec5ee426d023336d4cfbd7b4644e99884e7a73a6a867b70b17acf';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:55:27 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:55:27 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:27 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:b9841cef3ad91213ed1509f63da3d56af683d1c66e48267f279d280ebb627185`  
		Last Modified: Tue, 01 Dec 2026 23:16:44 GMT  
		Size: 33.1 MB (33123955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96951af4cebc16c7dd9f6d3721961ca2a8357d3aa6fa202a9d177a83e011e503`  
		Last Modified: Wed, 02 Dec 2026 19:55:17 GMT  
		Size: 38.0 MB (37973801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7de50490dba329c5178cfbe7f517a358893c3feef1b714d97c051e77d05a527`  
		Last Modified: Wed, 02 Dec 2026 19:55:44 GMT  
		Size: 61.9 MB (61858971 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa789e1a9936a35e260cf604b40427d5ef8f4e5c67dee8306fec39c0b97e9af`  
		Last Modified: Wed, 02 Dec 2026 19:55:42 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e9b0742db8c9479db6dd3cc23baf119ee9cd20ce409bf9eaffcb5345daab4fa`  
		Last Modified: Wed, 02 Dec 2026 19:55:42 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:21422e85f82a53372733ab0c589e337ebc9733223f044ceb564ef2e387953a73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3721777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bd9d4456555dd6facd6697bfdcd69b018be610f052698863e5ecef6ea9d9395`

```dockerfile
```

-	Layers:
	-	`sha256:0ac2a0a0d3f1060f2eb03c4c41b70c67ea8bfd3e160ce4b85d8d70f19682b4d2`  
		Last Modified: Wed, 02 Dec 2026 19:55:42 GMT  
		Size: 3.7 MB (3701295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f4e73b03d11e14c5b01268aea95754603ee2bb57e10ed01a6170bd2174425f76`  
		Last Modified: Wed, 02 Dec 2026 19:55:42 GMT  
		Size: 20.5 KB (20482 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:fde555ab4a20b1850e86479c2c848e7ae5cd1d3530befb244fdbe76e3b0f434c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.7 MB (139725089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49347e6607c82c456ee15f03d358efc5366b5e61e17ccf24e6a67e74b210766a`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 21:53:48 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:53:49 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 21:53:49 GMT
ENV container oci
# Tue, 01 Dec 2026 21:53:49 GMT
COPY dir:3d169610ce6051919892d1121cd4ee52e800fa36a72f41fed23eda566324771b in /      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:53:50 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:53:50 GMT
COPY dir:10b39355cbba5b15ecc6a5ac37eade20e60280a20d8393da72b2f9185db3141d in /root/buildinfo/      
# Tue, 01 Dec 2026 21:53:51 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:53:20Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T21:53:20Z" "architecture"="ppc64le" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T21:53:20Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:53:01 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:53:01 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:53:01 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:53:01 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:53:01 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 02 Dec 2026 20:01:27 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c6161dcfb365024fbfbcda265343d562d6f821c78dd8e7aeaeaf294893f6ff8b';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cd4e122c3d32cf0d4a19cf283ab06a99a0bf6694b7d11444c0ea046aaa17faa7';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='4bc1628ef796f26aa31b98698fb1d0a222b20e1c264665d4761646902855acca';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='2edef9e4f81ec5ee426d023336d4cfbd7b4644e99884e7a73a6a867b70b17acf';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 20:01:28 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 20:01:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 20:01:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:38e5b6a9d77e9897425be0b851cfd9a2e8e6fa5ccb52239472a1d9eefbeb8335`  
		Last Modified: Wed, 02 Dec 2026 00:22:21 GMT  
		Size: 39.1 MB (39132393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8a21adb36df8e01dac2e8ad633a7b507e403742e0fe41f2062579d4efd71e10`  
		Last Modified: Wed, 02 Dec 2026 19:53:53 GMT  
		Size: 39.8 MB (39817318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e56369c3f3488bd9bf98035832859ce9a95bf646fe3c7e85171048308d0ffe6`  
		Last Modified: Wed, 02 Dec 2026 20:02:07 GMT  
		Size: 60.8 MB (60772781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db6704b70d0e43237c67e97db39a50bc0d507583c79b3694ac4b0769a09db17e`  
		Last Modified: Wed, 02 Dec 2026 20:02:05 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a2941d0946c591d6dae11ce2b6564b25dc6ef72dc78bde2a6e21baca364de11`  
		Last Modified: Wed, 02 Dec 2026 20:02:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:4bd35040a7ab7a6b03e83a1184e7e0e91add24233d38cb9e6565690d3e07c98e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3709170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dd1d2657b3b2346c76d031df1552b6d18b37bb2821a6a07a35cdbc497125075`

```dockerfile
```

-	Layers:
	-	`sha256:0bfedf44cf4374d1a1a0902eae448398ab1692c6fdb9aad2ee235c3d2214bda1`  
		Last Modified: Wed, 02 Dec 2026 20:02:06 GMT  
		Size: 3.7 MB (3688762 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33ac45c001d19e7e8b4bffa64cf9304f407b6143f909be65353435c106566884`  
		Last Modified: Wed, 02 Dec 2026 20:02:05 GMT  
		Size: 20.4 KB (20408 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:25-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:6f8a692a03403f3a99cbce3415ecce46a4691498fe03e352de5f3bc4c1f20747
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.4 MB (133373454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd58322ab8e86118007c1b9133aa29c1f3ce15d45b07799628e2025ca628a2e`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

```dockerfile
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 22:09:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 22:09:11 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 22:09:11 GMT
ENV container oci
# Tue, 01 Dec 2026 22:09:12 GMT
COPY dir:6a52084bfc1e4bb85737fddab44b6247a58524ad4c16afac34c4354c90b1c3b5 in /      
# Tue, 01 Dec 2026 22:09:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 22:09:12 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
COPY dir:2523dd4dac05ad808f9d47ed7ecdb83ae70f73e143126a1e6e7c91868c059e72 in /root/buildinfo/      
# Tue, 01 Dec 2026 22:09:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T22:07:57Z" "org.opencontainers.image.revision"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "build-date"="2026-12-01T22:07:57Z" "architecture"="s390x" "vcs-ref"="c458fd9f7f8471cc2c62318941d680e9dad2ee04" "vcs-type"="git" "release"="1796161733"org.opencontainers.image.created=2026-12-01T22:07:57Z,org.opencontainers.image.revision=c458fd9f7f8471cc2c62318941d680e9dad2ee04
# Wed, 02 Dec 2026 19:52:49 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:49 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:49 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:49 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:49 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 02 Dec 2026 19:56:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c6161dcfb365024fbfbcda265343d562d6f821c78dd8e7aeaeaf294893f6ff8b';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cd4e122c3d32cf0d4a19cf283ab06a99a0bf6694b7d11444c0ea046aaa17faa7';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='4bc1628ef796f26aa31b98698fb1d0a222b20e1c264665d4761646902855acca';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='2edef9e4f81ec5ee426d023336d4cfbd7b4644e99884e7a73a6a867b70b17acf';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jre_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Wed, 02 Dec 2026 19:56:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:56:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:56:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:f972bb9772590e5e6971ac90d8eae526e9fa9ea316842c5826251856145bede9`  
		Last Modified: Wed, 02 Dec 2026 00:22:13 GMT  
		Size: 34.9 MB (34863688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:646d8fe6c7fa928e1589ed9b80000802579c429d10b5020a80c8c94004ae8f1d`  
		Last Modified: Wed, 02 Dec 2026 19:53:36 GMT  
		Size: 38.4 MB (38436410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9424858c6f8c08d2a47915fc75173cb48baab0d6cb850ba84b3d9aeb9b054c1a`  
		Last Modified: Wed, 02 Dec 2026 19:56:47 GMT  
		Size: 60.1 MB (60070758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7bf5640d5ae6ccef2267b9e4395f6d7b5f1ab5d3d8dc1f94ec8087514a74b2b`  
		Last Modified: Wed, 02 Dec 2026 19:56:45 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a194244864a775e8f10c08247601ca04ee6ac912bf9e9fc7767544ff0b187f3`  
		Last Modified: Wed, 02 Dec 2026 19:56:45 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:25-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:c3385116dbf1e984aa7dbffdd7949f497365b594f1d39ff0de3651222d5addf9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3710385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db092c1c83007cce4d5c8562cca927c2ad8446f08e873413836ea56001f0458b`

```dockerfile
```

-	Layers:
	-	`sha256:4054e537e704869aa480a9d78d7d450d8db4a1b3dc336ddded204a4026bdf26c`  
		Last Modified: Wed, 02 Dec 2026 19:56:45 GMT  
		Size: 3.7 MB (3690007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:202df960eae6bdf90e4a87b8b6416349368de7ac03f1174944058f882eceed73`  
		Last Modified: Wed, 02 Dec 2026 19:56:44 GMT  
		Size: 20.4 KB (20378 bytes)  
		MIME: application/vnd.in-toto+json
