## `eclipse-temurin:27-jdk-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:c8414876f766644446b3606763c3072688a80a5e803804493ecd924a16b51d57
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
$ docker pull eclipse-temurin@sha256:6a7e4d291f9997d89e3c714f66670fea46eec9bc3927add5618928aeca84f57b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.7 MB (166673417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9a2b2e02a0486f78b61904098f31f2f09edb32fa8ac69de23be2756689146d8`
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
# Tue, 01 Dec 2026 18:39:16 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:39:16 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:39:16 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:39:16 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:39:16 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 01 Dec 2026 18:41:09 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:41:11 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:41:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:41:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:ffe9628f44f92d3fbd6eb6d37ec2fdc5070b3677df264e1632311f6dce4746af`  
		Last Modified: Tue, 01 Dec 2026 01:29:49 GMT  
		Size: 35.0 MB (34984222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e699860ec4ab14285f04b347c710274b4addb0e55b37f438078424b25afc03`  
		Last Modified: Tue, 01 Dec 2026 18:39:35 GMT  
		Size: 38.0 MB (38036356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c9315893e1374f42d2d946f0d8a7a841eb7a3088235fcad6327941981df326`  
		Last Modified: Tue, 01 Dec 2026 18:41:28 GMT  
		Size: 93.7 MB (93650242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837c057bedff94160f3342558f1313beae5822d1a04646f442e790e92b64c15f`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836d57e596a8745f6811dd1ab37a28e6ae3c662a7dc1f404e820a2b891ab1187`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:9384ba6d75429c606ee01eeb6fa5a8f58ddfd9c7fb035f218f6e9c2dc5ba4fb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3763769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d583b77c4b521b815061aec8811501f6c78f4a986cefaa290a1ff0145230fdbd`

```dockerfile
```

-	Layers:
	-	`sha256:693476465b3a1e1fd2ff22df3e80721d9085c6746b887081232878a55b7e9f62`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 3.7 MB (3742433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bacb582fb50049275e92a66ecceb394b111de4dd75341cccdba54f1e6b6c1ee`  
		Last Modified: Tue, 01 Dec 2026 18:41:26 GMT  
		Size: 21.3 KB (21336 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:61c96f10812cc29609bb32e191058a6beb68221a5649e7febd99c4002d8d835b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.7 MB (163701252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3583de08b04c5afecb4bbfb1271f88fc95e2d0b98c350b6529b522fe0ef25b1`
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
# Tue, 01 Dec 2026 18:37:44 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:37:44 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:37:44 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:37:44 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:37:44 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 01 Dec 2026 18:39:46 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:47 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:47 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:47 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7c6153e3c74a04c1030ee1e9ccc9d64fd7ddf77dc403175150b4e4abc6017418`  
		Last Modified: Tue, 01 Dec 2026 03:19:02 GMT  
		Size: 33.1 MB (33075627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e238cf7fa4f15de2344f1b418b0b98b059a55bb852c0c52066ae43e4e33153f1`  
		Last Modified: Tue, 01 Dec 2026 18:38:01 GMT  
		Size: 38.0 MB (37959007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:610fd75745b78457ceca4cca30963c0ec109f9fdb5cf190c713273d7b317203d`  
		Last Modified: Tue, 01 Dec 2026 18:40:06 GMT  
		Size: 92.7 MB (92664018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c7c0f573dd39cc4574e30fe950ad074ae2ba1649f2f3375795ae5b7a8412027`  
		Last Modified: Tue, 01 Dec 2026 18:40:04 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b79a8a84154f591efb665db2300c54e05b39c47e638e444074a2f790e127b2d`  
		Last Modified: Tue, 01 Dec 2026 18:40:03 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:98c2b12ae334107adb1e7efd454bf6ce46513daec90cdcc7db84ee72a4624f16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3763309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e983e163bb97058e7eaec38425cfdbbd9c4b113469529b1bf51603ec5483299`

```dockerfile
```

-	Layers:
	-	`sha256:a0dbb376b7f16a85936870ff9a56dc69adbe99db2e6d43f67bcc314fb88b7ba7`  
		Last Modified: Tue, 01 Dec 2026 18:40:04 GMT  
		Size: 3.7 MB (3741856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21cda525d52aab9f72ae52bc356113ab19e7c013736a8bd1762feda3cc606298`  
		Last Modified: Tue, 01 Dec 2026 18:40:04 GMT  
		Size: 21.5 KB (21453 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:860276b740ec341411a4f583b3f6dcc56426a2660f5427fcdf9e08b37e7ef28e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.9 MB (170875317 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c86febab97b7e2a120dc3bb8f5a51c6f419efb4c110c1a20f4b127291b72d2f`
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
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 01 Dec 2026 18:50:32 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:50:36 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:50:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:50:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:50:36 GMT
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
	-	`sha256:302e78a512ad7f4424c0eca62fddd01d95e4531bdc77f50ccfc4842be5f69735`  
		Last Modified: Tue, 01 Dec 2026 18:51:13 GMT  
		Size: 91.9 MB (91934210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2da26d3508285afa1a8a465b645f2529ac655d26ef9403bec565a75930f0325`  
		Last Modified: Tue, 01 Dec 2026 18:51:11 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c0332e12cdb56b008322b0563b65603d2d7c44f6e11850d66ad748ea7e23fca`  
		Last Modified: Tue, 01 Dec 2026 18:51:11 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:592874ae8dc5b671ffea5da56baf6715a8f29c359b80e71dbebf3e6c34487b52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3732713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c2ffbd5f8e138c8d3ee0c508b3ec2faeaee58884216ecf23edfb3d2056fdc29`

```dockerfile
```

-	Layers:
	-	`sha256:24988c10f30810dbc2f4f3c3d509c0ef773969ca6549af1cf069cb1b8573adf1`  
		Last Modified: Tue, 01 Dec 2026 18:51:11 GMT  
		Size: 3.7 MB (3711340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6aff05dee6cc70a89b366aca628e097ca174c488df4b5d0325e4c615afc54580`  
		Last Modified: Tue, 01 Dec 2026 18:51:11 GMT  
		Size: 21.4 KB (21373 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:27-jdk-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:5044db955e0b7bf75e8daf67bda4eb1241bf0d70de874adcdc64722c3cc02e85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.3 MB (163303319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:475b1964400e5d1a8b4ed9dc44c4fcc5249fcdfa41918f6d5a5f319f12d5fec0`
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
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Tue, 01 Dec 2026 18:39:22 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:24 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:24 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:24 GMT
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
	-	`sha256:0992f8162c15bab74aff7954022d1d1986efecb743850020b2e6305577810d15`  
		Last Modified: Tue, 01 Dec 2026 18:39:52 GMT  
		Size: 90.1 MB (90078636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afd6d568e79d58ce6b19505350f5ef47eb03ee4b64c0340635db493ea12254f6`  
		Last Modified: Tue, 01 Dec 2026 18:39:50 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b2704384b4a6d912743956815a8a83a31f4c4314ea684ebdd1c497169496415`  
		Last Modified: Tue, 01 Dec 2026 18:39:50 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:27-jdk-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:87c5382566df0327b28f1606c7fdcbcfe3561a710f155097204dfe71acac9e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3732685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fe7196ee3da47a612e42c74a7d4b46d0f9eb04f4a8467eb2d97375fcbe33703`

```dockerfile
```

-	Layers:
	-	`sha256:140d09be99862b7a414e5c6664f83a274e72f8b121174c8f8ef103b0c96e8952`  
		Last Modified: Tue, 01 Dec 2026 18:39:50 GMT  
		Size: 3.7 MB (3711348 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bde18db7d3cc4db39d030c9f5da5095af94696d27a83864a82b85249bd6edbe1`  
		Last Modified: Tue, 01 Dec 2026 18:39:50 GMT  
		Size: 21.3 KB (21337 bytes)  
		MIME: application/vnd.in-toto+json
