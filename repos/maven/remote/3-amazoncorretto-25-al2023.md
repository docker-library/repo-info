## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:b08903fd92b385dc92ba63039656d01566d0ca42994c3f34e47cb0ae2edcb1cb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:eeabd32a9a3a725aa5d4bd318b45aaddad93896bff8eba62e749523a7451b6a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **433.0 MB (433010260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c036b72b8dafc57c27522d762dd331e02186729b86026494072637a78faaefe`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:42 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:42 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:42 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:42 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:11:48 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:48 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:48 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:48 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:48 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:48 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:48 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:48 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:48 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:48 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:48 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:48 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:48 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b378a50c339ecd6a22d903ca02f3bf37cf184f5ec5dea3e4452fe086ad8e9cfb`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 189.6 MB (189647916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f5d811187257b751c7e38a75e9d8090a126ef01059f85e2bdbc395df84d5e4d`  
		Last Modified: Fri, 04 Dec 2026 04:12:10 GMT  
		Size: 179.4 MB (179444233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e407126804828ff94dbbae6509167f638837857afdae3e26ada51cc10e8cc039`  
		Last Modified: Fri, 04 Dec 2026 04:12:07 GMT  
		Size: 9.4 MB (9351266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac3b5dcb44fe267393da576dfb58107ceb1e6f8f870f0daf8dd72f855255a6cf`  
		Last Modified: Fri, 04 Dec 2026 04:12:06 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a14ae8b61f5cfd97bf07fee7a6cf6f9fdff2201325c266e597973ae580183865`  
		Last Modified: Fri, 04 Dec 2026 04:12:06 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:3ccc3f316d8e5f56ad880c0f12351818b6fd2d9ac6a65141b41261b2032ae431
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6237572 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cceeacd8c76f21af2809e4308c6ef9f230f63080f57b449769204c9650831a5`

```dockerfile
```

-	Layers:
	-	`sha256:dae78f75631fb37f24fafa574b8cecb66a0b28c31c88fc16d20fbf96fbfdb523`  
		Last Modified: Fri, 04 Dec 2026 04:12:07 GMT  
		Size: 6.2 MB (6222056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9196802e48b0e8450ba72e73d6ad0ffb2debab73d5edb5043b872c010bc15386`  
		Last Modified: Fri, 04 Dec 2026 04:12:06 GMT  
		Size: 15.5 KB (15516 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a4210329585271147933bbb81eb33249b333558f64b7b8a1c7656fcd961f78e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **428.0 MB (428042235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbb49a8c038279b563a622044c33d1b34a073e26189b80817508866d901ca07a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:35 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:35 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:12:02 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:12:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:12:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:12:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:12:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:12:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:12:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:12:02 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:12:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:12:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:12:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9decd77b08a84c56021003f17d362fe6278c1f39424afdcfa64754a9963c63c`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 187.5 MB (187535173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7136ae59771ba19611347446b49811337516f6d3921f7e0bb0e9a67bc05d9864`  
		Last Modified: Fri, 04 Dec 2026 04:12:25 GMT  
		Size: 177.7 MB (177705405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37773c0ea455e648613435b971bc61e190220c8397bbc43f38b088cd32c965cc`  
		Last Modified: Fri, 04 Dec 2026 04:12:21 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac0d5032a58ae6f4c3a99df6ed7314776e3c5bf3cb799f24b23652e64c1294c`  
		Last Modified: Fri, 04 Dec 2026 04:12:20 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed48af56b331a01abf9454b9450f1d80e906fcaae4edd6ca5b4883e4d813fb0f`  
		Last Modified: Fri, 04 Dec 2026 04:12:20 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:08a0113dd9ddc11ba187c13b88d133809d44e6bd6eadfc6785e4493019e01549
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6236723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1157bfe893842fee1717b7ca94bf8fc5089ebb959f76048b6b8adcc5e4cc0b25`

```dockerfile
```

-	Layers:
	-	`sha256:32d1ac07f5c461e5ffac2504c4dd7d2c51fff6356426bb2e9ebff9abb61386dc`  
		Last Modified: Fri, 04 Dec 2026 04:12:21 GMT  
		Size: 6.2 MB (6221037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a9c310f047ba6db24801104d709e4824c2be63ee9fd3c2ea67073ded624a03`  
		Last Modified: Fri, 04 Dec 2026 04:12:21 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
