## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:22819564304e216b6ddfab21a3e4baccf05b0fe296878c9544dd8027e2a7c38f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:9c65a388986f62e34c7c465d6853a02f62e22ef412ad454ff2567608a63813d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.3 MB (405291449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39e9f7f719b7a1bd4a26a6ca4bf402ff6348ca5b453506ac8f1d136d6dcbfc60`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:19:20 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:19:20 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:19:20 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:19:20 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:19:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 02:11:47 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:11:49 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:11:49 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:49 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:49 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:49 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:49 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:49 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:49 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:50 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:50 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:50 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:50 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:50 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25f1a0f1127440feea8ecc1b634bb1147e004574211130a05b90345cf08bf382`  
		Last Modified: Wed, 16 Dec 2026 03:20:06 GMT  
		Size: 153.5 MB (153539517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79a8170a74f995f0e89d4feace4544a99d722a4118710d0871c18ea6adbf0861`  
		Last Modified: Thu, 17 Dec 2026 02:12:38 GMT  
		Size: 174.2 MB (174205247 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42940819738939366c77031163acd30079f9c0994266f5e88575fb1b7a55f075`  
		Last Modified: Thu, 17 Dec 2026 02:12:34 GMT  
		Size: 13.5 MB (13520267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:351cbfd6d3d55585fdf2228757a02d9bd933b68c2391eec14c9b4c8e130d803d`  
		Last Modified: Thu, 17 Dec 2026 02:12:34 GMT  
		Size: 9.4 MB (9401490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee1e81ee37d73c9b09d794191bafa495b5d53e5a183c8ec1a8b221093f39ac50`  
		Last Modified: Thu, 17 Dec 2026 02:12:34 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f3b82dbaf600720ff3c38db0d988c54b1accc70cabaa1499f59447a989c9094`  
		Last Modified: Thu, 17 Dec 2026 02:12:35 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:c280580e72d113960cf77e04edab660a3c674b8c896992865e19a379db5c71d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c56777c4617a216a9cba513634c96b0295b15f5ca25f8aa3d84fb0c84f1daf3c`

```dockerfile
```

-	Layers:
	-	`sha256:e8025ecd0898a5ce6aaba966682089c4fc86fa9109c803e500f0e309b519a398`  
		Last Modified: Thu, 17 Dec 2026 02:12:34 GMT  
		Size: 6.4 MB (6359234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:403c2cb7c88f94f414a28c9000ba942dc2a4a2576c5f1e765db6ae91e8d5afcf`  
		Last Modified: Thu, 17 Dec 2026 02:12:34 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:5c19bb602a5ab847169703ca5641ab8f7ff77f7108b0157da67ea194ce63d6b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.8 MB (400770984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e32d3812edd64108f24e8c475163f6c885d02041442548d338a1e0bd80eee8d`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 17 Dec 2026 02:11:28 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:11:31 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:11:31 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:11:31 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:31 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:11:31 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:11:31 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:11:31 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:11:31 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:11:31 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:11:31 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:11:31 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:11:31 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:11:31 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b044a4ccb3d5451d3334acaa30d7902319a95fd82c64285e8cf7908f37d8da`  
		Last Modified: Wed, 16 Dec 2026 03:51:13 GMT  
		Size: 152.1 MB (152133963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d60ad313618c41d45339c988ef39746921044e67620cb83bd88900420a00cbed`  
		Last Modified: Thu, 17 Dec 2026 02:12:27 GMT  
		Size: 172.0 MB (171981170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7564265a11523d0969db0e1d3296fb1ca00a315a8315878b946c52238ce6c20e`  
		Last Modified: Thu, 17 Dec 2026 02:12:24 GMT  
		Size: 13.8 MB (13765531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:902fb61ab936ef42fb310c18299527460fe18c3fc787f670443026042521bc61`  
		Last Modified: Thu, 17 Dec 2026 02:12:24 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afe08ad90e76c3fa0848ac501fe044cd43ce1a83c35f52f37c4b0332b2bf9f8b`  
		Last Modified: Thu, 17 Dec 2026 02:12:23 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78b5152e67360295bf60d67808511f6bd1e8a2c7131d8ef7767afc6e5b0cfd96`  
		Last Modified: Thu, 17 Dec 2026 02:12:24 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:a4d9cf364c1677fa6d363fd054f9db79efdf1b4af208abab73f4c58268e77a87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6376527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f6a10a3e071b8162ab39f7aecbaa92000666bd6e5b9a40539a903bf3b0f179f`

```dockerfile
```

-	Layers:
	-	`sha256:7d3346041221211df3171d646fa0b9ff29f500e7e43e4f8f4c1bc7819de7d09f`  
		Last Modified: Thu, 17 Dec 2026 02:12:23 GMT  
		Size: 6.4 MB (6359044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:567336a6ac1ce9da356255933df326e9c4702af753f1fa1c036c0d33cf852695`  
		Last Modified: Thu, 17 Dec 2026 02:12:23 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
