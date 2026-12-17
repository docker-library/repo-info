## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:aa30db02e803c5b4f999a3eff806a5f1a9daffef0a67ba4a5bc617ad52ba205c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:f80a9d6bf44dc95f8ba63d4adfacd9cc447a8e0acb4ea22852de266eebbdf34f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **422.5 MB (422495766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94552cf09e7520c88cf70cf9e414aa04806cb5ec6e7724b61c57b86ad1290c98`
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
# Thu, 17 Dec 2026 02:12:24 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:12:26 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:12:26 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:26 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:26 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:26 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:26 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:26 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:26 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:26 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:26 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:26 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:26 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:26 GMT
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
	-	`sha256:5590275c14e6451f6397f0a5cf407553c0544518ced18a2d530be450028d0dfd`  
		Last Modified: Thu, 17 Dec 2026 02:13:12 GMT  
		Size: 174.2 MB (174207820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77a67666f0e92a80fa440c3b2b84c33a4b6f7c62be538fcb9382a050e4fbed39`  
		Last Modified: Thu, 17 Dec 2026 02:13:08 GMT  
		Size: 13.5 MB (13520810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feb6763b3dd9e77a3494f41d53d813aaa4fc822acb1ecbff8d941f49cf1e3476`  
		Last Modified: Thu, 17 Dec 2026 02:13:08 GMT  
		Size: 9.4 MB (9401490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7896841a78ccf14602d028ce23a6a8035970cddeeafbc9c87def52c379c8bd83`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e02a1f8769981af908da769adbcd01f7bda7c482ce2a039e1a0bbb6200728893`  
		Last Modified: Thu, 17 Dec 2026 02:13:09 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:65497d99557317533cc76ec1280ab65178d0370a97a4f17ddfa206622930ef65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6354280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e85a1d6ec9b13c35c583837bd5fd7c41935f24b7ba778b46929d6ea9d2cfe6f8`

```dockerfile
```

-	Layers:
	-	`sha256:bfffeee3f23c80eb504fb1c5dfe91e2fb8dae58f79b9996aba08ac79ad55d3f5`  
		Last Modified: Thu, 17 Dec 2026 02:13:08 GMT  
		Size: 6.3 MB (6336981 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a372e9b4e6295b30273add3ebf830c4665f55154e229320c65eb1e6df88d2b35`  
		Last Modified: Thu, 17 Dec 2026 02:13:07 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:f1e70c007830184c6c7e0dadb14b3bec08662bc102e92860c474530a056547e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **417.7 MB (417669126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:162f67ea516bd8f1aa3b99c5173239e17ea000d9324fd718df7e71f0a553ed82`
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
# Thu, 17 Dec 2026 02:12:10 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:12:12 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:12:12 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:12:12 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:12 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:12:12 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:12:12 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:12:12 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:12:12 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:12:12 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:12:12 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:12:12 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:12:12 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:12:12 GMT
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
	-	`sha256:a4fa62380dc7e9899ece11c57164ecf6380f301153949994a3b4367aff9356d9`  
		Last Modified: Thu, 17 Dec 2026 02:13:04 GMT  
		Size: 172.0 MB (171981447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:917e08a0fd3c0242e90285032fc33b95659d8dcf6cc0cb902c4e12c4bdcb9880`  
		Last Modified: Thu, 17 Dec 2026 02:13:01 GMT  
		Size: 13.8 MB (13764493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d18358140ffcadfdacd0618c4ec7e0c2f6ae2736458d289ba2d9e4dd4173fa29`  
		Last Modified: Thu, 17 Dec 2026 02:13:01 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b93c2000bf3e96d1e08c59d6144a1a5d4c9684d5ead187c77202e116777e7850`  
		Last Modified: Thu, 17 Dec 2026 02:13:01 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8380bb1c5cfff7590ca777b7c60e848bf85ffcc7a6b20b9b361277ee2c3a3d84`  
		Last Modified: Thu, 17 Dec 2026 02:13:02 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:84485b571a0f1026669656c376b6d59a39fbb944e44813d58ce1bfccda35428c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6353434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83ff9dbde905b2f549ca2506547ec9800c3e85655a430a0a6de141fcb0f4ef3c`

```dockerfile
```

-	Layers:
	-	`sha256:e9c07939bb776bd850086db79299481b7e4a44df24c569fd441157048f62abdb`  
		Last Modified: Thu, 17 Dec 2026 02:13:01 GMT  
		Size: 6.3 MB (6335951 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:138b6c3294e7ee5ad22978b977acd6f0cdd2cc3987ff99494b869dd6a2c1e260`  
		Last Modified: Thu, 17 Dec 2026 02:13:00 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
