## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:11d4de2b739e31cae146ac829506f4b9cc38f9fac8ff8d6c98bf2dc9eee22a1e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:359ce059a1d9810839d79d195f5f63dc17441f12510a03e821e97dd8f10d8baf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **422.4 MB (422445488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1def56edb73e16160e82849a6d8ba3f2e3df1b4dfeec31800b4601e9a6a1724`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:41 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:41 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 06:14:45 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:14:48 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:14:48 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:48 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:48 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:48 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:48 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:48 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:48 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:48 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:48 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:48 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:48 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:48 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8bbe9a53dc23605afaa6d9dfdfa5ec5fac81455f0ffa4aff70f231d72750a0`  
		Last Modified: Wed, 16 Dec 2026 03:23:30 GMT  
		Size: 170.7 MB (170740720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dea7d0d3ef336e0d478a67ac27790bb2aee850289966bead483afdbc92e31374`  
		Last Modified: Wed, 16 Dec 2026 06:15:32 GMT  
		Size: 174.2 MB (174207753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77f3094904e74e0f6feaf32f45e1f37e1ac041045cf9961f54bb91595e126542`  
		Last Modified: Wed, 16 Dec 2026 06:15:28 GMT  
		Size: 13.5 MB (13520841 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94872f335dc13d5bcb76b56b3823d91f5aefe5de9fe5d603d990c1c8aa67a3d4`  
		Last Modified: Wed, 16 Dec 2026 06:15:28 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9d8455ca9b3f99b0462867b53dc260913ab8e65ea69bbf731be161fd65eb5`  
		Last Modified: Wed, 16 Dec 2026 06:15:28 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b55d0ad908734b6427065195b6ca3233a4c4ef00c31d291878377605da4c823`  
		Last Modified: Wed, 16 Dec 2026 06:15:29 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:afe9d01be25d53baf3aea5b8717b88b26ee9778f35740f6524667dffa79f9d4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6354268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f0fe8d7c87b24c11e0454d53194ef8e23c611ccaa0aaae9775230b47a485202`

```dockerfile
```

-	Layers:
	-	`sha256:bbed869b9d6875417cd3ca7298cde16538e0330a019e114b3dc6bc2cd5f6a920`  
		Last Modified: Wed, 16 Dec 2026 06:15:28 GMT  
		Size: 6.3 MB (6336969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f516ee5dac98e9e6960348b1ba6c3025c0d173ce3d6a84b9270be8f7cc37b19`  
		Last Modified: Wed, 16 Dec 2026 06:15:28 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:fdc75871ccb54bcbbdb6057f61466784ec7d7874f8d4525024d33ba59364b587
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **417.6 MB (417618788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db7bf7c895fc7e15bd65882b94d3c9c6d4a40dabbac71b83e691736b2aa13026`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:25 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:25 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:25 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:25 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 06:15:18 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:15:21 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:15:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:15:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:15:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:15:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:15:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:15:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:15:21 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:15:21 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:15:21 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:15:21 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:15:21 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de99809ed728c6414197b9ac333788fefa7757cf211dc10fc64bcdb0132af36a`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 169.0 MB (169032857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c35a493b0364ede061e378ced49ae06c02514181b476c5932bf41bcb36040881`  
		Last Modified: Wed, 16 Dec 2026 06:16:09 GMT  
		Size: 172.0 MB (171981479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16d1e0593275ee0621eafc2ef2f80cd2740b1e56e52cd75d644a772e8fdab679`  
		Last Modified: Wed, 16 Dec 2026 06:16:06 GMT  
		Size: 13.8 MB (13764370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e974e774910d14374a0c9a6c8aebff40c1d6bbdfcdb8bc1b60659ca4aec4b8d8`  
		Last Modified: Wed, 16 Dec 2026 06:16:05 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ece611b8e49cb4b416afb278aaf5d1221cb282098f51bb9a33cf9eeff96af31a`  
		Last Modified: Wed, 16 Dec 2026 06:16:05 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a01bc0acc9ada543d72d42524a97e161bddb7e397ee46fe73d83e82e9c369238`  
		Last Modified: Wed, 16 Dec 2026 06:16:06 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:dd1bb13de7db1bedc090d3b68d61efbed9408d5ae3be8c37a68337d4e3ee48bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6353422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8039edc273f145a3eb81d14ab84eddbb93dfb77e4ea7fdea4ebaf470cf22088b`

```dockerfile
```

-	Layers:
	-	`sha256:b02f5df2fe115d6fbdbe2c745bef1604e7d6ae67dbc4799b98d6b555f334567f`  
		Last Modified: Wed, 16 Dec 2026 06:16:05 GMT  
		Size: 6.3 MB (6335939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf94fef7ab64d9a33bdd5d05360062a30587a92318d8d2260180be012b5ecefd`  
		Last Modified: Wed, 16 Dec 2026 06:16:05 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
