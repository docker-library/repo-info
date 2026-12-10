## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:d1bfe008126e8f51fe8881df76525823b905885970513d0c60e840b57abcc4d5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:c30b42d65c0a43bce94122e2664d2527b40791edd6aa2eaf526b90840a56efc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **407.5 MB (407475913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad09bcf1a1e0b2658d9144e13e35a692a00d237d4e1cea359c75083e6f64fbf0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:07 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:07 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:07 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 09 Dec 2026 23:11:32 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:11:34 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:11:34 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:11:34 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:34 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:34 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:11:34 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:11:34 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:11:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:11:34 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:34 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:34 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:34 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:34 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f88f13b57c70d1adf503ecb78896d5b1fbb1b555d69c7212c2251e6dd09f690`  
		Last Modified: Wed, 09 Dec 2026 22:11:28 GMT  
		Size: 157.4 MB (157428842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6cc5d54bbcb34f74f73719b01ecd7478368bb52650ae89a5d789ba9f7f02969`  
		Last Modified: Wed, 09 Dec 2026 23:11:55 GMT  
		Size: 172.6 MB (172552596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c932f6665ff7512c946999a3490300d808238d217bf7f89dee95341cb7ff0a8`  
		Last Modified: Wed, 09 Dec 2026 23:11:52 GMT  
		Size: 13.5 MB (13518646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dde38879eea92eda52b6a3ef4be7df5799cb4deb9fd60c687b87e0ae3e129450`  
		Last Modified: Wed, 09 Dec 2026 23:11:52 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e236758f70693073bff6adf3393577e0d92efa1faba59189557ca4098eefdec`  
		Last Modified: Wed, 09 Dec 2026 23:11:51 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f58a7cafcfb348929997e6b701acf092d19abb30636ddcae1da45660cc570ba`  
		Last Modified: Wed, 09 Dec 2026 23:11:52 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:a302599614b455d7e4eaae45c2fcfed2e62581c808bab3d95f8d9695c93dc10e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6263681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5714f5b0ceb0affbf185cdb9ea1255c346e0b5d94d9953634e82eede0a37e4f`

```dockerfile
```

-	Layers:
	-	`sha256:53ff4ae9573049fc5e13a9aab861ee32148301725f054cc24567321e98cb6af3`  
		Last Modified: Wed, 09 Dec 2026 23:11:51 GMT  
		Size: 6.2 MB (6246382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:121b5e9e14faafdb6b367d2efdc05fe8b5a7f7daf8f74b8e4705d6a6aa16e72a`  
		Last Modified: Wed, 09 Dec 2026 23:11:51 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:65e59d9f7c325073772800fbd8722fb9b52b0f699857350bdb69f888c7d18339
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.2 MB (403190587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:822600aec93d62a0292abb3bcb030378686e9c00e86854714eedd8f4cec01ea7`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:48 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:48 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:48 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:48 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 09 Dec 2026 23:11:54 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:11:56 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:11:56 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:11:56 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:56 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:56 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:11:56 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:11:56 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:11:56 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:11:56 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:56 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:56 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:56 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:56 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da674e4f1c06f823453d968bb3d1246c3c398d50d674f38dcae2ffa766584c90`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 156.3 MB (156292418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45bcbd6c5a984dcd0cbd310a5b48e03ea366b01650b2db95011533800e881c8e`  
		Last Modified: Wed, 09 Dec 2026 23:12:18 GMT  
		Size: 170.3 MB (170294565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:174e7db5467341c1d0bc458b6f98b266357fa18492ec46a5b581f6818c69ac97`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 13.8 MB (13765031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a62964fb6f43ca79eba9ababcbe0608a76341f7d41710eec5fb9a2648be1297e`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ca06a2ce7ea914ce7ce6559be69b62931f14740672de1216ef0dfc8fa546cd0`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f7ae5df358b7ba5bbf3f75c5be9a34d47ec51a0bee5ee6689838551a143b49b`  
		Last Modified: Wed, 09 Dec 2026 23:12:16 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:0c9b05d76abfcefd0f411b927fb80377bb055436d98e8821c70a42b0f9a60064
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06390ad6aa055468ddedefcc32979eaa7bbea81f4b86a7c0e321773fcfaa2a84`

```dockerfile
```

-	Layers:
	-	`sha256:eefe598b2c5b517374522f5b9ff7a72f49f6952bb0e342293a6e29f1f9028530`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 6.2 MB (6245349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cae38fd19f12a608bdbbec6b56f6ced42e179e2078efc33a06c6d75fbbe6df04`  
		Last Modified: Wed, 09 Dec 2026 23:12:14 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
