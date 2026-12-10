## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:71c492d44b014e7f462ce2385b0f124ccce88a827636fe2f830d57cc94ad2546
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:980dbc0078235386e2d814799712c2f1837f6fe9fc410c69679ca2e84936b9ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.6 MB (403585221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02f7ebbef4fa3bc20a2a464825e15320e5df07323a36b8704bdf54f2f3b403e2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:34 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:34 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Wed, 09 Dec 2026 23:11:20 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:11:22 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:11:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:11:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:11:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:11:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:11:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:11:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:23 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9c0f00a25e404fb3157c18af2dccaf50886fe19bbeb60dd0b9dff41305ffead`  
		Last Modified: Wed, 09 Dec 2026 22:10:56 GMT  
		Size: 153.5 MB (153539680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39ca0c9fa6ec6d04103c9b96cb429a234bc12252f750e3bcfee35afa05604452`  
		Last Modified: Wed, 09 Dec 2026 23:11:45 GMT  
		Size: 172.5 MB (172549976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:027a576bd65d8a834b0d3c1e7a74c36d8cc43ec4e10885e3e47d3e892f2a4273`  
		Last Modified: Wed, 09 Dec 2026 23:11:41 GMT  
		Size: 13.5 MB (13519737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc6a29eb516e0cf6ea0150f6407aa66862a9273a9bfaa7e8e0df079bed1bfc54`  
		Last Modified: Wed, 09 Dec 2026 23:11:41 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29a74c40cc83253f1d7cf169601e00b86e387a7b6c24b8293115d85daece753b`  
		Last Modified: Wed, 09 Dec 2026 23:11:40 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a864a67b007367edbb46d5d8d51c9c3eccab1fbb8c7e4ff0ca778b991804f2ff`  
		Last Modified: Wed, 09 Dec 2026 23:11:42 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:eb70f1d9cf441e7cd7e2a4fc3fdaf26df065e8a8950cbd9b9ab44c1db959ea1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af8ab69c1114a4bd6aa41ba47935b95eb6cc264dcec4ba2d74ca58c4bc01a5c1`

```dockerfile
```

-	Layers:
	-	`sha256:34454de3e12f6d8f6f3a0834cae9c1f802852bb70a6fd5bf4f7355dafe15ab97`  
		Last Modified: Wed, 09 Dec 2026 23:11:41 GMT  
		Size: 6.3 MB (6271073 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4834442b6263662766e9294127b9b65dcd4c3aaa0e702fe044110a459f43ace7`  
		Last Modified: Wed, 09 Dec 2026 23:11:40 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:61480c528b64fcbc05788bb05c7c1e37ef3e59436a348005f06b9d1b089ae1b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.0 MB (399033741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27472a02ed3a8e953e3fda893db4afa30886d8e002d3e5b8235f1930f489f0de`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:44 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:09:44 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:09:44 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:44 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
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
# Wed, 09 Dec 2026 23:11:57 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:57 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:57 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:57 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:57 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837afd5083c5394b6e4c8f1890268b110955b80e4d06473caceb2650852dd056`  
		Last Modified: Wed, 09 Dec 2026 22:10:06 GMT  
		Size: 152.1 MB (152133071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bd96d02429c19efae2290657ef0cc7a3dcb0dc605c23a6a66abcc5925b50e2c`  
		Last Modified: Wed, 09 Dec 2026 23:12:19 GMT  
		Size: 170.3 MB (170295472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db21531961077b1c25237bec690e5a441130806da4fd0d77a3814ffaad24e277`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 13.8 MB (13766624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a62964fb6f43ca79eba9ababcbe0608a76341f7d41710eec5fb9a2648be1297e`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ca06a2ce7ea914ce7ce6559be69b62931f14740672de1216ef0dfc8fa546cd0`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b891a240224a35011d37837962a8ccead389b53a3a5a3cc48762f0fb85b1c16`  
		Last Modified: Wed, 09 Dec 2026 23:12:16 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:be576c1fc2895e26a2fa848c558da2c87f284c59ae3db4b9653927c5ae77bc96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de512e9c15f8b610d6a9f399bfa14cdc39cca226f94a1c6ae9c4a49f5f277fe3`

```dockerfile
```

-	Layers:
	-	`sha256:a5519611129ef694748c6033729c0ba1a56a5b1bea950e193ffceb4cbbb3c3b0`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 6.3 MB (6270883 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67e29f217e5f1d05d12b06debfcd89c68a8ced4b2075a96a810e9d7458b009e2`  
		Last Modified: Wed, 09 Dec 2026 23:12:15 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
