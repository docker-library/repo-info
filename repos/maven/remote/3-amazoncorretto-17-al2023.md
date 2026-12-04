## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:1a4d18a6328b4f5428112ae0f88f0e2062158df59c8cf29d9ef3793586ac6f5c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:851a7331c9802055f570fea4f44cff3868fb4f42c5e5c5b8b5fa34288db2a1dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.5 MB (403486414 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6431eed734e0e7b068537bbfcb2ee890f4c7222840a2749550a70f8933619076`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:25 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:25 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:25 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:25 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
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
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8110f5b760e7e7f305dc1af789ce6444932301f24f3c4f75436275671888685d`  
		Last Modified: Fri, 04 Dec 2026 03:10:46 GMT  
		Size: 157.4 MB (157429289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcaa040222584daaf696f529567c85f45d6f457df778438a7bdb0ad9ab4d0c21`  
		Last Modified: Fri, 04 Dec 2026 04:11:44 GMT  
		Size: 168.6 MB (168617291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:552e25a4e6b3d33f4765a81da117a594d2bcaa2ffa1c68b7ba534768f84e1561`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 13.5 MB (13521715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc0fa6c5fd10b40655968a38c1368a6ccee7d51ef8b5125974089db1d379badb`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8fbe4b37d523ab82562b76b5f9e7046216f6e60ab313bc97ff3f4afb1683010`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f145b50d2c53a27ac1ba4fd228f9b7b2305d49f69c6852cf7b9b5c9cf9ac7b`  
		Last Modified: Fri, 04 Dec 2026 04:11:42 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:6f78d03fc23c84c70c2f670660144b3e8582d358e5257cafef5e313e61b8843e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6263595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f5d0532d4616213287e1228ef756d5a361d6bdd1c65e410e38e6999f7f9bec4`

```dockerfile
```

-	Layers:
	-	`sha256:5a45893e106afc0222a2a0391a9290036acb1628f125947374abc69e670a11ea`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 6.2 MB (6246296 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0773be34dd29919b5bb321bf6021a1c732cc64f879f4fcace9680656881135a`  
		Last Modified: Fri, 04 Dec 2026 04:11:41 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:f9df6fd3a2722b331518b6ea270d1eec4fbefd6f9ad930d5ae6f12ad70953385
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.5 MB (399484567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09a8afc84de99d2ea058a7c690beb7d6b8854ba6c47bc767d0f98f96ca3f38c2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:34 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:34 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:34 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:34 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:34 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Fri, 04 Dec 2026 04:11:19 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:11:21 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:11:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:11:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:11:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:11:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:11:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:11:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:11:21 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:11:21 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:11:21 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:11:21 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:11:21 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f918889f72c007e2f242909b6f550ee72c01f626fdcd5741b96d32e0736a25`  
		Last Modified: Fri, 04 Dec 2026 03:10:56 GMT  
		Size: 156.3 MB (156291151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:596162d301201fc28c66b0b155b8cb8db73e07e2d14efd95258539a4fd6fbb92`  
		Last Modified: Fri, 04 Dec 2026 04:11:43 GMT  
		Size: 166.6 MB (166626904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ef90c1e7143599bb49d8e8803b3107e71734899459f51fa5b057603048f6b19`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 13.8 MB (13764867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65e331c17a28e157f94cd6e0abf185483b56add3ca164197e6bb02e6824557cb`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 9.4 MB (9351266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4535bad8811a61a72f9994c8d41d10a314ad12371129ecb0e72252d8a8a1539d`  
		Last Modified: Fri, 04 Dec 2026 04:11:39 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd14c6f54ce3d4336774b3b865e0b61a164f51cbc6aaa43d208a9af6f754f77`  
		Last Modified: Fri, 04 Dec 2026 04:11:40 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:23d5a42378617940a66d0aa5e1ecca931795fe88794f084f9d87a14138a25763
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2008928ccefe176ae3809a62af4fdd3763d4dfd7dd6341fb6047f92affc967d2`

```dockerfile
```

-	Layers:
	-	`sha256:5fcca6645bca54fb1e02f0cc6d6ab87852d954b7fd2f58103f676f5608b35051`  
		Last Modified: Fri, 04 Dec 2026 04:11:39 GMT  
		Size: 6.2 MB (6245263 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad6b2307fa8b1b79928d90f15b8bcfca574fb9aaf1c1eeeea88b6986678c2b49`  
		Last Modified: Fri, 04 Dec 2026 04:11:39 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
