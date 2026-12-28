## `eclipse-temurin:11-jre-ubi10-minimal`

```console
$ docker pull eclipse-temurin@sha256:381e2fdde42326d61612f73ff1c6a2b0966d20fc186ed2e9858d1121b7d20498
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

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; amd64

```console
$ docker pull eclipse-temurin@sha256:d66dba7f46649280b5a458c4b8f1df327c6a74024800b46371efc68c34762027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **101.8 MB (101786341 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cfb8cd1538e981af427b969e9812529097704c6f3b5855c86b866d4bddd31d0`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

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
# Mon, 28 Dec 2026 21:49:02 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:02 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:02 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:02 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:02 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:49:49 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:ced1ca398d72f65863e4b06485edfdec687296431ed4471452505c5e70d07589`  
		Last Modified: Tue, 22 Dec 2026 18:10:45 GMT  
		Size: 35.0 MB (35020897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6785b7f20bfdaf7bba5be6c264fd438613f8af9f8ea3f7da636b42d532bdc327`  
		Last Modified: Mon, 28 Dec 2026 21:49:40 GMT  
		Size: 22.4 MB (22391003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30f9fe779e6a1b533797a40e162eaeb2adef06b699b28a243e635a7cbd92cdd3`  
		Last Modified: Mon, 28 Dec 2026 21:50:24 GMT  
		Size: 44.4 MB (44371842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da5b4ec970348bb06bb5747f7fbb3c0f7bd9132934f578be7f06c56ce8047e3`  
		Last Modified: Mon, 28 Dec 2026 21:50:22 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecb5771a8a83733087bdc1035bca20a6d75881ad86cd3e709442f13327c598b3`  
		Last Modified: Mon, 28 Dec 2026 21:50:23 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:7f8ffeab0d0d66282f748167c2b9dd3d094fc37cf0043cb180bcd9ecc07d7cbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3021068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2068f65cadb64e3eecfd71970a7f3fc465f55efb53588c28a0d28d52106d4bf4`

```dockerfile
```

-	Layers:
	-	`sha256:64026efba7047b362d593e9bb1528e03102a1c1cb885d377ee85a4c27cda6f57`  
		Last Modified: Mon, 28 Dec 2026 21:50:23 GMT  
		Size: 3.0 MB (3000666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:38ebb89646c586f2c7f4fced39d16c93277c1e0bdbaecfc31e5326ddcd7f13ba`  
		Last Modified: Mon, 28 Dec 2026 21:50:22 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; arm64 variant v8

```console
$ docker pull eclipse-temurin@sha256:03942edfa4579d8923df8fe93b9f5cf6410c92c65c83026be9f06efac44025ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **98.5 MB (98512052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7e5bfa368722e8bbc669cd63a7bc64449cebdc1ac58172d5d7892112302c8e2`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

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
# Mon, 28 Dec 2026 21:48:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:48:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:48:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:48:24 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:48:24 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:48:27 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:48:28 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:48:28 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:48:28 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:e2ea104ebf35a43122df6f9e7a57a388e00dab29820d57763f5fbf61a15707a6`  
		Last Modified: Tue, 22 Dec 2026 18:20:21 GMT  
		Size: 33.2 MB (33179748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01892581c84a7b34db40311c040071f2c48a07da3a53deef1c3126d4bf641c5c`  
		Last Modified: Mon, 28 Dec 2026 21:49:09 GMT  
		Size: 22.6 MB (22644278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86efe5f5cc5efa38bbfcab0f9c6c6925691143ece03fb4a48c6f02f3a96e547e`  
		Last Modified: Mon, 28 Dec 2026 21:49:09 GMT  
		Size: 42.7 MB (42685426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df596f925168d28ff7c3ba5b26bdf3f21cc2b7e3ef03f40d81bd6ec390ba609`  
		Last Modified: Mon, 28 Dec 2026 21:49:08 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9704c276fefac7b6150e3e207b41de1864cf48cd1d0907138954fbc27e8d6565`  
		Last Modified: Mon, 28 Dec 2026 21:49:06 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:6459f05d4dca78f01e8e3e14a7904e2bdd23c8a2cf746a313116c9f5302a0af7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3021204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dda2ddd6723b7f0794b2233f946b00ed28ce3d6d43c72dc9abcc28c8668b3de`

```dockerfile
```

-	Layers:
	-	`sha256:3db18e8aa69a1ce40260cab5463203bb122ec43b3d236193d92dbacda428df11`  
		Last Modified: Mon, 28 Dec 2026 21:49:08 GMT  
		Size: 3.0 MB (3000698 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba50701198ba20dd621488318799e64183f82e3c30aca12edd76e879d4dca044`  
		Last Modified: Mon, 28 Dec 2026 21:49:08 GMT  
		Size: 20.5 KB (20506 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; ppc64le

```console
$ docker pull eclipse-temurin@sha256:f2600c6e14a6df95655297436078fcb9be98165c79f939238ebed9bcf3348adf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **102.3 MB (102308883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b80153542c7a6582da8a41f951e918243f73812d2f7a5ac2498f6d8109fee2e`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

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
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:49:48 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:49 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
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
	-	`sha256:3c0f66c3e3dc1b92bd6062884d421d26d4e71088038fe95777d61c198059854f`  
		Last Modified: Mon, 28 Dec 2026 21:50:56 GMT  
		Size: 39.4 MB (39440934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da5b4ec970348bb06bb5747f7fbb3c0f7bd9132934f578be7f06c56ce8047e3`  
		Last Modified: Mon, 28 Dec 2026 21:50:22 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:309697852b31b2eb5d799cd0b6612a55aa0ed859472c6c56e60384fa72535d14`  
		Last Modified: Mon, 28 Dec 2026 21:50:52 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:e9523c487985a9a18711850a8193fa692042d0ea231d279a3dae948da6660f45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3015527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d135b4ea9df9a04c59dffd255c4ca33dc06cc8ece6753f9baa8250bf4deab87`

```dockerfile
```

-	Layers:
	-	`sha256:2617906b537cba18269071e71a57052d4b13466cc18a6071694b5c3cbc9b983d`  
		Last Modified: Mon, 28 Dec 2026 21:50:54 GMT  
		Size: 3.0 MB (2995095 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f7a73bc10f4750885f53d2e133ebb73ca5e7f07cdd370cf806981bf8656190a`  
		Last Modified: Mon, 28 Dec 2026 21:50:54 GMT  
		Size: 20.4 KB (20432 bytes)  
		MIME: application/vnd.in-toto+json

### `eclipse-temurin:11-jre-ubi10-minimal` - linux; s390x

```console
$ docker pull eclipse-temurin@sha256:6fda59a518903084ac417e32a13ac12e854fb78fb3e0f0efedd127788cee6fd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.6 MB (95630340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7a92d5e26e7367e59d1aa2054eb551a891afea6d1e08fd0bebe58cb844fd194`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`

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
# Mon, 28 Dec 2026 21:44:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:27 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:27 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:27 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:44:32 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='f4e3f4c65854641062d33948ac4b6d9462ca24011a5a7fd118f14c8b016b60fd';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='caacc20477e91bbc2d66ca53eba8ef4e7a4a26e2ed10d0fddcd76cc0765860ce';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='fd09d70bc5902d2fb24532a9e6988459d545b5b921ae90c3c9b0d6b222eb2787';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='e32167b352a56497b0ac401409321c00948e0a4131d9d1f92abf0f901e7bf62d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jre_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz; # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
RUN set -eux;     echo "Verifying install ...";     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
```

-	Layers:
	-	`sha256:67047921b1262718a79a4b71e75377955583cb94fb6e8694ddf19010d7c92aae`  
		Last Modified: Tue, 22 Dec 2026 18:20:29 GMT  
		Size: 34.9 MB (34883967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a271c37f200c8e6d43adae7cfdde970d3c6d3dcd142f0031658060d4c18aad49`  
		Last Modified: Mon, 28 Dec 2026 21:45:28 GMT  
		Size: 22.7 MB (22736822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d33e44192739009549e28c8dfa1c79db3c77d59e967c5d112dd17625a8c393`  
		Last Modified: Mon, 28 Dec 2026 21:45:29 GMT  
		Size: 38.0 MB (38006953 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3aa8214c6100ed92ef9accb943d0b083d8aed670ce13da5a4976b03c16fbacbd`  
		Last Modified: Mon, 28 Dec 2026 21:45:28 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:943e0f63c8d6a082aa70eebd4f7777b592ca77dee8e6e1cbd93946217d56170c`  
		Last Modified: Mon, 28 Dec 2026 21:45:28 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `eclipse-temurin:11-jre-ubi10-minimal` - unknown; unknown

```console
$ docker pull eclipse-temurin@sha256:3f862bff54898d917f66750a5948df993207beb9d22226d9c39dbcc8d094cedf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (3016742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc3c8e9cc89addea8956fb4252b6a2f98d5ccd1f7ad113ad04be2edec0ac6952`

```dockerfile
```

-	Layers:
	-	`sha256:e0f48f9d0f38349cf53cd08390e59d14923bc47f1d0f075c79cc5a169cda25f2`  
		Last Modified: Mon, 28 Dec 2026 21:45:28 GMT  
		Size: 3.0 MB (2996340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba2255b30d6b3a051a344065509e4ea55cdc5d9b0c577528769c4e8ac8cf3f6c`  
		Last Modified: Mon, 28 Dec 2026 21:45:28 GMT  
		Size: 20.4 KB (20402 bytes)  
		MIME: application/vnd.in-toto+json
