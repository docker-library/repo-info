## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:3f754a1cbc5c043d847337a5bb7c3ff16824538c5f7c1bacfacfe37c15c275fb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:a6568dbd0714fad89b91c9ad18475b5243cf100884c37f9ffce1f1f71e56039d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **409.1 MB (409133783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32ba43312d49d8e4e76f975bd69c2c047b25854189b8545cb5153b8e830e4d59`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:29 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:29 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:29 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:29 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 06:14:32 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:14:34 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:14:34 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:34 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:34 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:34 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:34 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:34 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:34 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:34 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:34 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:34 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:34 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5009b06f7412f092e906c4bd0654f5630dab6ecbe34ff3f43c659da19ea2c41`  
		Last Modified: Wed, 16 Dec 2026 03:21:18 GMT  
		Size: 157.4 MB (157428727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f002378138c6ef923f52df977cc275038de8a9ae079d5e054698e0b4ee63b16`  
		Last Modified: Wed, 16 Dec 2026 06:15:18 GMT  
		Size: 174.2 MB (174207527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95c642ed74d41261508916d58a6b3f1f102d8180a1fbb8188dfe8bb8c3be9343`  
		Last Modified: Wed, 16 Dec 2026 06:15:14 GMT  
		Size: 13.5 MB (13521350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0051cd918efd14fac2289baa1df91473e6e3c37e61ecf24dbea25d3b6df39b59`  
		Last Modified: Wed, 16 Dec 2026 06:15:14 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93450bf62dd6f1546bdc5ab1411f2bbab7d6fd95f9d1ffe8d9c2b1cf14cbf804`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9713cbfa6dba1fce15ba100bf25ce8596e7d76262ff555e0065e63e0d4177417`  
		Last Modified: Wed, 16 Dec 2026 06:15:15 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e783e823d5a073027a99c2240f97361d42dc95f6558126f82c5d1f0d1be26f8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8831d86c74a8cb41224e810f6947530361bb7b3bcfd2d3caf906492fe8e18fd`

```dockerfile
```

-	Layers:
	-	`sha256:8a8a24f9092c6c2cd2835e5567918972548b8506cebfd7a82dbaddb438b365f7`  
		Last Modified: Wed, 16 Dec 2026 06:15:14 GMT  
		Size: 6.3 MB (6334543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c56e18701ee0f5f57dd931638d593c1054ef2284dc059faca92b5c8d215d19b7`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ceee3c7d067f665d28f93064c70856ef0cdb2d7091100bd78c0c9d7d0b8aff41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.9 MB (404878813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be58c5093000cb1a2b9ca086cf10f7000230096764f452629979b2d04f71cd80`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:47:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:47:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:47:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:47:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:47:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:47:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 06:15:58 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:16:01 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:16:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:01 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:01 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:01 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:01 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:01 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:01 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5990ced06b50d2a31b8ac114055219071d7befd8c3af79a341a3172b755b9b`  
		Last Modified: Wed, 16 Dec 2026 03:48:48 GMT  
		Size: 156.3 MB (156292760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014a85a7fe234002ceb09f7c52d3bb0bd5ae1ec5fb330830561b2394534f7e67`  
		Last Modified: Wed, 16 Dec 2026 06:16:51 GMT  
		Size: 172.0 MB (171980917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0000537895a80a7ca873b909b532f9251c35715773e06d20c787ffeedf8d435f`  
		Last Modified: Wed, 16 Dec 2026 06:16:48 GMT  
		Size: 13.8 MB (13765055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13ed4492a1befb7f2698a72e7473b2fd8e269a1362a2327ea16351b05af94cab`  
		Last Modified: Wed, 16 Dec 2026 06:16:47 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e020597693a933dddf755fa7f828299f42f22f3b8fb5140aa13df69c12ae601`  
		Last Modified: Wed, 16 Dec 2026 06:16:47 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21a83926f568e1414d9aa695a0c60419dfa9f48aaa8e90ee94bd7a2c5d44bbcf`  
		Last Modified: Wed, 16 Dec 2026 06:16:48 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:f3bbcfe6c7684c75a6a0b60038585b2f9a9dea278dccaab873e70573fc120b8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6350993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:302711cf1274f699346dc9c74ef6c211dff7607955d26aedd3ec1e7b7ba11d83`

```dockerfile
```

-	Layers:
	-	`sha256:39e865a497a79da007366681be603497c2ee18df6a6e45801e194ff8c409ec5b`  
		Last Modified: Wed, 16 Dec 2026 06:16:47 GMT  
		Size: 6.3 MB (6333510 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0717a2a71aadc53c6b0d2d2d9482bb6da86c62792b25944a5e1bf8d227dae840`  
		Last Modified: Wed, 16 Dec 2026 06:16:47 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
