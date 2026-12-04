## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:0fb6d782f8b31b704e51b5422d1db922f9934440e400660e4aad955c8598088a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:96af186f333df42d01eed3c6addf83f9bb8efff0aedbe87cd18272dbc490333c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.6 MB (399601117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:113ebcbb69d024f88d487229954ef3587efcf69326e72631772f1f4b1e6065e5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:53 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:53 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:53 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Fri, 04 Dec 2026 04:11:22 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:11:23 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:24 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12bc8f6308add674e5c5110520bbde9ddc837524a159fec1a4db04c6f39157`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 153.5 MB (153542891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a64d38cd2f9682f887ee2eb4004d274536604ec6af9d1bb6b7e25b4bd67b857`  
		Last Modified: Fri, 04 Dec 2026 04:11:44 GMT  
		Size: 168.6 MB (168616649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:032efd290666d0714a0472fc84022030aa09868224c64f7cb7885a8995c9064c`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 13.5 MB (13523459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d824df2483be984913ffdac6b794783b5b5cd7dabd476b48b86589600ae3960`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdde4f4799e333c95c09f64739ce586251405be116b1cbcac4c40ecd466d3653`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b1a28c8075a2f90fa9d5814f7f01928c23e3aa18eb1fe907d60a6cb17dd3dd`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:4a8789c049905d9b33b9542fe313255871c471d580dcf15981adc53d5ebe13b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9aa68a21af7c3779c4f0e50c27f9aa00e5a5091e811915b06ea9a0f978a42ee8`

```dockerfile
```

-	Layers:
	-	`sha256:e5e7c749c70d2523c610b826f52301615dbe21466f0f73dac5ae6a4dfe80212c`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 6.3 MB (6270987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f3ce3b14fc60306740ed7e2ca59b5cad1d1cdf6239ecb4e7fc133616981894a`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 17.3 KB (17298 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:603824f1489be50d74ff14d3bfc21923976f3c0a331bcbbb3fc5bf4cbf4c76f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.3 MB (395327741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8040bd4966608276548d5e1240fb9f21fe871c402b8deb06c18f098c7cef037`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:54 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:54 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:54 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:54 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Fri, 04 Dec 2026 04:11:09 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:11:11 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:11 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7871a7e8f9af6d2b828c83b3e0c093286ba237f9b4e954efa468576f33a387d3`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 152.1 MB (152132229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d72a4e15ebb24aefda888b62491c86f165af12091a6a8414c24dff4cf68f494`  
		Last Modified: Fri, 04 Dec 2026 04:11:33 GMT  
		Size: 166.6 MB (166628085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f77f358aadbcf7a0fbdf93227f46ed185cbb4cfb31c500c1a06adae42c4471a`  
		Last Modified: Fri, 04 Dec 2026 04:11:30 GMT  
		Size: 13.8 MB (13765770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e17d29968d86853a4f42c5f9182f6cbda1e57e83323eb146a884ba1ef8852e22`  
		Last Modified: Fri, 04 Dec 2026 04:11:30 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16c979335097c29dabe8abe0b0847968ad06a74e7b49cc8fc0d6d4c4f8e80373`  
		Last Modified: Fri, 04 Dec 2026 04:11:29 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:648d95ee20054559cea70ff26298ce88281584a3e4b32ae77dbc39b5088f8aaf`  
		Last Modified: Fri, 04 Dec 2026 04:11:30 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:b4caa2cbe2a5fc35ef940f4f30a4022fd34df4c4cb51b4479a2e87652049ce6d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cb8c98b503ad840193add1a2eca488aa339029de901cde0c3b0100042322770`

```dockerfile
```

-	Layers:
	-	`sha256:6fecd579e0c1eca5293715e4f82daa1aec9358e204570c6abe86a11bd881cf05`  
		Last Modified: Fri, 04 Dec 2026 04:11:29 GMT  
		Size: 6.3 MB (6270797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b659006d5e62048e7487f67ab3e47943319455a7b79332dfde9b597d86f91659`  
		Last Modified: Fri, 04 Dec 2026 04:11:29 GMT  
		Size: 17.5 KB (17481 bytes)  
		MIME: application/vnd.in-toto+json
