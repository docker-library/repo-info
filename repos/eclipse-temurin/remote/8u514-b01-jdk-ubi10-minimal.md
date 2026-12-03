## `eclipse-temurin:8u514-b01-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:90fd7260add09307aebb874d6d5a5400de2f8f7c78acc7ad4d72776e25086d22
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:1742698d8297975db06112e72248a6b13c861e844dc6749e6ba8e67ab0806cd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.2 MB (128195022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db2689c90b666a9dd7f3e514c5e35db6cc8225435877b6aefc169e86e02304bf`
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
# Wed, 02 Dec 2026 19:55:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:55:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:55:19 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:55:19 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:55:19 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:55:23 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:55:23 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:55:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:9c13e916709c57f1c3ce268f6b3b5c08e68568486efa51249873955d6bfbb47e`  
		Last Modified: Tue, 01 Dec 2026 23:16:38 GMT  
		Size: 34.9 MB (34944513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a6f60884dee1fc9824142f194fcbc37d8297f721fc820ea7aa39fa8fc7e134d`  
		Last Modified: Wed, 02 Dec 2026 19:55:38 GMT  
		Size: 38.0 MB (38037137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e6059219f02d3308072483cbd33d140f391a7d139227f493086b0f38fb50b5f`  
		Last Modified: Wed, 02 Dec 2026 19:55:38 GMT  
		Size: 55.2 MB (55210755 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ce545a9b7d3b15b84854ec2676c1c317549adcb50893536507b4307a1b0f7a8`  
		Last Modified: Wed, 02 Dec 2026 19:55:36 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ffc778164b294789a6fc9d870e41612f991418b7e8f13c1942a2f63d9e07608`  
		Last Modified: Wed, 02 Dec 2026 19:55:37 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:4d1a6f090dbe97754dd1a5f9f4ec629c6791d0728efed89bfb05dc48f4462985
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3919188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:532e0ae9c820a4e8f272c516d955f613b0781c2dca329a1034b0c11010932723`

```dockerfile
```

-	Layers:
	-	`sha256:4f680ca78d735f5c5b219b333651b616d52ef48b1f349cbbadba21d1bce18495`  
		Last Modified: Wed, 02 Dec 2026 19:55:36 GMT  
		Size: 3.9 MB (3899149 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bd17c5fe232b152ed381763a5fe11bb1b8b49024b9ac15cffe622dc15a823a3`  
		Last Modified: Wed, 02 Dec 2026 19:55:36 GMT  
		Size: 20.0 KB (20039 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:669dfd3cbee75cc021edf9409ea404c54ecfc30fd915ecb3ab9fc1a09ffe9bdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.4 MB (125407335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f93a441be6ab2e06deae5917f5aca6d6fe27a1b4c64db886f840361a9dc83c85`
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
# Wed, 02 Dec 2026 19:54:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:15 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:15 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:15 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:54:19 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:54:20 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:54:20 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:54:20 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:b9841cef3ad91213ed1509f63da3d56af683d1c66e48267f279d280ebb627185`  
		Last Modified: Tue, 01 Dec 2026 23:16:44 GMT  
		Size: 33.1 MB (33123955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:678d51c38a334d9211c9acb8c2165599403e97549f45d4512ed4dce85deaf440`  
		Last Modified: Wed, 02 Dec 2026 19:54:35 GMT  
		Size: 38.0 MB (37973767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ec632bf0a43152a345a0e2730fb16cbb09af49cc6885427292974dda743cb87`  
		Last Modified: Wed, 02 Dec 2026 19:54:35 GMT  
		Size: 54.3 MB (54306997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3dafb898f104be8b8a9aed62d5c0b4d1ea9a0ffd6c565bf435981ab0847252`  
		Last Modified: Wed, 02 Dec 2026 19:54:33 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:042cd4b56f65ab0ca1d3f2c256debc736523ebd8981e4e50ac6395f64eec1588`  
		Last Modified: Wed, 02 Dec 2026 19:54:34 GMT  
		Size: 2.5 KB (2489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b548c255fba888fea4e20b11080127fbd50bc145f89465fc36049e51ac0435da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3919430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b231e67ee3699fcbfbd561034ef40334dad1feaf97d3b4fb8da271c13783909`

```dockerfile
```

-	Layers:
	-	`sha256:30ecd1acb648d4a5e749581bf19b3f693c70c841051f22973da6d75f7098a579`  
		Last Modified: Wed, 02 Dec 2026 19:54:33 GMT  
		Size: 3.9 MB (3899275 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1bff43f4e4822e84b980884b050fd5858eea079cfdf8d4af71f22c6be1cb73a`  
		Last Modified: Wed, 02 Dec 2026 19:54:33 GMT  
		Size: 20.2 KB (20155 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:27cb5daac037efe6f4e78ea79a1e14209c6747980c1a5f9987bc416819d408fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.7 MB (131659401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eebf00fba0c42bb1b3b260a142cc6dc87def1201ed27db151099e77990e51281`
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
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:53:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:53:09 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:53:10 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:53:10 GMT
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
	-	`sha256:734b9efeb8b273a2e49433630848825c8f21987098123ccb013eb262cfce184d`  
		Last Modified: Wed, 02 Dec 2026 19:53:54 GMT  
		Size: 52.7 MB (52707072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91407c3297eec36aa10d5a2e6cab91962e90a6c4d87d497888d671df9e9ccc9b`  
		Last Modified: Wed, 02 Dec 2026 19:53:50 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ed493b0a4602c4205bda8465ce0f0e977b9e54633231cb14cde405c4be30609`  
		Last Modified: Wed, 02 Dec 2026 19:53:49 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:dd1abf88657446cc710765a38268a0244d98232042b9e755d0b0ba49d231c50f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3906650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:088a6c37676ce2d5965f675991de1fb60e59e5af5d69011b57f9db22567b2a3c`

```dockerfile
```

-	Layers:
	-	`sha256:5466f88246bd72b948e127f92146485f0b5e0c8a4523d87a4e34a2f81ff7d425`  
		Last Modified: Wed, 02 Dec 2026 19:53:51 GMT  
		Size: 3.9 MB (3886576 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b5826407f680d9421b7354826e47d0c27bb600c8fdde723e130b6125afc2d4f`  
		Last Modified: Wed, 02 Dec 2026 19:53:50 GMT  
		Size: 20.1 KB (20074 bytes)  
		MIME: application/vnd.in-toto+json
