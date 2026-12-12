## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:cff2fcc05d57ecaab71da8db855afc92e7d7277f8e6491c2810d7dcc3f2761cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:db679d9edb05425fc092858e3188bb4ea32b6946ffe1d6050bb0137cd737b5b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.7 MB (438652597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:428a488e15769e0de80154cc8104c6a84cd674b523146990d91e2dc231fd619a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:45 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:45 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:45 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:45 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:45 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:21:45 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:21:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:21:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:21:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:21:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:21:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:21:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:21:45 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:21:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:21:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e2190527a800f224ce40c35b24493ebd1835596a4ad0782b2a532e975d47c`  
		Last Modified: Sat, 12 Dec 2026 00:11:10 GMT  
		Size: 189.6 MB (189647542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d374e4616d2958186cdc7c97f7591e9c3ac71b1bfee8a8c9beb4436f7eacdc39`  
		Last Modified: Sat, 12 Dec 2026 00:22:08 GMT  
		Size: 185.0 MB (185028884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:058a717a2feace45c10a1c15e70117e822f72db3358f427ae3886ae823b5e39d`  
		Last Modified: Sat, 12 Dec 2026 00:22:04 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95b88f50170ff307bb8f710bc206b26d2414374092634c79e56169e6068ef57d`  
		Last Modified: Sat, 12 Dec 2026 00:22:03 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d3d2e11bc482bd61230bba66950a570095759667e6e88ef5fdb8e55420150a8`  
		Last Modified: Sat, 12 Dec 2026 00:22:04 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8be6712e153caf43f41025de6f9358d2a7c6d007bdfad499e4cc608602b3cfff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6237659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84e089313bae258aa370ae42981eceb69ca23d6692aa0c7cd6c71d59f15e157f`

```dockerfile
```

-	Layers:
	-	`sha256:b90bd6c68a39b8fcd1163b43eb9a11581ec084412dbe34038e75c207a941744b`  
		Last Modified: Sat, 12 Dec 2026 00:22:04 GMT  
		Size: 6.2 MB (6222142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54f4df86ad3a2395506eafaee3005aa72f9faadee91cb4886c33ff868d6097cb`  
		Last Modified: Sat, 12 Dec 2026 00:22:04 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:97eb1aede471d583c49bd75263d1361d9206c777cd1055057e1ca2d7bd1641c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **433.5 MB (433452028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b1e14696676c047a4126c1131e42c9c91f6dc6b0e498d126bc2a926b83e8bcb`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:48 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:48 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:22:30 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:30 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:30 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d83a2a6e0f6f04ccabc121e0b24ed79f1a2dc33a134bb91cc3a856a698ee9ba`  
		Last Modified: Sat, 12 Dec 2026 00:12:17 GMT  
		Size: 187.5 MB (187535210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40191907ea49ff780b5bbbbb61f57e06037d22c1d4d7f3366223808188449390`  
		Last Modified: Sat, 12 Dec 2026 00:22:53 GMT  
		Size: 183.1 MB (183076736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f0e0d39df7b91dacd08f3fd448cb0c5d7076044fe376d13c701d3a1f5c6f11b`  
		Last Modified: Sat, 12 Dec 2026 00:22:49 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:284da114208a46ceceda1469c3ae8b98afad9c77d46ec46626bea0ae3ac48d68`  
		Last Modified: Sat, 12 Dec 2026 00:22:49 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7a850a2352546b0e908caeac5e7224348be33f4433bdca61f57db079d9b49e8`  
		Last Modified: Sat, 12 Dec 2026 00:22:49 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:28de6d350b7df066f4ec9e166a6ca7f4b1c074a295b2e689f0051c54826cdf76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6236809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f77dc66a85419b44a49740b316267fb7f200c62dc6200dacd666d60e0646430`

```dockerfile
```

-	Layers:
	-	`sha256:2b4051454b7648a907b276a375ff7132d1c975f74c5ef7f65e555206e80d5123`  
		Last Modified: Sat, 12 Dec 2026 00:22:49 GMT  
		Size: 6.2 MB (6221123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc861730ce02e1e649957ceb6175a2696192533940654bfc8aed0370131f55bd`  
		Last Modified: Sat, 12 Dec 2026 00:22:49 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
