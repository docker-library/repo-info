## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:a86f038bc83e44684b4347187b5c2b77bd04f5d71a00b12067b595a1d536338c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:85d1d289e3f250f6474453cf35a3d341456ea0bea72da8cf3583b4a5aa39bc22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **412.4 MB (412429641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64bab6ce1c9461d2be6021de442af2f272d5263aa40a855a005836d5f5854d05`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:53 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:21:53 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:21:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:21:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:12:55 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:12:57 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:12:57 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:12:57 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:57 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:57 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:12:57 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:12:57 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:12:57 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:12:57 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:12:57 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:12:57 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:12:57 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:57 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29f0413b14d5ae891aa38421b72ebf47e8824b1d52d440f835feea844a5731f`  
		Last Modified: Sat, 26 Dec 2026 23:22:35 GMT  
		Size: 157.4 MB (157429536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2dc3e8adfc55763e6262ebb3323253fe13d476640fb43fe4bbb7843f8f51f50`  
		Last Modified: Sun, 27 Dec 2026 00:13:43 GMT  
		Size: 177.4 MB (177426928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c07919e2f9739de81be435dcd8589f66cdbe841f2babfbf537d661c9c8c1bde6`  
		Last Modified: Sun, 27 Dec 2026 00:13:39 GMT  
		Size: 13.5 MB (13522504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ffd1241408a9dae4f48ce5739f827dcfa6853f0774f2367d352b7f4427bac3a`  
		Last Modified: Sun, 27 Dec 2026 00:13:39 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1095cb8c0c529cdca0dec1aa2e6f79bf0dedcd8e60fb99745320d18161bb9463`  
		Last Modified: Sun, 27 Dec 2026 00:13:39 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ea0b3093a1b01f3fc21b62821b49f3cbe8a925c7e22c12a6e66754eeb74db83`  
		Last Modified: Sun, 27 Dec 2026 00:13:40 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e2f264e8795db6ef392141546ff8ea116066fb981bdfc9c674dfc3ff57e88058
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f399aa7ea977b5d3be2b2b538fa106624431eb30ef968b27d2213aaa8764686`

```dockerfile
```

-	Layers:
	-	`sha256:8b361b6b705cef66bc884309888033aa1fcbd6d63b495c74589b1997f933c7ca`  
		Last Modified: Sun, 27 Dec 2026 00:13:39 GMT  
		Size: 6.3 MB (6334557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1938dc423e9b51805127650135fabaece8b5b3ceb4e96ad7bc30443b269cf3bd`  
		Last Modified: Sun, 27 Dec 2026 00:13:39 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:3646778aac7ecb2cb6c3d20ce22dbbe81e694c80f38d05b43bf7f9d70e3355ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **408.1 MB (408056307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0de29cad6ff85fe10ab061ddd331a074501bfc33c684c96d696c11ac84dc8375`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:36 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:36 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:12:42 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sun, 27 Dec 2026 00:12:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sun, 27 Dec 2026 00:12:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sun, 27 Dec 2026 00:12:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sun, 27 Dec 2026 00:12:44 GMT
ARG USER_HOME_DIR=/root
# Sun, 27 Dec 2026 00:12:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sun, 27 Dec 2026 00:12:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sun, 27 Dec 2026 00:12:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9399d44d5d67ed691d8a2b98b65d8d3c70f6282fcd8cc83c45f881fc5cb357b6`  
		Last Modified: Sat, 26 Dec 2026 23:29:24 GMT  
		Size: 156.3 MB (156293533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe91cdd2007a4dc53454a14521a56af441589a9f6c2a6bf775ee85b26b9579c3`  
		Last Modified: Sun, 27 Dec 2026 00:13:32 GMT  
		Size: 175.1 MB (175083664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d52a326b0bba3d65cdeb0f9aa7ac83a88ed1457d03752e67053d4aa54fbc7af`  
		Last Modified: Sun, 27 Dec 2026 00:13:29 GMT  
		Size: 13.8 MB (13764975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec36d0f632e5b0875fecf993685c7537ab5d55c60faa648579c5a4ea2ad5e602`  
		Last Modified: Sun, 27 Dec 2026 00:13:29 GMT  
		Size: 9.4 MB (9401473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89368b2d5e929403164f0ae9fae6cc93d93d7f7f0374f2fc1f2962dc71245dbb`  
		Last Modified: Sun, 27 Dec 2026 00:13:27 GMT  
		Size: 879.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31749e4b5b89df23b0f0020d39dd0bf9ea90ca8fae7c856e4c001949327f0707`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:45a47858debf2d1b5428360f7b7536a47459bef5c198478d06149246f4d1fe91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6c26bb40dae8af558e3ac17bb71a4f9234a6962e98b035bb9003572ebe551d1`

```dockerfile
```

-	Layers:
	-	`sha256:89ff52a033e10671356c052c36fa71fbb3b51d2a4697ea9b57f19f41e0fa92ed`  
		Last Modified: Sun, 27 Dec 2026 00:13:29 GMT  
		Size: 6.3 MB (6333524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14b926a485c2642e0f10a2185ae5e85070cb8bcdaa5425e1b7a0bdf4fc6ff307`  
		Last Modified: Sun, 27 Dec 2026 00:13:28 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
