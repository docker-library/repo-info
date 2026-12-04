## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:e39b63aa31f804ee9e050b94eaef9cff763b13f7cfb0764e90519138af83749f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:581d6af259e3bce03dfa25f42faf515ef95c01b4a037709b65e9fb9dbdd4d748
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **416.8 MB (416797545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d189dbf97e7709fa247f80e5c2ca9f58820ef115d96ca384e1710bf483898d87`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:09 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:09 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:09 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:09 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:09 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:11:31 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:11:33 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:33 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:254fc51d3d43860ba0fe18a6093ce8652c8c86f1cbce8b5d97ce644ec33451c6`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 170.7 MB (170740362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df990f424b0d80a0302a3f51d3c7ff01f523209f54d602713ac3e9358913c347`  
		Last Modified: Fri, 04 Dec 2026 04:11:54 GMT  
		Size: 168.6 MB (168617720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7978c9711ad309da4a5632acd5e2d7e5b2647d1f836863df94d535602fe99c8`  
		Last Modified: Fri, 04 Dec 2026 04:11:50 GMT  
		Size: 13.5 MB (13521350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e18c03fa4328779facd5901ee0e0b5ed3266691672a8a85fab822ca073f73599`  
		Last Modified: Fri, 04 Dec 2026 04:11:50 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32f3ff11801f0b1cc92d1be9227989e304c928de44effc30aa6ccea19935c4c3`  
		Last Modified: Fri, 04 Dec 2026 04:11:50 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e3c61bf54ea5aae9e25f77b563af2836d1dd25c0b72aaab9b3b53008bb6b7aa`  
		Last Modified: Fri, 04 Dec 2026 04:11:51 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:267cc05e8782fa51963605bff8e7b1a5030005f8a763f5be07c5014585773b82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6266021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:006267990b439ac57c9f78bd6da83ecf38789e4080e96712eb6261f4dd5ebaa0`

```dockerfile
```

-	Layers:
	-	`sha256:f502a5f587789ab8f7c2c821321f9c09db063af20d1f68e319aa7afae8701602`  
		Last Modified: Fri, 04 Dec 2026 04:11:50 GMT  
		Size: 6.2 MB (6248722 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d787fbaa9c3a922bca9c4110c880b542eb965c486bcb407739404862b0a1fa1`  
		Last Modified: Fri, 04 Dec 2026 04:11:50 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:2f07090a6e1ca118b232c5c0205188d0bd2d31a786a4929264fe8fdffc91ab78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **412.2 MB (412226207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47a925990ce1fa2633afdfb6629a4670d16e932efa5f2339d4fdcdd948283231`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:15 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:15 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:15 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Fri, 04 Dec 2026 04:11:23 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:11:25 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:25 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:25 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:804fe1afe7dc591db4c9944817b35386a299c7f38cf7d7f9b4d4222de5a8d84b`  
		Last Modified: Fri, 04 Dec 2026 03:11:38 GMT  
		Size: 169.0 MB (169031789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88987c602f3236342561a01a09695f0f59fe2b2049f259642d864697c40421a2`  
		Last Modified: Fri, 04 Dec 2026 04:11:47 GMT  
		Size: 166.6 MB (166627099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fbb54ea8da09360aa3c7ba92502cd470e74d7c4e061c4a5c4202f60e2380bc0`  
		Last Modified: Fri, 04 Dec 2026 04:11:44 GMT  
		Size: 13.8 MB (13765663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ee377edcf49c9c58adb515a3aed05187d7539fbcf237599aebfed30cea030d8`  
		Last Modified: Fri, 04 Dec 2026 04:11:44 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa652fa4e2b25a5a04b4e9a6fefb743cc5f15e73cd53dd32ec587d14cb2fa23b`  
		Last Modified: Fri, 04 Dec 2026 04:11:43 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84869c97f44fc95c2d7ae4a114d151192f0f74f4c68092eceffb7deea114ac02`  
		Last Modified: Fri, 04 Dec 2026 04:11:45 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:b7e229f1c951533ce913380b3c9a52e07d72571dee3d8b478b5e25db8ad0c03e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6265174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:576e07830c5fe088bee3debecc35176deb907c4d1b434a70fd5a1b5ffe99a35e`

```dockerfile
```

-	Layers:
	-	`sha256:e5942ca2fad88af9f788a2eeea06f22eae0cc478f27a96cd199d3ada4f850b71`  
		Last Modified: Fri, 04 Dec 2026 04:11:44 GMT  
		Size: 6.2 MB (6247692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4edf9790314bce95f9775da88e844ac561bc8dfdbb9fcd664d58f20f959db558`  
		Last Modified: Fri, 04 Dec 2026 04:11:43 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
