## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:a74b1a3b520d7ad3e739b5a5e60987b3a05504aa21fcf88fc3cc422c8c605e22
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:6d7f648e0829f126efd52b7d5124c0331c4ea7d2d4addebc1603ce13d1eda65d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.4 MB (363356741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a49310442c28e2a6de4e19b7ac67681de6a2a87dea55f987950ddb95e1c9697`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:09:09 GMT
ARG version=1.8.0_514.b01-1
# Mon, 23 Nov 2026 21:09:09 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:09:09 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:09:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Mon, 30 Nov 2026 22:38:53 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 22:38:54 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:38:55 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:55 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:55 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:55 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:55 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:55 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:55 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:55 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:55 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:55 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:55 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:55 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9be86d11ad93807b97d160be6fa52b2874778559293143ff98da78f33eaa3a14`  
		Last Modified: Mon, 23 Nov 2026 21:09:29 GMT  
		Size: 118.1 MB (118127958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e082c7f30b4c944983e694e0cae6b0a9b2ae3f1de022251703e77a3ef06460`  
		Last Modified: Mon, 30 Nov 2026 22:39:18 GMT  
		Size: 167.8 MB (167806907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208722baaef55c41c40f7fa304f172895c0800b902b89573e8f9c6e36e706e5d`  
		Last Modified: Mon, 30 Nov 2026 22:39:13 GMT  
		Size: 13.5 MB (13504419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29de6bbf791b3e82b0239b90f0b5568a33e94c4340ab71234bca4d32e0461e4b`  
		Last Modified: Mon, 30 Nov 2026 22:39:13 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bfad4fbb9d9eaffdb036814ba742b6d7c0a3477bc850e7115ffaa003b32b78`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f26d38754bca719c78bfe5829759ba606eb6a8f6ced05545b4ca2f6c9d5c3d0`  
		Last Modified: Mon, 30 Nov 2026 22:39:13 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:0105cbc65ac32f2258f5c19827461d162b2ab9ce216c731129d233e291b8693d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9764b73530e8256f1d2975b7b9c5733c5bbc384ffe57089c18a31651315e5ba0`

```dockerfile
```

-	Layers:
	-	`sha256:53aeb988253c4fcc6c5cf9842b8b4a1a56f88c4d5d716f1ac6298b1fbfafd751`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 6.6 MB (6622719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1673d9b5020bd6da539b9d35241ad6de07100edc01c3c21849c87fe665250d45`  
		Last Modified: Mon, 30 Nov 2026 22:39:12 GMT  
		Size: 17.3 KB (17287 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b429c33ae1a78ea58cc0c29aed21163a4c5c9edf97bbc82378836789c46f5335
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **360.3 MB (360344990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29991b73d7fb7aea6cabce18e14b1992af85f917008894b07a178241a9fd71d0`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:09:15 GMT
ARG version=1.8.0_514.b01-1
# Mon, 23 Nov 2026 21:09:15 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:09:15 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:09:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Mon, 30 Nov 2026 21:40:26 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 21:40:28 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:40:28 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:28 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:28 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:28 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:28 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:28 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:28 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:28 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:28 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:28 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:28 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb26effad6026f0185a934ad0ff15e72fe0cda3806ef027d9afaabfa478b01c`  
		Last Modified: Mon, 23 Nov 2026 21:09:35 GMT  
		Size: 118.0 MB (118014782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b30e43f3925da0cebe26f0d3011f8dfd2ee0d155e3f3bc0bbfa892cdd8465ea`  
		Last Modified: Mon, 30 Nov 2026 21:40:51 GMT  
		Size: 165.8 MB (165780513 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09a230e1573e4a8ce21eebda65d72da2ddd428b76486f12e8e576beb4d1fa0b`  
		Last Modified: Mon, 30 Nov 2026 21:40:48 GMT  
		Size: 13.7 MB (13747814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504767631131025ed8c855190826ec40896b47ce16ddaa1e935b0065c3faa03f`  
		Last Modified: Mon, 30 Nov 2026 21:40:48 GMT  
		Size: 9.4 MB (9351289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bbe41768b83942791fa81a6f7522889be79acf84db158bc96c663b286c54748`  
		Last Modified: Mon, 30 Nov 2026 21:40:47 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fa6864be8ff59d0e97c8a15f0f0d41422a5f659745fa2e9c8095fcc65ef7276`  
		Last Modified: Mon, 30 Nov 2026 21:40:48 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:9b47a4920083dab5f7614a8edf837f8eeab7a79751a700681bc86f9e7e8ebd86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09216c8b27fd448b5401d091c5baaa4a19551f258675f9097ac4d4cf0f673000`

```dockerfile
```

-	Layers:
	-	`sha256:5df4df81eaf53a674f1d9716da595ca692cf8fba21f91571b5eac647668fe41a`  
		Last Modified: Mon, 30 Nov 2026 21:40:48 GMT  
		Size: 6.6 MB (6623009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:47e867ea6b3b1f332fbec8594118ba1a361994d9faec33abccb8ffad9b7f9bd8`  
		Last Modified: Mon, 30 Nov 2026 21:40:47 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
