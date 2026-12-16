## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:b846371baefbdd6eaa6bc5769edb2433f1507eb1aa276934098aee7f41e963b1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:700ebdece1f2c209b7665771e584f161bc3cb735cac4dd50bc1861f832f8ab1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.2 MB (405241153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf55dbce5f6ba3ec09c279728aa53bd6281e6993813e8a0dc060ecad15e179e3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:20 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:20 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 06:14:16 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:14:18 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:14:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:18 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:18 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:18 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:18 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:18 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:18 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f1a0f1127440feea8ecc1b634bb1147e004574211130a05b90345cf08bf382`  
		Last Modified: Wed, 16 Dec 2026 03:20:06 GMT  
		Size: 153.5 MB (153539517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cf0a735de606e94280cb891b99da514ee96bf41b193790deeb768cb78a7308c`  
		Last Modified: Wed, 16 Dec 2026 06:15:07 GMT  
		Size: 174.2 MB (174205307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86a706294ea0fd3247b14e8fbdb40b49321f1d53246963e660b279cce46be77b`  
		Last Modified: Wed, 16 Dec 2026 06:15:04 GMT  
		Size: 13.5 MB (13520150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f762df82a4344996efd3e8016b3e51935f3f16b67d31d8a4694cba78e93d778`  
		Last Modified: Wed, 16 Dec 2026 06:15:04 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f809b26bdb85e54e962765769fb6454cfe609fe5ce78f8ad6cccdb828868eb2e`  
		Last Modified: Wed, 16 Dec 2026 06:15:03 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68e1c1156e80bba0c9fe893c6fec4fdb4dc7ae1967daef29b114b04bdb0e01e6`  
		Last Modified: Wed, 16 Dec 2026 06:15:04 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:cd5c6a76f08573dd10807ae2050b2c92928118b7131c74fcfb8874a3831966de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0e212acfdf2847631262dbc35a103ca5109110ed601cf670ebb03784feacd6`

```dockerfile
```

-	Layers:
	-	`sha256:6fc4dac547693ca96289ba8564ee67291bf3eb4ebb7cf5448b105ca74e2e4256`  
		Last Modified: Wed, 16 Dec 2026 06:15:03 GMT  
		Size: 6.4 MB (6359222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd2d12d82043d02a6420a4affd0ee4e39422d12eb4b234eb6d8038fd63df6d96`  
		Last Modified: Wed, 16 Dec 2026 06:15:03 GMT  
		Size: 17.3 KB (17298 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:75d107df0b71feca2f3cc7f9f7feb9263f2842829cdcdabdc00dea11e7669dbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.7 MB (400720679 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:115478b301f7d51f3a8dd494d54535506cbc076e95cda198f00e7854dc5f765a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 16 Dec 2026 06:14:22 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 16 Dec 2026 06:14:24 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:14:24 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:14:24 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:24 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:14:24 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:14:24 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:14:24 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:14:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:14:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:14:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:14:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:14:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:14:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b044a4ccb3d5451d3334acaa30d7902319a95fd82c64285e8cf7908f37d8da`  
		Last Modified: Wed, 16 Dec 2026 03:51:13 GMT  
		Size: 152.1 MB (152133963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8488be65448e933a56d5fbec4ebea8792f27d85e25a79cb8423a4bb050d27d1`  
		Last Modified: Wed, 16 Dec 2026 06:15:13 GMT  
		Size: 172.0 MB (171981162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd557995ad70a8544ab2e51379b262f3484a6488c4c9f53391136a262d5e559`  
		Last Modified: Wed, 16 Dec 2026 06:15:08 GMT  
		Size: 13.8 MB (13765475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a93d3ed56fdf41d9b48ce33c0c717410b85fccf1797c24d160ee53fe8a62fc14`  
		Last Modified: Wed, 16 Dec 2026 06:15:08 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbd90dab559496b31ba592cd9b0a19de6f94c068eeb50e7be165fe0e89dbcc2f`  
		Last Modified: Wed, 16 Dec 2026 06:15:07 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f29600980f5d475f8114f351e3b4050bf4f1f667ffccdc5fd65566878fc3c7e`  
		Last Modified: Wed, 16 Dec 2026 06:15:08 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:ed2549eb09853346256e8dbf4366b168eef3fd5dc649aaa92379eb95242042d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06bc9143bb3570f0a9e431100dd22d2aa17cbe7b4b14774da610c227c236656b`

```dockerfile
```

-	Layers:
	-	`sha256:87a65f1c149c424bc38d553f538766c8fc38eeba6ad4f9593d70c573ef48af9c`  
		Last Modified: Wed, 16 Dec 2026 06:15:07 GMT  
		Size: 6.4 MB (6359032 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:985cba1661c645584996374fd0843334c8e4e85de364f74a042f3a1181a7ab21`  
		Last Modified: Wed, 16 Dec 2026 06:15:07 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
