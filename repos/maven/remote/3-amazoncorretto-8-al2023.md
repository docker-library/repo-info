## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:251dbcdd7c4544b490bdf43622761c8cb076eaa249f81f427b162ba179cc75b7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:d139c58e9f0bfdd1be4d79f4dc96a74a909da45aad9ef1ca0a63e0106998f0da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.9 MB (369855221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a30b9ffd12943a4aaee8e7cc4cb4f5da94340a8f46fdb8d746c13096a1b221f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:12 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:12 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:18:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 02:15:42 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:15:44 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:15:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:15:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:15:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:15:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:15:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:15:44 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:15:44 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:15:44 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:15:44 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:15:44 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:15:44 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dffb6eab08fd006a7fd7f1e91a62b03d38245b3f82f62827617a43fdee2a3e2`  
		Last Modified: Wed, 16 Dec 2026 03:18:56 GMT  
		Size: 118.1 MB (118126297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbd4ad8de2d26ab31a0b0e9f34f9b5782aeae1760ef03c1e13eafb7738f0322`  
		Last Modified: Thu, 17 Dec 2026 02:16:36 GMT  
		Size: 174.2 MB (174197556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1afb81e5c4d7b83cb3fe186ffe2c29afaf415a73e5e9b727b3789b1535089a18`  
		Last Modified: Thu, 17 Dec 2026 02:16:33 GMT  
		Size: 13.5 MB (13504956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c28e73fd167c88fb078066d1d2441a2b20d09555517676ffa53af22519e85a78`  
		Last Modified: Thu, 17 Dec 2026 02:16:32 GMT  
		Size: 9.4 MB (9401485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c432a556a8447fa8a1e5cd656fcb2cdc7ca7ad689c55cf4fa02335d3f911da2`  
		Last Modified: Thu, 17 Dec 2026 02:16:32 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5694b2d73f96d860a24cf15568650305ae2df1357ce7acd1cc42d28af573c2bd`  
		Last Modified: Thu, 17 Dec 2026 02:16:33 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:f298385e90339ffc133afe273e876c8709d1af3cead755a8b82a957c8e716f4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6745613 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abec34b69761f31833bdb537d984a00818c49284dd876a9ca11c8e72afcb11c7`

```dockerfile
```

-	Layers:
	-	`sha256:2da380f579462c728f112c46fb978a88f223d5e0fee5fa45da6f800ddea8a140`  
		Last Modified: Thu, 17 Dec 2026 02:16:32 GMT  
		Size: 6.7 MB (6728324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41dcc5312db7d030916f939ba9c0fb09fa3c830073db9bc13b1ae64abda8e1ba`  
		Last Modified: Thu, 17 Dec 2026 02:16:32 GMT  
		Size: 17.3 KB (17289 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:d615ac18fe4a3f56bdfd2f9aa394e2adfacdeddaa33a18c73ef30f257d025aee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **366.6 MB (366625871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff2e0a5e417b8b36d6d97a3d8ee5fc72012e638b9049bfc649600091803c261e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:22 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:22 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:49:22 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 02:14:10 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:14:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:14:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:14:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:14:13 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:14:13 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:14:13 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:14:13 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90e15f3e8acc495a380fc8592497771e7204c0b3b8a231f28b542fabae69714f`  
		Last Modified: Wed, 16 Dec 2026 03:50:08 GMT  
		Size: 118.0 MB (118012831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e13a5c57ddd15827551572c3559454e915b36eb5104c7e074e2dff39e2d92b15`  
		Last Modified: Thu, 17 Dec 2026 02:15:09 GMT  
		Size: 172.0 MB (171975447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2374a02dd45c0e1813ba3d66c0f925caca792f6aea6f2f4987aceee8071f1ff2`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 13.7 MB (13747273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c32f782f496b5a43f6fe0fdd97f9706b08274a2a1d769d8ba44fbf17c6d194a`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0be47e0b2a6bbd8a92b8cd49a519f0f51dc4de2b58561129f2590ebbe50d926`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d47959a86d036ea8167f04889c38f50316165ad6ccb1da7fc18d5a2d4d28e62`  
		Last Modified: Thu, 17 Dec 2026 02:14:55 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e27cfcfcad9df2f61622ee098fc30101a46665280279150a8d96fd3d54e1d2b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6746087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d1d21f36df303f841faf58a5df740e0984ad191daf7bca16c8a939531e5a440`

```dockerfile
```

-	Layers:
	-	`sha256:b38ddd45c15ab9c8cb9ee5aedac2e4ac7564d8cbcac1c04e7721eb5afa419ad7`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 6.7 MB (6728614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:402130749ec7e836390819a6775241d3e8feacb6a72aa3b06cddb908246b7b78`  
		Last Modified: Thu, 17 Dec 2026 02:15:04 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
