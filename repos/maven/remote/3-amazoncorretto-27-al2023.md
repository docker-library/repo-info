## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:357676ced87c7408c74e227196315d5aa2691bad6e8cf066692b488715a84b0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:f4dadb443864f984b797bf1d46373856fbd7589e33c1d23448f6df25c2d3f936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **435.4 MB (435380295 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4da8e16ec27d5b7d4bd585772ee77df5048ab1c5bcba63832f5764ee4094e63c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:57 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:11:57 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:11:57 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:57 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:12:13 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:12:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:12:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:12:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:12:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:12:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:12:13 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:12:13 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:12:13 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:12:13 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:12:13 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13b26fd80b302daeb7b0e0384415e1b18433f3a1e1821642cbeb7110bc4644f1`  
		Last Modified: Fri, 04 Dec 2026 03:12:19 GMT  
		Size: 192.0 MB (192023206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aed92a91350b76938bbaf1beb7187265c2a744fc481ef0c3f14ab2c6a30aa83`  
		Last Modified: Fri, 04 Dec 2026 04:12:34 GMT  
		Size: 179.4 MB (179438977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e48525ba99bfb3ecdc962b0bd4470e4031e4eb440faf812a0384b8ab6aa54f2`  
		Last Modified: Fri, 04 Dec 2026 04:12:31 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29882d3b3bc3308b0d40ad906ae1b8940f87f642d32f246ad88d9f75fd86dbcf`  
		Last Modified: Fri, 04 Dec 2026 04:12:30 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56b5871da10e97a86040ea53161d81f92cd59ff895cadf55fcaa4edd8a9d871`  
		Last Modified: Fri, 04 Dec 2026 04:12:30 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8b8dbd7cff3be8058c1bb983beecd7ded5e74614197f1ec3aa5eeab1b7ac77fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:803b9bb9bd324aeca16037d93ac39cd7ca60c0eecc564cdb9f286ba83e3feeb7`

```dockerfile
```

-	Layers:
	-	`sha256:dce3afbce1fa05e25ad217f65936f1135f15be7d2b35349d1e1f5601ea0c3337`  
		Last Modified: Fri, 04 Dec 2026 04:12:31 GMT  
		Size: 6.2 MB (6215117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f88280e095bb08c8b7176e4108d3ab8193395c1967108290a9566784b659d91`  
		Last Modified: Fri, 04 Dec 2026 04:12:31 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:394172dccaa23ac6fc7e2ef51a0f233bfe7042dc23c3484cfa148dc70e2562df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **430.7 MB (430693265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0d20ecfe34f986654dfd944667537321b7a51e8c7467b776156c89ce2a1106a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:10 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:10 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:10 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:12:17 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:12:17 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:12:17 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:17 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:17 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:12:17 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:12:17 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:12:17 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:12:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:12:17 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:12:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:12:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:12:17 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a64c6f9fe7d3f5e58611a4788e21b03df35676252d2c9793c56bbe5aee9a2d9`  
		Last Modified: Fri, 04 Dec 2026 03:12:36 GMT  
		Size: 190.2 MB (190189658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1446a2bb3939253bf4de9d5592585cf3a2574a1dfe77365d8a746913beca742a`  
		Last Modified: Fri, 04 Dec 2026 04:12:41 GMT  
		Size: 177.7 MB (177701962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15faa7346371d54aa0982fcc286536a2c67a90e7f653ce66972e41af0637ff18`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 9.4 MB (9351266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:422deee4c52a8c077c7c075c898102ceedcf05057c36d3dac62abe9f2d966656`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76915ebe83023f682175f145168ba5c6c5031a2676aa1b801e6ca7bdd4739de9`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:39e22fb29c396ddb9f2915f399b6fc21f646da19b14ff13e2b5ae37d107012e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55695e09aab342a648d13187e91a1c7db4eab779cb5c76bc917db790e253e44c`

```dockerfile
```

-	Layers:
	-	`sha256:aca8c2b80f3f015805727a131da0b27a8110d6c1308dae468ea5e59ac6fed488`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 6.2 MB (6214136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f0d4f1a9b763d5b9b78a17e3c7c62f6a7d1320d476119839b00617bab72a8973`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 17.0 KB (17009 bytes)  
		MIME: application/vnd.in-toto+json
