## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:827aee909e51ca539295bf85b714cb1755cdfe1e030abf53b03c8c71bd299d85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:758b3c155381111b44d812e28494a7391d100b40cd3f97d9c85a7da5fa33ec76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.2 MB (405241114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f94979ed7479737374813da61586f3ec11094278e65a37b00f59d1634bfe37ba`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:04 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:04 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:04 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 12 Dec 2026 00:21:39 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:21:40 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:21:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:21:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:21:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:21:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:21:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:21:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:21:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:21:41 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:21:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:21:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:21:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a37393d7fcbfd5f5f7eddf37bd2c49658be154f6eca0e350a479e482db056f`  
		Last Modified: Sat, 12 Dec 2026 00:09:23 GMT  
		Size: 153.5 MB (153539554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a070af0657a18da2afba0fa239c0d79236e6315ac29a2cf72803d42621581b0`  
		Last Modified: Sat, 12 Dec 2026 00:22:03 GMT  
		Size: 174.2 MB (174205275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5426ecaa2849acaf4eda8f8a47134c782c81709611c4dbea909fbd5b55651328`  
		Last Modified: Sat, 12 Dec 2026 00:21:59 GMT  
		Size: 13.5 MB (13520105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40416bea8a7706304eff3ef137b1faa61d8b1d889d4bbc8b2afff379eb26fb51`  
		Last Modified: Sat, 12 Dec 2026 00:21:59 GMT  
		Size: 9.4 MB (9351281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b036cbbddd9af8c104510643ea9f0d7b015c78a8378c69dab77b6d644a1a79`  
		Last Modified: Sat, 12 Dec 2026 00:21:58 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3778ce3d84fcb0e407042faf00907feb1d81fc9ee7b03fc587c1e3849513ca59`  
		Last Modified: Sat, 12 Dec 2026 00:21:59 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8f8672517a1bd2a430fcf2113d6236e05709491b1ccdce0cd2d3af815f071bf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95c009472e9143b414644bcd34b31b07c05ff95c44518db314d4d718e62f6375`

```dockerfile
```

-	Layers:
	-	`sha256:d1845e45d9ab88b5a8eae191cd7c1fd0566b8a6336171c62ad1300b554c10004`  
		Last Modified: Sat, 12 Dec 2026 00:21:59 GMT  
		Size: 6.3 MB (6271073 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a65b0bba79442937b03bc5ed3d78ee60b0286a54ca414c88c578d8c14a64e24`  
		Last Modified: Sat, 12 Dec 2026 00:21:58 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:4bef58a9913f986046095071f266d1d9cde9edeb6c8c192612b1914690d1a9a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.7 MB (400720639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14aa78fa24f7d38f4486f4ece683f9a49255791b76f40ae7ac393c91551a6d90`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:57 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:57 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:57 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:57 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Sat, 12 Dec 2026 00:22:29 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sat, 12 Dec 2026 00:22:31 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sat, 12 Dec 2026 00:22:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 12 Dec 2026 00:22:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 12 Dec 2026 00:22:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 12 Dec 2026 00:22:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 12 Dec 2026 00:22:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 12 Dec 2026 00:22:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 12 Dec 2026 00:22:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 12 Dec 2026 00:22:32 GMT
ARG USER_HOME_DIR=/root
# Sat, 12 Dec 2026 00:22:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 12 Dec 2026 00:22:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 12 Dec 2026 00:22:32 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:166b09f23d7ece4edfffe0d42d66bc2199b732caf609994b2542a562baedb88e`  
		Last Modified: Sat, 12 Dec 2026 00:10:19 GMT  
		Size: 152.1 MB (152133894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9731ae809a6d5d155eca9b4cc51db2bbd1ed2a18d79bb6282cfb23ef4ac59681`  
		Last Modified: Sat, 12 Dec 2026 00:22:55 GMT  
		Size: 172.0 MB (171981252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dd04714be2100be512d04f51e537d0d0ab7353eb2e786259ab4fc9961cce6b9`  
		Last Modified: Sat, 12 Dec 2026 00:22:51 GMT  
		Size: 13.8 MB (13765412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d67d27f51566196a047bc152279d5b6830559e3ad51d2a80a242586a02cfb4`  
		Last Modified: Sat, 12 Dec 2026 00:22:51 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f46f3425ef0a9a2982736c84d31010c04a2d7a982df38d129bed1e346b52736`  
		Last Modified: Sat, 12 Dec 2026 00:22:50 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a8c3da89007e6f3921e759b4faa1671fa9774f08ede12a83c5d76903caeaae8`  
		Last Modified: Sat, 12 Dec 2026 00:22:51 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:4b92c25035e4e146da52acccad6b934d08cac123e3180c4a2b173bb9e001c4dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e7d04ec531a1f765249af3b3bd8062e79f3c5d90cd17455a8d72cc1ae509f4f`

```dockerfile
```

-	Layers:
	-	`sha256:c01b547c594a190487dae9b64857884e746b8c9adcb77412ec9213470f314d95`  
		Last Modified: Sat, 12 Dec 2026 00:22:50 GMT  
		Size: 6.3 MB (6270883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e32d525eeecf809bc3283d7e51b6bdf756f882c3797349968907854c8ef90f5e`  
		Last Modified: Sat, 12 Dec 2026 00:22:50 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
