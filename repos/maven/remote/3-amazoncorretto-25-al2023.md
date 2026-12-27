## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:7dce896182f9379fa1eb43eb7995ebf68daa725b94efcd7fb7468d966cb39463
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:1574cbcf9d0b03331061a93f4eb1d8530853db22ae02f9aae0d427da32713011
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.9 MB (441945959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44fbbef8fa2c27f0ac9b77e44260554fa516f591c5dc49d65c677ef23edfb72d`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:13:56 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:13:56 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:13:56 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:56 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:56 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:13:56 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:13:56 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:13:56 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:13:56 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:13:56 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:13:56 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:13:56 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:13:56 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae8c12e1210459e8b37297d885009c028da05ebe33b75062e49a61f2f986af9`  
		Last Modified: Sat, 26 Dec 2026 23:24:37 GMT  
		Size: 189.6 MB (189648030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8a2625cce3a7cf9234476a7d4eb1520a5a5b8d8ea7a4d5e12aec654e6d3f9c`  
		Last Modified: Sun, 27 Dec 2026 00:14:41 GMT  
		Size: 188.2 MB (188247255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dbf2a21abcccf50430669cda23f29088387d7e8a0f9d74788ef2410381332a2`  
		Last Modified: Sun, 27 Dec 2026 00:14:37 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:616876fcfcba3cbec93eba9aa54464321a39cc33ef15ce09d0dfad76746a0cd9`  
		Last Modified: Sun, 27 Dec 2026 00:14:36 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8130629cfde7cae5cf5fa660710c6a2f9c510713c34ba1df9ad21c9a3fcd115c`  
		Last Modified: Sun, 27 Dec 2026 00:14:37 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:16c2c2086a02a335e5c48244ace80b7def283b6561020155c79565afae2af58a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6325560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c60cab86b09218a56278b22072953d95346166f91096a1e711b58fd92be6024`

```dockerfile
```

-	Layers:
	-	`sha256:e4f60582e47c0062b0b0d6850825985be07b6f5ef2f4e7c573e1735de4278cad`  
		Last Modified: Sun, 27 Dec 2026 00:14:37 GMT  
		Size: 6.3 MB (6310043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c09f2c8dea64557cc66141966f830b354c899cffce9c672ef895c88b3453484`  
		Last Modified: Sun, 27 Dec 2026 00:14:37 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:bebbee7a1bc19db2fb1743ccbe8be271d1479878b5e41b53c1da2bd2d48bbe44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **436.6 MB (436613939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11d0be25ccedc0891b1f95d233871b980191ddb60c9fb07e4373e11bdd2e572f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:35 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:35 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:35 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:14:04 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:14:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:14:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:14:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:14:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:14:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:14:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:14:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:14:04 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:14:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:14:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:14:04 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04510587286cbc36765bb67cf6a534757ae03aa852bc0e771b12a75620649f3`  
		Last Modified: Sat, 26 Dec 2026 23:31:24 GMT  
		Size: 187.5 MB (187536189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da4b542e4c856bb71fa225f64b00251baf124b0de1eb1e14a3f80e3d79416c3a`  
		Last Modified: Sun, 27 Dec 2026 00:14:54 GMT  
		Size: 186.2 MB (186163615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd46a1be05c22753d0debef94f7f497579f682c0e4719ee0ae973db1b2afe8f1`  
		Last Modified: Sun, 27 Dec 2026 00:14:50 GMT  
		Size: 9.4 MB (9401472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c4890d35924e95cd6c5cfcf712b9cf360b8736b72aedf42a4ac3f3f450af86d`  
		Last Modified: Sun, 27 Dec 2026 00:14:50 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19f474b6e944c0d863b58431264236126e2c6dd8c01b467dfa7005288b088080`  
		Last Modified: Sun, 27 Dec 2026 00:14:50 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:0234c4b02aee25155e4983c1c67af9d08bf6041999639aa34657399b0316471e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6324710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eeb5bd214986efc6cdc2dcce6dbbe8e6b5dca68222dfb8377ed4d14acd96c676`

```dockerfile
```

-	Layers:
	-	`sha256:c0fce62e61d5708a903c03b2f0413cbc1789b6ccf988d187f5f04536f5185f29`  
		Last Modified: Sun, 27 Dec 2026 00:14:50 GMT  
		Size: 6.3 MB (6309024 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4684de7f4d1fe5213accc2e704d403d4f820bcc10d8bea4b5e4a22872c63fdc9`  
		Last Modified: Sun, 27 Dec 2026 00:14:50 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
