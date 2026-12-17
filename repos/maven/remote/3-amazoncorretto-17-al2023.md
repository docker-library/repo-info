## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:798d5ab55e7dfe95e2d0af27b3384445ed77244dba383013947fca37d2fe25a2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:ef07ad0521873344b2807d4204bbeb0a98f8d1bd784a7158c539142c91692721
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **409.2 MB (409184231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:247f0e429bf93b42a0b28b44f37073a402dd8971a8a4af71efd80fc35309d22b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:29 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:29 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:29 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:29 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 02:11:46 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:11:48 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:11:48 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:48 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:48 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:48 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:48 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:48 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:48 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:48 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:48 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:48 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:48 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:48 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5009b06f7412f092e906c4bd0654f5630dab6ecbe34ff3f43c659da19ea2c41`  
		Last Modified: Wed, 16 Dec 2026 03:21:18 GMT  
		Size: 157.4 MB (157428727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e41a3cb068506b70993c3abe340b22f6b12c777cc72c4609891ed655206abcee`  
		Last Modified: Thu, 17 Dec 2026 02:12:40 GMT  
		Size: 174.2 MB (174207576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80fb664818c89d1aa9837d932ac82a0a9a6fa8f40b2a22fc9a5caeaf90e33eb5`  
		Last Modified: Thu, 17 Dec 2026 02:12:36 GMT  
		Size: 13.5 MB (13521510 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a732a2f8c17d6b0ba13b4d8f53a0210542d8e92955662d5937204ae040d6f8c`  
		Last Modified: Thu, 17 Dec 2026 02:12:36 GMT  
		Size: 9.4 MB (9401490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b14d10e3506a7b321b6989b915174e8180c410d3541362e8c88e356d755341d1`  
		Last Modified: Thu, 17 Dec 2026 02:12:36 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f480f410a64d3a6f4f0e6fe2cd699c65d9d73fbdae8bd93183cde577e91ba147`  
		Last Modified: Thu, 17 Dec 2026 02:12:37 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:207bb7edbc6006c00d5f419e427e409ada8b8b8ab6100a37bd154b327a18dfd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d059ffb0aec528ad1f39873535ecc154f483fa522106f7541c580d5b2ecb53a7`

```dockerfile
```

-	Layers:
	-	`sha256:3f82ade8efa7ef1da6d151c074060868e4a68881450722a9e5eef302318e26f0`  
		Last Modified: Thu, 17 Dec 2026 02:12:36 GMT  
		Size: 6.3 MB (6334555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1cae02555d61e1741597ea6d6364a217e49eed5aa22a2d42ab83c2d6fa7ce15d`  
		Last Modified: Thu, 17 Dec 2026 02:12:36 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ca3455471d3ba533a055ea34559fe7c2692cac3873ba9a1f97a14fded0340b6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.9 MB (404929368 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df546248a2169a03092651ccc3667db87df2246b774f1612b5e1e91e5dcfc0fd`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:47:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:47:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:47:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:47:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:47:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:47:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 02:11:39 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:41 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5990ced06b50d2a31b8ac114055219071d7befd8c3af79a341a3172b755b9b`  
		Last Modified: Wed, 16 Dec 2026 03:48:48 GMT  
		Size: 156.3 MB (156292760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6f0fd7c0c7c2e63d07d4089f87f827fad3086aaed99b4b24a5e9c3f65134ce5`  
		Last Modified: Thu, 17 Dec 2026 02:12:41 GMT  
		Size: 172.0 MB (171980988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f21a74460980bbdba8de751912746c4cf706694005f295097059881ef984f00`  
		Last Modified: Thu, 17 Dec 2026 02:12:38 GMT  
		Size: 13.8 MB (13765300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c63caefbaf55e519271ee8074791d70982dbf322dfbaf4f09c999790955ffa73`  
		Last Modified: Thu, 17 Dec 2026 02:12:38 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cc7ac034bce6d76ce8774b81ce203d86be61bbe5fcc72fb8a16c090d7b6a977`  
		Last Modified: Thu, 17 Dec 2026 02:12:37 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6cd3a8c8f45f80b0d6ae0a44b825f8bd27bb3c06eb022d1089dbaf70af6c1e1`  
		Last Modified: Thu, 17 Dec 2026 02:12:39 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d63bc39f1f7910c0792405d0bb8bb6d1bb64a26137629af8388f0d6fe959076f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da4514f53a7d10e77e21a99604a034ddb70d442d6f4e820ace9f21df29a6f518`

```dockerfile
```

-	Layers:
	-	`sha256:9d880817d62f1297fbfc333070d3ea32c32c8bee8f01b9af75742aafaff5fa9d`  
		Last Modified: Thu, 17 Dec 2026 02:12:38 GMT  
		Size: 6.3 MB (6333522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6fbd221481c6abb2e44ef11546c008e44bd28658c5eda7abb2e7d67c854e1a5`  
		Last Modified: Thu, 17 Dec 2026 02:12:37 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
