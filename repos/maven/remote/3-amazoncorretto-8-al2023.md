## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:3017a759e8c9c5d5ec97867503dd0fbc2c40f1563dcca207c2fd9a235da6717f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:ca7ebcfa1c4466abe400eac09b65e6c4967dc377de785778bccc779fd34a5157
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.8 MB (369804743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb55634525eb53b4ce055ccc3ff090d25281b815d607f41ec98b3d4810003b87`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:37 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:08:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sat, 12 Dec 2026 00:22:06 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:22:08 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:08 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:08 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:08 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:08 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:08 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:08 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:08 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:08 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:08 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:08 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:08 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:08 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bfb253f647566c423465194a50c1f5d2765b10f0f96cf991613c2dba466bf86`  
		Last Modified: Sat, 12 Dec 2026 00:08:57 GMT  
		Size: 118.1 MB (118126375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1afd5f66785425c8624ecff3fe4af448e356e03c5f87d6b039d483543657722`  
		Last Modified: Sat, 12 Dec 2026 00:22:29 GMT  
		Size: 174.2 MB (174197340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91f2cb41271cb8dcc8a0b997c7b4764779da1140fc91de2d392d33b6919145f7`  
		Last Modified: Sat, 12 Dec 2026 00:22:26 GMT  
		Size: 13.5 MB (13504854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91b7bb9198eb4fdc97bcd42df4b69ce2e5d02a61d629b656904bddd39be5e153`  
		Last Modified: Sat, 12 Dec 2026 00:22:26 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b1404c57c425ea07e41616a24fef5603a9da8e47dd3ae53438bce69483ff04b`  
		Last Modified: Sat, 12 Dec 2026 00:22:25 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0954e1f4a4a1f33de1cee3634a5468d494efee0f4f933395654ca58cc23a6271`  
		Last Modified: Sat, 12 Dec 2026 00:22:26 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:ac45234043ecdb0011c08ca6de58184e1c26be37343bb2da382d22aacc7bd226
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b94b8b29278299543fe6f10d0c8c1b3a5d54c04a8ea9ab465fbf71946c25e25b`

```dockerfile
```

-	Layers:
	-	`sha256:3c861f57d24c11c60f2dad20f0e7a09847695b8271471220c954c7b574561697`  
		Last Modified: Sat, 12 Dec 2026 00:22:25 GMT  
		Size: 6.6 MB (6622805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a35cb6ee0ef2cc736caac6930625f566af1caf0e3bc04075ed63afb4756bbfe`  
		Last Modified: Sat, 12 Dec 2026 00:22:25 GMT  
		Size: 17.3 KB (17289 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ffc670284f5868cfc57601f3471efbf5d2db76eff56a8b8be2d18cdfb1a7ef3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **366.6 MB (366575544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80af3088462bd323496745ebf2e346d5eee20e669610145a20066cda65e68677`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:38 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:38 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:38 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sat, 12 Dec 2026 00:22:59 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:23:01 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:23:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:23:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:23:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:23:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:23:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:23:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:23:01 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:23:01 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:23:01 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:23:01 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:23:01 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:23:01 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7540a33880e8936b4690b1d75c481092c222e28ec597506605ac4fa0c477483`  
		Last Modified: Sat, 12 Dec 2026 00:09:57 GMT  
		Size: 118.0 MB (118012581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eba49661fb6d96c13c24c91622efde95b8c7a4d9ce6d81f7da4f7ce509003e16`  
		Last Modified: Sat, 12 Dec 2026 00:23:28 GMT  
		Size: 172.0 MB (171975663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6ba731bfa542623c631a0b132e95d4cb59fa9202499e0bc5ade926e2083304d`  
		Last Modified: Sat, 12 Dec 2026 00:23:22 GMT  
		Size: 13.7 MB (13747218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b278fd7a56cc9ee84ca85be9e14b1452d55621034931769883a86610f7187f7`  
		Last Modified: Sat, 12 Dec 2026 00:23:22 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc24753304020e6b63fab780390ee816f83b337c5dfa45d582e9f583ee0555f4`  
		Last Modified: Sat, 12 Dec 2026 00:23:20 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b782f15991e16c601009cc065a77498f0535f5f5ce76627bbbf2d4b2dc66f69c`  
		Last Modified: Sat, 12 Dec 2026 00:23:22 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:2e1b1ff59381cd2c7e7cfe1d4acd4d39629770520a1370d2eeda48e2ad84151e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:521d2dea566726e49a22706c309956262db81535b5d983252a6592977aeb63da`

```dockerfile
```

-	Layers:
	-	`sha256:fb124d9c31ed8bcf1e491d8212f2312eb4bd248a0d785d1c7bc1d3aa31830267`  
		Last Modified: Sat, 12 Dec 2026 00:23:21 GMT  
		Size: 6.6 MB (6623095 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2fb82a511659cc072b1823d009f0915d8b6e8f1782e3179d80a39b800e29998`  
		Last Modified: Sat, 12 Dec 2026 00:23:20 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
