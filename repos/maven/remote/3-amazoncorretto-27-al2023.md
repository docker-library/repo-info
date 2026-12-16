## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:000fc119e003d291323ff7524e2c464dcff7d61b2416bdfcdba215743584ca62
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:201ebaba77f596c29dfa9fee609a9da72821bd0c9e2ee6c7549f494ecc25d258
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.0 MB (441025797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bcb69f160316e3d47105e8922621bf3b7e78a74cdaeee185554e0f4394f3759`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:49 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:49 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:49 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:49 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 06:16:04 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:16:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:16:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:16:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:16:05 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:16:05 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:16:05 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:16:05 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:16:05 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:16:05 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdff39bb4efe5bb8bde32be9524ccac04bf275c15f08d44e45006778fce8592b`  
		Last Modified: Wed, 16 Dec 2026 03:25:40 GMT  
		Size: 192.0 MB (192023770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e6653a7629593f88b6478d595f8dcdb5893e3a7074a97208a758a91d3ea8f7`  
		Last Modified: Wed, 16 Dec 2026 06:16:46 GMT  
		Size: 185.0 MB (185025849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3387cb8bce18914c19407aab39d932f89dd84be3a0c4bd05b6191cb55e8a6e3`  
		Last Modified: Wed, 16 Dec 2026 06:16:42 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:916862505ba885f515730060681a1ebaf4f55379c08cfcf82973e92c8def929f`  
		Last Modified: Wed, 16 Dec 2026 06:16:42 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99dfe27a128842dadf7bb012e27f3d18befc0891aa9ff0c973f66af5675b8c0f`  
		Last Modified: Wed, 16 Dec 2026 06:16:42 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:68524df8026712ac12ac1691762e4c0966bc7f2f82cb6dcee859a299be59391d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd96fec19b8cf3b635eabb9eccbeb95bafb90820cd527aa58f7df8ad182e5a76`

```dockerfile
```

-	Layers:
	-	`sha256:3eb587142da35e8223b807e1e0216246cd475e0bb9817d4e04f5b4c91d20db9c`  
		Last Modified: Wed, 16 Dec 2026 06:16:42 GMT  
		Size: 6.3 MB (6303090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63c032c61913c5bc130b567658c138b5905eaf2c68bbbfdc3b2599a73bd6da85`  
		Last Modified: Wed, 16 Dec 2026 06:16:42 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:bdb6875ec99ef56dd9d2ea595c0a9af1223094cd11845878687d3222100fe295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **436.1 MB (436104830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63722a7de4749ce7c3d46b6190b6d5adfe6b8eb5c55134db4d4a9be6941e12b1`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:02 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:02 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:02 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:02 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:02 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 06:17:23 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:24 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:24 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:24 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:24 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eed60532bf2e48ce4617ea01888f7232e9ecf8868916a714121606af0e2f573`  
		Last Modified: Wed, 16 Dec 2026 03:54:54 GMT  
		Size: 190.2 MB (190190184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8000315f56c8f5ee70362c1427d5ef47b3b97be099b1259043c9fd5560a8221f`  
		Last Modified: Wed, 16 Dec 2026 06:18:10 GMT  
		Size: 183.1 MB (183074562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4207e685a58ec1178495fbea8a1b0e47381e1645d8654eba05c52c24ca8204e8`  
		Last Modified: Wed, 16 Dec 2026 06:18:07 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cdb8482769c8c5d971d80d866b925ee9be817a01543e5ecd016394e00aa5a04`  
		Last Modified: Wed, 16 Dec 2026 06:18:06 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90138c1c1ba306c45d237985fb6c1216efb77bc920c362b488f1e524bbce6559`  
		Last Modified: Wed, 16 Dec 2026 06:18:06 GMT  
		Size: 161.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:7aee5e4d67da5e4f7d8029c5301fa912b91420abd90af0a1b5dd1c455f4d8eca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6319119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3aec1f1be377427b91f3ebcd42ca0eaa919c0e3537fd313d3f92441bdf681fca`

```dockerfile
```

-	Layers:
	-	`sha256:9461f17cfc4b15af5769c207057b42c71d8706cb1e5b848527b3eb90d43ede34`  
		Last Modified: Wed, 16 Dec 2026 06:18:07 GMT  
		Size: 6.3 MB (6302109 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87afcded8091bac8f419cbd057e7bc94bbab26c8431f1f6dc90b4950affe929b`  
		Last Modified: Wed, 16 Dec 2026 06:18:06 GMT  
		Size: 17.0 KB (17010 bytes)  
		MIME: application/vnd.in-toto+json
