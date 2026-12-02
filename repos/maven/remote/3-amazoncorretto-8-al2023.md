## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:ae91f98176c9b013ffe8cb6a57cc6575adc447a0b9b038c25ab6d3c346dceed6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:82788e4aa556b5ac357db302346fd4fecb8613bb5498e9d68d54f3070e305e1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.4 MB (363357013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:416937cd91bd55fb88c37b33194d5f09608d6ab263e7479937c69b7d81e0932a`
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
# Wed, 02 Dec 2026 08:39:11 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:39:13 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:39:13 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:13 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:13 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:13 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:13 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:13 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:13 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:13 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:13 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:13 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:13 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:13 GMT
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
	-	`sha256:abfd6b8476fca3db662d15038c48ba2edc1cdc6364d0144bba48b1391db9c568`  
		Last Modified: Wed, 02 Dec 2026 08:39:33 GMT  
		Size: 167.8 MB (167807160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eca5900b8b8d5e5b3ab36f79e30226e08929f7bbc118960046f40a3995639a86`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 13.5 MB (13504438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fecf47bc04f7482368f1ab12a1bdf8bdb1cde415b5384a4984b0fd2c25d15d4`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29d2da3eeb68bf948b688791e3c534f1cf8ea1945ef4b042582bada6d9d8ec1`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4871067e8d4edcbd564a55bb38ba2b3d241a9e673a4ad8213ca51a1832a1f70`  
		Last Modified: Wed, 02 Dec 2026 08:39:30 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:862de1376eef4b2f42e44061d5b4188bd27cef3c689053a3ff1dc8031a5b3ce4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c394feaad4a81f08a54e55c28e5600b98fd752b300334fc8e3811c0c2126273`

```dockerfile
```

-	Layers:
	-	`sha256:e0c224d7137b224df526529f5caccfb68ac605b1949bf1efc410f99773b90b14`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 6.6 MB (6622719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433fff35e4a582656c45cb72031c5b9c57df3ac608a2771660d394c6ae9e7138`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 17.3 KB (17289 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b9e607a66ffbc0dc04f657de4c6125522d4681c89b363e636cc79a28091d8848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **360.3 MB (360344905 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9648f4dac40348b760f7362e75db63a95f445fc6cacf6219a4178baa667c2c5`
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
# Wed, 02 Dec 2026 08:44:36 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:44:38 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:44:38 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:38 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:38 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:38 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:38 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:38 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:38 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:38 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:38 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:38 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:38 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:38 GMT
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
	-	`sha256:2c46371e4f95356959de01290460b1908f790d184e8e40264d9b37ee2d24d408`  
		Last Modified: Wed, 02 Dec 2026 08:45:00 GMT  
		Size: 165.8 MB (165780387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e9fb68fdedaaff589df17e8d07630f4a165859518f89aabd110e6c090ef0d76`  
		Last Modified: Wed, 02 Dec 2026 08:44:57 GMT  
		Size: 13.7 MB (13747863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:396590da4c1f3592ef5107e47329a5e806cfaf85d86e26668c48d62b427ae8c6`  
		Last Modified: Wed, 02 Dec 2026 08:44:56 GMT  
		Size: 9.4 MB (9351281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cdd82dc5f388a61bb98700422ea31d96d9e001258a0354fe6aa5fef9efea296`  
		Last Modified: Wed, 02 Dec 2026 08:44:56 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee2d837f72a950647b63909cad7b29a8f41ac43f34a4bf89df781e3e08608e48`  
		Last Modified: Wed, 02 Dec 2026 08:44:57 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:b66e8e975e5f27ef2d41921f0c0b9f359a3332eb640bcd5ab35cf2fdc6894b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af87ce80dee66b8e68eefc0d81f9d899cd47792e82a0ea99bd252fcb77a595d8`

```dockerfile
```

-	Layers:
	-	`sha256:85846727bcebc07e58c254b43495cdc0c01c57487438b5c34742356df6127a06`  
		Last Modified: Wed, 02 Dec 2026 08:44:56 GMT  
		Size: 6.6 MB (6623009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5e189ef5e35741fc348848bc553e2b7f25337a461c27f140eebaaa1647408c2`  
		Last Modified: Wed, 02 Dec 2026 08:44:56 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
