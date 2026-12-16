## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:268b61031df9f2df64eca05a16bba56daae015ee976f3c5baa469db7d682536c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:12aabe68a0fae57976a458e077173dae6450516a05316198ec85cfebaef19e42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.7 MB (438652725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ce166e52e385976f95a2469b0f0cc6e41a36e27d45b5fc474d8ef9d95da573`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:41 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:41 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:41 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 06:18:05 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:18:05 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:18:05 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:05 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:18:05 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:18:05 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:18:05 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:18:05 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:18:05 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:18:05 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:18:05 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:18:05 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:18:05 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c48fc54c6ef41c3b437afa4a01b50514871ac39cfc48673b7b0d7efc9313fa1d`  
		Last Modified: Wed, 16 Dec 2026 03:25:33 GMT  
		Size: 189.6 MB (189647902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e057a97fb639009bda642e935b51a6755de4969b45ab31f3500a6242c33e2e`  
		Last Modified: Wed, 16 Dec 2026 06:18:49 GMT  
		Size: 185.0 MB (185028646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853a8107bd5b595e66f2fa981409923fda8f5b3e4a91abd99fe923f3f7b2b916`  
		Last Modified: Wed, 16 Dec 2026 06:18:46 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4edac3caebb554f0d8cce42b48cf52fdb0f37934a1d046de32dd2741fbb2a85e`  
		Last Modified: Wed, 16 Dec 2026 06:18:45 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5dd2fed4ad63b7f43e4eab145df14c7f407adbfe9124ec1f253f5aa8be81bb1`  
		Last Modified: Wed, 16 Dec 2026 06:18:45 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:52146ec1e3a353a608070524fa1add27aafc205d8ee65b208a0d69a9927146e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6325545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27a50fc476095605a2296be2a992b93431f753d75a58f41cbf20e19ce6c5347a`

```dockerfile
```

-	Layers:
	-	`sha256:1d525e3311c3b40adbe333bcb4fd336261a1fff0029ea962489c5e7de4727b8d`  
		Last Modified: Wed, 16 Dec 2026 06:18:45 GMT  
		Size: 6.3 MB (6310029 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655f9f384a258f395e035e5a62d7a526cdca6d4160f7e47247b098c1bb92022b`  
		Last Modified: Wed, 16 Dec 2026 06:18:45 GMT  
		Size: 15.5 KB (15516 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:35c3d4821d26b7891837899736790fc40fb84124b9a1e20f6d331f40d1cfff94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **433.5 MB (433451977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44a80ea1783d956763509100363cef27804e35d0083baadef5584811c9b720ec`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:09 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 06:15:57 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:15:57 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:57 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:57 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:57 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:57 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:57 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:57 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:57 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:57 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:57 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:57 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:57 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3be8a58dcf13deaab799ae0c9f2592e4ea1e5b56da16c9b489ef164bfb51054`  
		Last Modified: Wed, 16 Dec 2026 03:54:02 GMT  
		Size: 187.5 MB (187535212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0a67530385020e5b7608056bbd1fba0f21dda6e6268c498a7af1280c272b39`  
		Last Modified: Wed, 16 Dec 2026 06:16:49 GMT  
		Size: 183.1 MB (183076683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b84ed33bcd14bc639d3ec9f365897d5f7642ffb3f60118f6d7d0512e88b4e5f5`  
		Last Modified: Wed, 16 Dec 2026 06:16:45 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ad682f74ac721ca3513848ead5a28c5b654bdc0613fde44cecb68099387d3c`  
		Last Modified: Wed, 16 Dec 2026 06:16:45 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0c60adb528a5303907eb7052cf41da889e4e4ee2b5a28b9be23e0ba2610d3a`  
		Last Modified: Wed, 16 Dec 2026 06:16:45 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:58a214575dbb6ea016197ffff854376e16087e92d6926f94bc938c163a89e10f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6324696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4379ad5684a45f9c1a812bfe62d588d0d65e64ab68d18155d36af7197142146d`

```dockerfile
```

-	Layers:
	-	`sha256:656c72724995cfcc6f99a3342e0350633a8fcdaca01533b24da5d7d1b0cd0bee`  
		Last Modified: Wed, 16 Dec 2026 06:16:45 GMT  
		Size: 6.3 MB (6309010 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b821233052b24e06592e0ad6f518d0bcb0870ce75e54d791a39354bc90693622`  
		Last Modified: Wed, 16 Dec 2026 06:16:45 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
