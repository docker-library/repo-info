## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:e5e46a2d29dfe40cd287813327468addd84c498c5b3cbb2daaba913601eb18ae
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:8c31322a023770bd2b42fe10932c770e03be094115a33b8f80bd669bf866bd71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **432.2 MB (432204204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4c08b0768f0ee9926fe29e60f84771d8b812d447c52f34e3001e13fdd604f47`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:25 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:11:25 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:11:25 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:25 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:25 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 02 Dec 2026 08:38:31 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:38:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:31 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:31 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:31 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:31 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:31 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a1b6c2b650cdf38f05282d1aea6d2169a21b4bd145754596610ed2ce67d90c`  
		Last Modified: Mon, 23 Nov 2026 21:11:49 GMT  
		Size: 189.6 MB (189647744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b074a8c613c8320cf6c5bebd67aaee047faa6c368c75795e07768cebab827d7`  
		Last Modified: Wed, 02 Dec 2026 08:38:54 GMT  
		Size: 178.6 MB (178638997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4d6e63be96ae6d07ac1993e78a41f0ad64d838dc6aef569c8d9c0350bf2a2e1`  
		Last Modified: Wed, 02 Dec 2026 08:38:50 GMT  
		Size: 9.4 MB (9351285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ad73c160b0f2f3b29c79947a9e7ece6524e2022fa7b9173efce88e86cdc5013`  
		Last Modified: Wed, 02 Dec 2026 08:38:50 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b72bb3960a6c7c68b6e022150cc507042c34b5d3fae7a6979be6bacccda63cf8`  
		Last Modified: Wed, 02 Dec 2026 08:38:50 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:f34950950370ac4920c5aa57751138a6d453a49a6584032e4348900b4d557b2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6237573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50f489295ffcbd6a19ae55ca0f1d6bdcb625e1c185d5914194bac89ef715be4e`

```dockerfile
```

-	Layers:
	-	`sha256:dd8fd8a2bad312a8af7e913f97dc5edcd7b87a36296a7031d1e299694c68220b`  
		Last Modified: Wed, 02 Dec 2026 08:38:50 GMT  
		Size: 6.2 MB (6222056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9224c2e029cb11940af5216b96cf75cb79a61dc3075d74469215da30293de83d`  
		Last Modified: Wed, 02 Dec 2026 08:38:50 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:a5d690e5cfa7af63fb72c71fa79cd7e6b150f064aa8e7621495560d52efb47e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **427.2 MB (427197530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d6d7f8e5fd9b61a5f497b2de1403134b3bbe8151d8391f3919518c3408a779b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:01 GMT
ARG version=25.0.5.1.2-1
# Mon, 23 Nov 2026 21:12:01 GMT
ARG resource_version=25.0.5.1.2
# Mon, 23 Nov 2026 21:12:01 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:01 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 02 Dec 2026 08:43:41 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:43:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:43:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:43:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:43:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:43:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:43:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:43:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:43:41 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:43:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:43:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:43:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b406688ee00fd400c56ad12e24ded075440fcfeda6a064bc506f8bca3bc1262`  
		Last Modified: Mon, 23 Nov 2026 21:12:28 GMT  
		Size: 187.5 MB (187535191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84fb1a0a27fd02c84da3e9e0414bec84a44a86bb7f893bfa25e0acb0054997e6`  
		Last Modified: Wed, 02 Dec 2026 08:44:04 GMT  
		Size: 176.9 MB (176860460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1889c1c904bcd1ebf332883c0662f193552aea568fcf2713c177885414fe91b`  
		Last Modified: Wed, 02 Dec 2026 08:44:01 GMT  
		Size: 9.4 MB (9351290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb7aaffc697fb4464c4198d846ee7d0bcc60f45d9b181839a6462f27202731f`  
		Last Modified: Wed, 02 Dec 2026 08:44:01 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0acac13768eebae2df930393f296c571f051b2c8471684a735161ee6ae37a5f5`  
		Last Modified: Wed, 02 Dec 2026 08:44:01 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:b7df306b53e47afb1784ceaeedad77c838f075477d8015ff73e7c03b4d766de7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6236723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f2dd60c335c518065d4aa9512519b573d12b707ffa48a3c0ae1494ca003bf15`

```dockerfile
```

-	Layers:
	-	`sha256:86a7667107b7e198483833b491838c35b50e50057ff4ae7ad0769cdeaeeae6a0`  
		Last Modified: Wed, 02 Dec 2026 08:44:01 GMT  
		Size: 6.2 MB (6221037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:949b44a3ebf69d60d9805304396f2c48e3f9c75ddeca51f3644727bc5da7cf01`  
		Last Modified: Wed, 02 Dec 2026 08:44:01 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
