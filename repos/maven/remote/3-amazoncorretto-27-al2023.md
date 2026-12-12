## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:0846eaf3051d49b641a91bd6c957982b2676f6e4de6efd10dfdb747be6259964
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:d108f43fad05e832993682381260d71cb73676d52cb073f80f6c4695fe1f440d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.0 MB (441025911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3dac08334d934d25d6063c2caaa45b66c7d8040b2eecc16a2f1d5d4898ca95b1`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:18 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:18 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:18 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:18 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:18 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:22:09 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:09 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:09 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:09 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:09 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:09 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:09 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:09 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:09 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:09 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:09 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:09 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:09 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c1071f386334f7918dd14e72a9f66087f87d0b1a61d261c41486a4bb8f7106`  
		Last Modified: Sat, 12 Dec 2026 00:11:44 GMT  
		Size: 192.0 MB (192023963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d344202b22750adf5858e8e89cb97ffc530efa39784105ca209a9dd006e3e262`  
		Last Modified: Sat, 12 Dec 2026 00:22:33 GMT  
		Size: 185.0 MB (185025767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:213a569e1fa2b6113273d8c7497dab06c7d0aca4e42a16204ac66662564bbced`  
		Last Modified: Sat, 12 Dec 2026 00:22:29 GMT  
		Size: 9.4 MB (9351281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d199fa6eae38c6f054cb5e13665a40151416d043d64cc4da34321b1a765848fe`  
		Last Modified: Sat, 12 Dec 2026 00:22:28 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7132ae100cc2e27b7c59d6cfcf66de93ee37cfe085ace7b75d2208faa0ec4c3`  
		Last Modified: Sat, 12 Dec 2026 00:22:28 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5ffe088bc26f3b7d9a9cb5f8c56ede4f1456eac73c90bed402c0d1f0b8a5fb62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0fce4d21fe7bcdfc17b8a1d04d44e253380365a5c1031b1e64c0721f5023cea`

```dockerfile
```

-	Layers:
	-	`sha256:dbe884869bf09cdd45bc79b5447fb96a9c702402088e02af043ae3406279d15f`  
		Last Modified: Sat, 12 Dec 2026 00:22:29 GMT  
		Size: 6.2 MB (6215203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ba60923f87baed0dee83873152ab2bae4db656e76e653f7a32215b8615cbda0`  
		Last Modified: Sat, 12 Dec 2026 00:22:28 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:583b0fc87dc9f64e92549dc81b180e0ad51fd8df0dbf6d4cf808f2cc3d6fdd91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **436.1 MB (436104257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8cfb1961c45cc8c1a5db2ac1f3d26c5e82b885d409151f867f475f32f9e88bd`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:19 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:19 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:19 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:19 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:19 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:22:55 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:55 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f968aa42f38d8e093dd366357af2df741779f72434b9fe58985682850329af20`  
		Last Modified: Sat, 12 Dec 2026 00:12:44 GMT  
		Size: 190.2 MB (190190301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24119a472d0e92aa15c50a61009ccd7289efe7e138c06df38513bd0ea232bf1a`  
		Last Modified: Sat, 12 Dec 2026 00:23:20 GMT  
		Size: 183.1 MB (183073873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc1f39dfce3b6422547ae916aa3b851d43bb4afa870addd48b4947f831015bd`  
		Last Modified: Sat, 12 Dec 2026 00:23:16 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cbb4ee857c15590105e7169f012b7f1e613ac5270a96900f20597763781e7d6`  
		Last Modified: Sat, 12 Dec 2026 00:23:16 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eefe799ea1198f00e1fcb2bf10ea12938d7f8d158ba63552974a5510de1359c`  
		Last Modified: Sat, 12 Dec 2026 00:23:16 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:ebf5c90ff97277a6d7c3a0fb58114dac6e100fea4b81f05cb786f0e79f898dd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d81ddc74c6fdc2e1216cba673b52d179539e94660646710dfd917d7a4d5e966`

```dockerfile
```

-	Layers:
	-	`sha256:5e64c032073024091ff6ac4c886d89f47d89bc851def728b7e37928bca0bb16d`  
		Last Modified: Sat, 12 Dec 2026 00:23:16 GMT  
		Size: 6.2 MB (6214222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fa2f9ab285855a20e2b8c8d039cdce120448d97473c66175be9b96d0b8b6ada`  
		Last Modified: Sat, 12 Dec 2026 00:23:16 GMT  
		Size: 17.0 KB (17008 bytes)  
		MIME: application/vnd.in-toto+json
