## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:27cf92aa775215544108f37ec0785406c1a76ac124fc3103968824c5953d99c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:c2a89258e5cbcdf92f291287e4bf21dacaa46540df73f8de806eb9f79914c05f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **425.7 MB (425741891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff84a6741347dd25b66031b81f26e3d7b5903594a3a008ad1012a26eaf7740b3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:13:08 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:13:10 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:13:10 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:13:10 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:10 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:10 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:13:10 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:13:10 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:13:10 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:13:10 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:13:10 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:13:10 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:13:10 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:13:10 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616990467cc6d698889d6ec77ac718b0fb63aeca2c579903a353f58abac2bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:07 GMT  
		Size: 170.7 MB (170741689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ee275096a862a64d2ac1ac98153f1bde9304c6dbea3cc1039ae98ca6204d9a5`  
		Last Modified: Sun, 27 Dec 2026 00:13:54 GMT  
		Size: 177.4 MB (177427379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90f546167d0658a8ff57ce1eac2fcdefc73ed4b5dcd4f48260fca2b16c4ca77d`  
		Last Modified: Sun, 27 Dec 2026 00:13:51 GMT  
		Size: 13.5 MB (13522148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf2c1ecee95c04497c500fc016534e68105691ca3279187646ed8844bb3f07a`  
		Last Modified: Sun, 27 Dec 2026 00:13:51 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abef58b021476cc8ac89d97fedfcbd5a06722cfeaa1004cb81f0e6bfd4082112`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:923e7a031ea27837fe6045a458a91cd046d955e966ff216af6a81b2d13ddf373`  
		Last Modified: Sun, 27 Dec 2026 00:13:51 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:fa99bb5e16b8826bfd6942238b7193a16c664872d5ebb8ad30018fb501d4ada9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6354282 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7466e12184adb8a64c9e4ee507d058d6337b33d5179d33c9c81c74ac9a0a2625`

```dockerfile
```

-	Layers:
	-	`sha256:5ee4f92c0b9bdb17ff5e40c3105832c4d5edc27dcf8dabc670b9e64df0b80ab2`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 6.3 MB (6336983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c98ba0029c4597a293a5fce48f11c62085a051de9059d1c6d350ed49167a799a`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:cb83f5bff9089eda75a7681a921e8cfd01687c69789fa89ed42ac37241d1869b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **420.8 MB (420795690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b41b98e80ab0832c92751754150dc50c07b52e2600927c0cf5143085ce41a88d`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:13:03 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:13:06 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:13:06 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:13:06 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:06 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:13:06 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:13:06 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:13:06 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:13:06 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:13:06 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:13:06 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:13:06 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:13:06 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:13:06 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a842576ac122ee0f25b30bb7b1415fcb6786ecd42fb96a3946cfd2ac76f5e426`  
		Last Modified: Sat, 26 Dec 2026 23:31:07 GMT  
		Size: 169.0 MB (169032562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f13c055fea74fd912d93d092ab7e57447a79831b716578a2fba07a5f68d9ad`  
		Last Modified: Sun, 27 Dec 2026 00:13:53 GMT  
		Size: 175.1 MB (175083970 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ef920cad7a35c97c552b836f434c7952c9075a1d50e7b613caceee80eefcd2e`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 13.8 MB (13765013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09ffcec5f48968fffdd081bf055a2e0afddd3f99bf2b950294c57bbe390cb88`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5acf43eace298bd73b4aede70392b7d963f8898b536ef2adb38b2ffea441c317`  
		Last Modified: Sun, 27 Dec 2026 00:13:49 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0410b3e3e9ebcd1fd6224261aec6d325c1a33272f306bf271fd0cf5638e7b70`  
		Last Modified: Sun, 27 Dec 2026 00:13:51 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:3272e70031e7cc1ab74650a59f983a31f2cd256f3fd9a8d0fa290d0bd0b80d9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6353435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5db4dc45e201616235e2582b9676318fa8d1aa466e7ba26ca600c1bf68254de3`

```dockerfile
```

-	Layers:
	-	`sha256:426be7f5d2c03ab8774b1f76d7bfed2315a96ae40dca74181e8cf73a4297e4ea`  
		Last Modified: Sun, 27 Dec 2026 00:13:50 GMT  
		Size: 6.3 MB (6335953 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2cad7ac96fc658f444c817e33f19dc8cccb496d413f6c29bf4d6cf63f158904d`  
		Last Modified: Sun, 27 Dec 2026 00:13:49 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
