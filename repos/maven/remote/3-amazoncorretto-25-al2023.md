## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:0c2af2466c5316da4fc2998554fbe4fc0b026f442b8fd32f00446f38fba3579d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:17205039f40f53a02ce3072124f41a9cc8964b95e5dc8ddbec09a4f0dd1f9870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.7 MB (438703387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31af78803c0a72d2feac8e2d30a7dafc264cecd8339e46eee1e725c2a9a08baf`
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
# Thu, 17 Dec 2026 02:13:06 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:13:06 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:13:06 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:06 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:13:06 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:13:06 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:13:06 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:13:06 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:13:07 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:13:07 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:13:07 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:13:07 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:13:07 GMT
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
	-	`sha256:1209c3f1d80e15ce51c00f32da356068dd66c0f4a951ee47fb4fa1e83b8fe8b3`  
		Last Modified: Thu, 17 Dec 2026 02:13:55 GMT  
		Size: 185.0 MB (185029067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4bd723008957dafa96746f4e1af01fb4ea69fc4e5fd6f5363089a83b36e1cf1`  
		Last Modified: Thu, 17 Dec 2026 02:13:52 GMT  
		Size: 9.4 MB (9401490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e81c068fcc8732a37e79443ca78bb69fd07297394348dc44e78c42d87bc28a63`  
		Last Modified: Thu, 17 Dec 2026 02:13:51 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc8d3a1d61a409ddffe306d0d8842448cf59ca75f024a01d43d8ca8900ece534`  
		Last Modified: Thu, 17 Dec 2026 02:13:51 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:77d6297114c4b8d97c07942ed42f877a376a10fc1f217254a51825d418502feb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6325558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd7f5c6b9d39d17af1499cec8ba18f716df97f511eaa81784d50b2c61aa66578`

```dockerfile
```

-	Layers:
	-	`sha256:dec8f06d9cc083f6bce5ef03d5f07cbbec4223fc4da22a07bf656fdd847dd842`  
		Last Modified: Thu, 17 Dec 2026 02:13:52 GMT  
		Size: 6.3 MB (6310041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92b38c0a6f632f6b2f22d00c19b163b1ed1e6d5d7fdfb955462ea54ba24bd6f3`  
		Last Modified: Thu, 17 Dec 2026 02:13:51 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:d3ca0f86f35b2d9a37616e61e5a56f46986580b7d1396fa84197e44cb9f95cac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **433.5 MB (433502975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:049f85dcc20e547c074686516e1247c1860584835543e88ee4557831d7ec5e9f`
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
# Thu, 17 Dec 2026 02:12:54 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:12:54 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:54 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:54 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:54 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:54 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:54 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:54 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:54 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:54 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:54 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:54 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:54 GMT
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
	-	`sha256:7ad0aa20d349fab09c0ff704e5c8a47512f5f00fbda3a2cd26587908c4b4f16f`  
		Last Modified: Thu, 17 Dec 2026 02:13:49 GMT  
		Size: 183.1 MB (183077434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:646f232b05a1946c4dddf123c7797482540291db52b973c3b2e1dd152938d359`  
		Last Modified: Thu, 17 Dec 2026 02:13:46 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964c2ba8d7aa6cdce450afea78e346cdbe0f032b7af3fec272d4d0b714923620`  
		Last Modified: Thu, 17 Dec 2026 02:13:45 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df6aaca584ea64f515ec9439c2eb3e9e184a40a54861941165c057d9bd892aa7`  
		Last Modified: Thu, 17 Dec 2026 02:13:45 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:67abda84a2ebf7a08bf6c19ae5627af2651309a2f277ab1857d4c12aed952412
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6324708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:038c41e0355a594f95051722480946064e361d46e9924505ce7a9c031b91fc55`

```dockerfile
```

-	Layers:
	-	`sha256:176cef6d5a064a4d630641e763a0da68be686c53652e8c5803df405adc016e6d`  
		Last Modified: Thu, 17 Dec 2026 02:13:46 GMT  
		Size: 6.3 MB (6309022 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56c2fd421c2e11ef36963f9d533079b0b63b8cb7735b73f02f1c12515de15f14`  
		Last Modified: Thu, 17 Dec 2026 02:13:45 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
