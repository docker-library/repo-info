## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:fc33b73b4a4daac0c52d908ce0435fc1753c8f7c3a1f6ca166deee60885d2fa5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:bb6c663fd8c423727ffb21a1355f8b0833609b08e3f718b90c16774cb7c09dbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.8 MB (369804750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35e67676048669864636558b86fd6fc2faa36493056a26095649dd9fd1b0ac0d`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:12 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:12 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:18:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 16 Dec 2026 06:16:45 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:47 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:47 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:47 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:47 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dffb6eab08fd006a7fd7f1e91a62b03d38245b3f82f62827617a43fdee2a3e2`  
		Last Modified: Wed, 16 Dec 2026 03:18:56 GMT  
		Size: 118.1 MB (118126297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252258d1c8eda0d592e91a746c7f8640701552b6265de786939cb8630ac7af39`  
		Last Modified: Wed, 16 Dec 2026 06:17:32 GMT  
		Size: 174.2 MB (174197462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22f61d9316323e6a6c35c9a8af693c71490864bd7c6aba73e41f422d74d3a7d3`  
		Last Modified: Wed, 16 Dec 2026 06:17:28 GMT  
		Size: 13.5 MB (13504807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c673ba0e157c6f66762975e5fb71c475c11b0671d6ca0a590958c61f51208a2`  
		Last Modified: Wed, 16 Dec 2026 06:17:28 GMT  
		Size: 9.4 MB (9351287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be79d70ff033442a0efb32b7ac0618af51ec6f24b740d16ac6645972295f1b92`  
		Last Modified: Wed, 16 Dec 2026 06:17:27 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c521a81d8b33134f3cbb137a35ee6104d0efaa828a63848766bce78bd97b178f`  
		Last Modified: Wed, 16 Dec 2026 06:17:28 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:26ce924ce79b2343a88e7eca8936c6c68bb62bc38556f1f57d7b717f66b374a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6745600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db30247f6c4c5ff3004707fbdcc87dcea0745f3aa5881542a210a2bc913d55f9`

```dockerfile
```

-	Layers:
	-	`sha256:54dba701be6d65876844f042ad051b83e6ea624d7d1984b8ac4be37fb1798afb`  
		Last Modified: Wed, 16 Dec 2026 06:17:28 GMT  
		Size: 6.7 MB (6728312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:122f4f87095bbe2cfefa158495bd4aaaf6f3d2e232f89cb2511038aef4d388ac`  
		Last Modified: Wed, 16 Dec 2026 06:17:27 GMT  
		Size: 17.3 KB (17288 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:fd2e6fd439d6872db4311cc0a9fd7bbb7e097d3badaaec052db02dce3bb2f6b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **366.6 MB (366575861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7f9d4ef7a3df13a528be7775351c75ba8aebe21f03d26c9b15978f5cddfaa6b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:22 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:22 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:49:22 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 16 Dec 2026 06:17:20 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:17:22 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:17:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:22 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90e15f3e8acc495a380fc8592497771e7204c0b3b8a231f28b542fabae69714f`  
		Last Modified: Wed, 16 Dec 2026 03:50:08 GMT  
		Size: 118.0 MB (118012831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4caa816db2b685c5c3ee3b73193af4ea7d50d3c989a98fecfaa337ae72d0c3f3`  
		Last Modified: Wed, 16 Dec 2026 06:18:07 GMT  
		Size: 172.0 MB (171975484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6157137a1f77175e414876b178e1c8c880202109ca50171e347e6451631741c7`  
		Last Modified: Wed, 16 Dec 2026 06:18:04 GMT  
		Size: 13.7 MB (13747466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc6f68f399160046510bc4d3a6016b5cd1ebf671bfce10cd158872d769239be6`  
		Last Modified: Wed, 16 Dec 2026 06:18:04 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08e11004464b05387e7b87abe4659a4dbdb827477a2eb11def735f40736f184`  
		Last Modified: Wed, 16 Dec 2026 06:18:03 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6111c10399f1e93a45f1239f105c34803c7f9b2ae7adc94892dba306176189b`  
		Last Modified: Wed, 16 Dec 2026 06:18:04 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:06490cc489d58f98344e6577cf0d281f3dcc347e70b7f0fea7f294fad965142b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6746074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbab510485341a9d6b56a7cbdb5988860ba739e780ef034a1f5e5e21d7b0f7ea`

```dockerfile
```

-	Layers:
	-	`sha256:4c964c69033658b7206e01f4d870c7af4e81d7a6107e6a53b7e658b187189890`  
		Last Modified: Wed, 16 Dec 2026 06:18:03 GMT  
		Size: 6.7 MB (6728602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9bae3953bbfcce3318cba90443db4bc1385f3da0ad62c3e644012442ae5d4ebe`  
		Last Modified: Wed, 16 Dec 2026 06:18:03 GMT  
		Size: 17.5 KB (17472 bytes)  
		MIME: application/vnd.in-toto+json
