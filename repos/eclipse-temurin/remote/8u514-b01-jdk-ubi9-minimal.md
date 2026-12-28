## `eclipse-temurin:8u514-b01-jdk-ubi9-minimal`

```console
$ docker pull eclipse-temurin@sha256:0f7fe9ba4735b56a49a58e070e1240054d2d35ec37767d47a0cec3f6367a29bb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:50017097159f33b68576a6fd6aa2d26b68f5325a769f41493bfbab1ae1d33982
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123522157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:492aa2670a29ebeabe9e08399198ecdeb9483e435ba26235cb963c7ed34502c0`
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
# Mon, 28 Dec 2026 21:49:07 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:07 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:07 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:07 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:07 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 28 Dec 2026 21:49:11 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 28 Dec 2026 21:49:11 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06e855fac1ed5d37d708fd2a0337def2df06a300ec4af6cdeb66c140064ce07`  
		Last Modified: Mon, 28 Dec 2026 21:49:50 GMT  
		Size: 27.7 MB (27659274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc6c6cef30d8dd2dab3197d6bc8d3a64a7b2e01c739db467ee9aa420d43361a`  
		Last Modified: Mon, 28 Dec 2026 21:49:51 GMT  
		Size: 55.2 MB (55210723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca0ac7c5bd3959b82fab140737d78bb7f3e95de292576386a55a37f7ffd6b65`  
		Last Modified: Mon, 28 Dec 2026 21:49:49 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9fa108184e2614ef4642ac4fa6184145279ce9960b915d7f54d2a537225bc6d`  
		Last Modified: Mon, 28 Dec 2026 21:49:50 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:b6fef69be53715cd139cc9f7aa0f77adce4c33d5f69428dbc88eb253bd83a4a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2675782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32f2c4da797582e6452b8e25befd6e33b28a36b3a516e93ca44e7e2689f67c9d`

```dockerfile
```

-	Layers:
	-	`sha256:1bea9ec8e99efd6805269dff16069564c5120ad8405adb9dc643b521990aff12`  
		Last Modified: Mon, 28 Dec 2026 21:49:49 GMT  
		Size: 2.7 MB (2655909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89c44a0833f54029a55d34bc0b51db9197a733f5ed0f80fd7e8827ee2325a8e4`  
		Last Modified: Mon, 28 Dec 2026 21:49:49 GMT  
		Size: 19.9 KB (19873 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:d7e10dec5672a46f673ebe5cec750ae1d2f0b903cc5cc9c9437935668f6a4bcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.2 MB (121183641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79a3050db962fe141fc8340f4c8dfde064b18bc8ca63fde6fa3053a29b409c8c`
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
# Mon, 28 Dec 2026 21:44:51 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:51 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:51 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:51 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:51 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 28 Dec 2026 21:44:56 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 28 Dec 2026 21:44:57 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:44:57 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:44:57 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f59b8c0e7ce561f4242009650f399c498e5cfa16051091bc44cd0d74ecf1cee8`  
		Last Modified: Mon, 28 Dec 2026 21:45:56 GMT  
		Size: 28.1 MB (28095476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:201f62fd17abb7abe7ebb6489784f5fe7e4915b29f8ffe21177a367c4dd476d3`  
		Last Modified: Mon, 28 Dec 2026 21:45:57 GMT  
		Size: 54.3 MB (54306993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c438212679df8547a77e369ea495656f76732e630e7ab2416b3f26892b448993`  
		Last Modified: Mon, 28 Dec 2026 21:45:55 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:205a60fbdd16821afbb89f78617a1ac0243fe48066b828f734e591dab6f23adc`  
		Last Modified: Mon, 28 Dec 2026 21:45:56 GMT  
		Size: 2.5 KB (2492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:5e6881c23b816dfd6db98e3c4b6006f0f231f68e799987362b8342809a80c36e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2674186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7824156af78bdd751eb89e32e1545d53c304b8edc665f14465554603776870db`

```dockerfile
```

-	Layers:
	-	`sha256:6e5172da7405ae82f6115644bfa7843da94daf85db9973770c9072f547ffec8f`  
		Last Modified: Mon, 28 Dec 2026 21:45:55 GMT  
		Size: 2.7 MB (2654197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3cf340404df26599f181cf53ee6bf8ea11d6427ae65d2f356ba6d5cccde94776`  
		Last Modified: Mon, 28 Dec 2026 21:45:55 GMT  
		Size: 20.0 KB (19989 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:84cec251f0783677be76b2125c5b16654c1282f0971d489cbac8ad2dd6c28329
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.8 MB (127826618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c7fa6b0448decec52c85684548eb5358ea170cc5dd33f72d260f497b1dea2f9`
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
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 28 Dec 2026 21:44:23 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 28 Dec 2026 21:44:24 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:44:25 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:44:25 GMT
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
	-	`sha256:0266170f822f3a9e1b2319bb91927ed994c54c29094e95c980b0c65fa12ebec2`  
		Last Modified: Mon, 28 Dec 2026 21:45:58 GMT  
		Size: 52.7 MB (52707032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e058e767f9e89d5689662ac31d6dd993bde4c6cc2eaa3fb77fbda4c3d425d21`  
		Last Modified: Mon, 28 Dec 2026 21:45:54 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdee818ad58bddc6ff884ef086a0d7ec67bf97a84e70056d7153c7fe8d67a14d`  
		Last Modified: Mon, 28 Dec 2026 21:45:56 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:8u514-b01-jdk-ubi9-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:d54ab71ef95c376f4f21d09bc1775d36d136025484a83cfd5ca32b4153fddcc0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2672449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49720d40cca51e5890f9ea277494a6edf4b79a79a5790e4ad132de98cab743ee`

```dockerfile
```

-	Layers:
	-	`sha256:ee1dde122198112dd5ab9967e83add3f4d4801bea03cdc52285f31113e6f8450`  
		Last Modified: Mon, 28 Dec 2026 21:45:55 GMT  
		Size: 2.7 MB (2652540 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:940a28fafa54326220aaf47a581e1f27cd708dcc082ed910fde459931d5a3e54`  
		Last Modified: Mon, 28 Dec 2026 21:45:55 GMT  
		Size: 19.9 KB (19909 bytes)  
		MIME: application/vnd.in-toto+json
