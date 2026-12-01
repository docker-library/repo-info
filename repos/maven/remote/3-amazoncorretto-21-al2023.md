## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:42d2cf0ecd88292708c764d43f9355da1b3b451b06038f3dc4cb22a97a712d28
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:11637a86ee36dcf17f05ab6fe16b3d33613f80f3bce7a377e6632e2023c58432
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **416.0 MB (415994030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38be6bedd0b855586b5a164ae868cf6ae68b8a69066d213da246b55dc621a758`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:10 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:10 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:10 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:10 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:10 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 22:37:44 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 22:37:46 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:37:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:46 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:46 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:46 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:46 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:46 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:46 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8e73054eee66204c4cdf6fd0bc50066ac938949202dc045d51a5fb24558d98e`  
		Last Modified: Mon, 23 Nov 2026 21:11:31 GMT  
		Size: 170.7 MB (170740292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ece54c00f7211bb4dc114330ad2dc8207e83a36f7aac51107b5739a4dbb15b83`  
		Last Modified: Mon, 30 Nov 2026 22:38:10 GMT  
		Size: 167.8 MB (167814837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bbcc8eb0ad34d77ec372ba90ab2c1d380a94447c6afe14ba78e019c35694294`  
		Last Modified: Mon, 30 Nov 2026 22:38:06 GMT  
		Size: 13.5 MB (13521447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f49d8ce44fb9efb0f5cfc388cd1e21640275d05e015fea87bc226bdc09154d7`  
		Last Modified: Mon, 30 Nov 2026 22:38:05 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d862ed95bd1d83266cf09736f489a6c0781b48e0820d30b2aada8dd6a51b9234`  
		Last Modified: Mon, 30 Nov 2026 22:38:05 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb32b51dac7f84208456d022d1e35f413069f0e99f24e94702e405e5531e1af9`  
		Last Modified: Mon, 30 Nov 2026 22:38:06 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:c9e1bfbad4051db001234d52cfe392f1dea975abd96c417f36f430f266bb0f80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6266021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3a7c5ffec37692a9dc984c8264bcd6f7853db8234c9152543c88883f97b2c3c`

```dockerfile
```

-	Layers:
	-	`sha256:993670cfe03291891b5900796bcfca90d40b7c7d4e3b7b95f43db238f146beac`  
		Last Modified: Mon, 30 Nov 2026 22:38:05 GMT  
		Size: 6.2 MB (6248722 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84ac9b33b05074fdcc5000deff05a1f8f2a673b820d1fa036991b8f12a8a3af2`  
		Last Modified: Mon, 30 Nov 2026 22:38:05 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:6a9172c61daf6682a3d8ea098f178047a3c9913ab92aa30cff09994ba9357bae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.4 MB (411385320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2099db0716c92524e3c4e767f0fc0a0b2230c8723547368b10180494f1a1cccd`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:33 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:33 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:33 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:33 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:33 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Mon, 30 Nov 2026 21:39:09 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 21:39:11 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:39:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:39:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:39:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:39:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:39:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:39:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:39:11 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:39:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:39:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:39:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c5906de93097486d58f51f3713562f2ab1fdaaf15d9ffc6925f4d84d7760b6`  
		Last Modified: Mon, 23 Nov 2026 21:11:57 GMT  
		Size: 169.0 MB (169031685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55de1c62ccd251759db9dff1dad2b12309620aed506b3cad2524d3a7a44026d0`  
		Last Modified: Mon, 30 Nov 2026 21:39:34 GMT  
		Size: 165.8 MB (165785723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b56c4a1d4107bb8964fb0dc0dce731a927c5a37e9c463939480bfaa1dd9ffcac`  
		Last Modified: Mon, 30 Nov 2026 21:39:31 GMT  
		Size: 13.8 MB (13766012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07b286c0d78adfabf93c1198549a69e201e8791b75060ae72838c8f87f5e4bdd`  
		Last Modified: Mon, 30 Nov 2026 21:39:31 GMT  
		Size: 9.4 MB (9351308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:083f7144c5b1bccfce38b845f7c9ad87e463967b16be7e6c680a6d83b93b16f1`  
		Last Modified: Mon, 30 Nov 2026 21:39:30 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d4194aaf94412169bd9aab0200f9b1949e5890aa66edec10d11fa002a318c8`  
		Last Modified: Mon, 30 Nov 2026 21:39:31 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:66bba332a4fe74cf88dcd5579d8c5cf0958bca9f429107ca180e604d2a99fdc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6265175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f708c9c28cf94daecdd4b0d5b02094c5c36f8c9f0102ec77a09238e3b3e9c11`

```dockerfile
```

-	Layers:
	-	`sha256:83f5fc8d332803c7cb4578d64c55976c8667d508fce969735285800425f3259c`  
		Last Modified: Mon, 30 Nov 2026 21:39:30 GMT  
		Size: 6.2 MB (6247692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:861267f7a75bf899b2da50cedc5ad6dead0f5c3c29cdd8b1d43d053e4ac67948`  
		Last Modified: Mon, 30 Nov 2026 21:39:30 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
