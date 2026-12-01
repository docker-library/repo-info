## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:214e9b0a9ebdc7dca8f9d5ea9cb1656ebbcbe6b8e8f46c9f966b0eb07bb1e0ec
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:eff1dc3b023c76e974496e2f16683e3eb536a87f3056bf3a0690b05dd79f11f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **432.2 MB (432203990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da2bf4df701bd9f58b16db8dab3bc3b60f3053eacf55430af3ad8a4cd6ce4af1`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:25 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:11:25 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:11:25 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:25 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:25 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 22:38:11 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:38:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:11 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a1b6c2b650cdf38f05282d1aea6d2169a21b4bd145754596610ed2ce67d90c`  
		Last Modified: Mon, 23 Nov 2026 21:11:49 GMT  
		Size: 189.6 MB (189647744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:889c95486c970e303dfade72e89c1e6ab17c15187c6c8ece91b8e63bd795b6fa`  
		Last Modified: Mon, 30 Nov 2026 22:38:34 GMT  
		Size: 178.6 MB (178638792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a3d9c96b07a545e61f00d351d8d68ffa5a1c1e6de1b042a96580c1baff6e36e`  
		Last Modified: Mon, 30 Nov 2026 22:38:30 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:155388f09da2f27bb338ac85fe88bc2c3fddd36e296788e75d80e5193d6e5383`  
		Last Modified: Mon, 30 Nov 2026 22:38:30 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:610c3387551194c4131cbc74f3ddf203df92d2cafe5154d511368bdd13098968`  
		Last Modified: Mon, 30 Nov 2026 22:38:30 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d07322126482f30456f64cf6ce384eb8ff45025305e83c1c091f2f659729da7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6237573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dce93132c2371d54bb06ed55385e7b9b95f615b69247296e4363782376ac447d`

```dockerfile
```

-	Layers:
	-	`sha256:f84d300c7f4067d159e7487b1a7faef6a27dde142fafc1ce9f665c55d0feef90`  
		Last Modified: Mon, 30 Nov 2026 22:38:30 GMT  
		Size: 6.2 MB (6222056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:380708bb99bbf5f14b85745d3ad512357c8bfdf0077aa79d0be8309bc0206dbd`  
		Last Modified: Mon, 30 Nov 2026 22:38:30 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:eb43e33105223e776d94a8058561cda3879f600827594ba3f13fea83a4333cd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **427.2 MB (427196524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a554306e2a5398a7e8abbd1867eea175c4ae2d65e8a1d84d8616d58ab37a21ae`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:01 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:12:01 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:12:01 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:01 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Mon, 30 Nov 2026 21:39:45 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:39:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:39:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:39:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:39:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:39:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:39:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:39:45 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:39:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:39:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:39:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b406688ee00fd400c56ad12e24ded075440fcfeda6a064bc506f8bca3bc1262`  
		Last Modified: Mon, 23 Nov 2026 21:12:28 GMT  
		Size: 187.5 MB (187535191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7ca9aa7928f87bf44c776a1c4f3b81cbac6ba6f17253fbd3259c19d66ca6211`  
		Last Modified: Mon, 30 Nov 2026 21:40:11 GMT  
		Size: 176.9 MB (176859452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73bc21863424b92c2dc4f20163cceed17a47b2a7abf66cdf300e32338fd03a36`  
		Last Modified: Mon, 30 Nov 2026 21:40:07 GMT  
		Size: 9.4 MB (9351289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98a3baacbe2ae31d0d59355d790cb7474a6cb4d78b57fdd5bd649be78aa0442e`  
		Last Modified: Mon, 30 Nov 2026 21:40:07 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e753079fd38e35e7469f9d59a55f641132f8396166063fa31ff0198cdc4d89`  
		Last Modified: Mon, 30 Nov 2026 21:40:06 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e8e1f41d889c7125a06c541a01ddef3368b08fc2ae02058068db3d55fe0d71e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6236721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11fb804d9c7b5d4a742c546f2c14bb8d42bb5c8714ea21718ff692c4c3ce60db`

```dockerfile
```

-	Layers:
	-	`sha256:54d81084e0cbae359ca61fa97dd50ff8501d7a9cd8e9ce592547f45c454c48e7`  
		Last Modified: Mon, 30 Nov 2026 21:40:07 GMT  
		Size: 6.2 MB (6221037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2caf95023f605b1c4136a4630b6e67c7103528640a57b091bfaded3835dfe06`  
		Last Modified: Mon, 30 Nov 2026 21:40:06 GMT  
		Size: 15.7 KB (15684 bytes)  
		MIME: application/vnd.in-toto+json
