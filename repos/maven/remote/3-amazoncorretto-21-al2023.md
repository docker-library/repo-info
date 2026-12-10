## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:0457f3a98bcfd332c72e9beec2abdf9732ff8f9222154f13501d7b0d4afe99c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:1074cdfb8525b3e6d131bf992b55812ee3de6ef4edf6180e085148ec6f65779e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **420.8 MB (420787621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6d1f9cc65b99209edf3e1a8d864c787f9b0bd362201fa3fdc06218716ecf161`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:50 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:50 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:50 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:50 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:50 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 09 Dec 2026 23:11:48 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:11:50 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:11:50 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:11:50 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:50 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:11:50 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:11:50 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:11:50 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:11:50 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:11:50 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:11:50 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:11:50 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:11:50 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:11:50 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a313c53e0245b6058e7a1febf741d1beae5093a83cb9f0edac87ef9bfb640c2`  
		Last Modified: Wed, 09 Dec 2026 22:12:11 GMT  
		Size: 170.7 MB (170740738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad344366421a337db809c38d206803e185393f320584a1f8ff14ef7dfcf94309`  
		Last Modified: Wed, 09 Dec 2026 23:12:13 GMT  
		Size: 172.6 MB (172552518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa52adf6456502838c3a74c7332410bc42e995064c3caf1aba45d3e6dc88c1a`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 13.5 MB (13518536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c588d95034796837866cb9226b7a294bc27f328ac620ad4a05795f8a7ce5303c`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:032ca11cc4358100f3d48a988b36a57f49fd3096cb988d759e0130a2a866246d`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca4701e6816711d0c3e7bb1fb8cf01a5bd1508292d59182ac00e2e023ccb11c1`  
		Last Modified: Wed, 09 Dec 2026 23:12:09 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5f2a18737f1b309ddb6e268666e1d1935dda92a2d6a5fad27c341df86f49bdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6266106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445786995e757f909625494bc9e65af98d6550f5553de1b7edafba0c21f5c1ec`

```dockerfile
```

-	Layers:
	-	`sha256:d3ce374cb26b407cb754bbea71963e4c61e7166cd71f7c11d4a939b09c9edd9f`  
		Last Modified: Wed, 09 Dec 2026 23:12:08 GMT  
		Size: 6.2 MB (6248808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6797e40e1b7ec90389315487026e75459e80d8ad6c52704929cff399356cdde7`  
		Last Modified: Wed, 09 Dec 2026 23:12:07 GMT  
		Size: 17.3 KB (17298 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:098eebc964447d62649a725c5e69b745543a6c5df5f3f866ee1df67bd9d8aa18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **415.9 MB (415930382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c875276fd569d002ca43d1bd9e2552f3bbb3d9329bb1a638bfb63b17284e9fac`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:42 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:42 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:42 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 09 Dec 2026 23:12:01 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:12:03 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:03 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:03 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:03 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:03 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:03 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:03 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:03 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:03 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:03 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:03 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:03 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:03 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e4961b5bc9a380640bf1ce1543f75be849311201b6dbab47e88654ffc74f0a`  
		Last Modified: Wed, 09 Dec 2026 22:12:06 GMT  
		Size: 169.0 MB (169031736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0f0fda6b6d7c6d3915961aa8f2a06263eb76b39b10cbcf9a183f01c409152b7`  
		Last Modified: Wed, 09 Dec 2026 23:12:26 GMT  
		Size: 170.3 MB (170294685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c39c4afc6411295850bef579f1629a9b820e13aa7851410e36b4e00a683fa190`  
		Last Modified: Wed, 09 Dec 2026 23:12:23 GMT  
		Size: 13.8 MB (13765386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d81a20cec6151858a0b51014f07eff0ba3a5d28f976eebe15df7b7c357cbe51`  
		Last Modified: Wed, 09 Dec 2026 23:12:23 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc491c1c153a1a642c6f479d38a6ecc6cbe3357be26b689d2fa438008a8df16`  
		Last Modified: Wed, 09 Dec 2026 23:12:22 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d05a4c74b4528acbb0e4751f819ed33b46194b1c107535fb0b6ab37bdf48ce8d`  
		Last Modified: Wed, 09 Dec 2026 23:12:23 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:0fba671f091e0575d49bf330e6f5aee8b76d05dd8041dec373feb221135134d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6265261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3b89911733fcd274e95929f05744d93e086fc1309eb232559cde271245e2777`

```dockerfile
```

-	Layers:
	-	`sha256:17655780e3fdd776838572409ef2858ab6b27c2e7683131fea5ff6fef68d78fe`  
		Last Modified: Wed, 09 Dec 2026 23:12:22 GMT  
		Size: 6.2 MB (6247778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a02196c341ccc5e8fdb9b6294bbe7655c25dd348b19e954c67087ae53e50555b`  
		Last Modified: Wed, 09 Dec 2026 23:12:22 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
