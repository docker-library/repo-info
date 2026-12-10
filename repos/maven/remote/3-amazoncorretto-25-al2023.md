## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:4c7d431f4238b983256ac40897fd6466fefa7834a64bbe6b86b5dff3a3d84e41
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:19ba42f9c8cd4d68bd05b009e26fc708242838446d8129afcd37e884883c85fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **437.0 MB (436995435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f71273c22195e84e3978a29f1e174037487371ce92c511312e5714bd1607037f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:09 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 09 Dec 2026 23:11:48 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:11:48 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:48 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:48 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:11:48 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:11:48 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:48 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:48 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:48 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:48 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b2b688f6541ce9b19e57c72ee7c83431b9c9a550d9d2638d74b53458fd1e08`  
		Last Modified: Wed, 09 Dec 2026 22:12:32 GMT  
		Size: 189.6 MB (189647515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1cfa11cf81fadafcae5abf5695ee62f58b03b3ceea3ef883ccbfecc7224b5f`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 183.4 MB (183372092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:496b5b20235d2cae9ddad9f90328b6eadc7b66c00e704f60b2cd44292c99f69d`  
		Last Modified: Wed, 09 Dec 2026 23:12:04 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6536f60e264d20e46c01adb7abc5162e626237f3e2080000f4483f6de47698de`  
		Last Modified: Wed, 09 Dec 2026 23:12:04 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2fef7a93bd2dddc28fc3a106bf9ea73d4cb0d44354adcd8976a11fe73f7adce`  
		Last Modified: Wed, 09 Dec 2026 23:12:04 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8da1f8df9512cdb9881065dfe9ec2341a4329285ea735666b2067fba533f8b52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6237659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b814f6999b48f05cb3a011d4a9b81b40b6e3b0a24110d05e2fcdede81e538e91`

```dockerfile
```

-	Layers:
	-	`sha256:16faa9e2529e597fc3cac03d90ea248db02ea119872c9e04e1aec17236c7443f`  
		Last Modified: Wed, 09 Dec 2026 23:12:04 GMT  
		Size: 6.2 MB (6222142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17c07dca0e0b0b7b0ebb5d37c53ca590ae31890b772cb91228064edab60be192`  
		Last Modified: Wed, 09 Dec 2026 23:12:03 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:45550e37865c985045c3dfc4ff97c15222425af38558e6cf0ad9d236fd3978e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **431.8 MB (431751082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2034590d04c59f44af2cee79db96c7a56e3fdb9dc1d06b4aa58ede739246fa3e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:07 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:07 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:07 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 09 Dec 2026 23:12:30 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:31 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:31 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:31 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:31 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:31 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc25359efadc20a68b8ec462a9f34915c2c11994f09030b4367e95229d84c930`  
		Last Modified: Wed, 09 Dec 2026 22:12:33 GMT  
		Size: 187.5 MB (187535293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02f03548da996a8221685418689b0fd07085f2ffd56a996534b01da9197d1c6c`  
		Last Modified: Wed, 09 Dec 2026 23:12:54 GMT  
		Size: 181.4 MB (181377219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbd95b5672fc56b6c3dbdd8ebb47fde5ee14801e7b457a7a9180d31e4ad2f9b6`  
		Last Modified: Wed, 09 Dec 2026 23:12:50 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:645bf76c9fb6c603aaf50e70bd78f7844854233f858884f3650626fe4dba4069`  
		Last Modified: Wed, 09 Dec 2026 23:12:50 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d99cbc3865e40369c692641a0ceaf5bdc6edd0c897a36294ac149f0c89125867`  
		Last Modified: Wed, 09 Dec 2026 23:12:50 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8100548c1b0e4353760c1de075cd7b13c9c2bc67156fed04bd63038875986d8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6236809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d6b4f617a684618693b191847d882764ad3df2e68bc7603689aa3ffe78d5aa7`

```dockerfile
```

-	Layers:
	-	`sha256:6e80dcb1ce92b718a2420150857e4e5cb4f2913e7475db02c7a823d96e9fcc91`  
		Last Modified: Wed, 09 Dec 2026 23:12:50 GMT  
		Size: 6.2 MB (6221123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a6a4c30d11e05486cdbf1fe5c708361c4610ab8d2ecee6b873ed1ade0059f1b`  
		Last Modified: Wed, 09 Dec 2026 23:12:50 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
