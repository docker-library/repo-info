## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:ca6a3d9adc6f901a3ed1c5ce15d4c662cbe5d9ea8b0da610c1c05c415f2b43e3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:0017b0efad86ae881b1303d6b89e519c8219b18a76ff6e85ef2e1673fd6f0eb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.2 MB (364159164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8810b198cf30b8295e803c7a0730f6ab80e8e0852c7c4f335cc8f909d621fd47`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:01 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:01 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Fri, 04 Dec 2026 04:12:17 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:12:19 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:12:19 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:12:19 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:19 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:19 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:12:19 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:12:19 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:12:19 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:12:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:12:19 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:12:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:12:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:12:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45603a13293e4efb94e28ef88c3345d9842827c95b0511299ee7081171c54283`  
		Last Modified: Fri, 04 Dec 2026 03:09:19 GMT  
		Size: 118.1 MB (118128093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82c398f00ae75f2faed158eeddd04f1e9aaaed8e83cc5108eeae6af5d1f6d7b2`  
		Last Modified: Fri, 04 Dec 2026 04:12:40 GMT  
		Size: 168.6 MB (168608454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd5495a3fd15c063452ade5a0abdefbae31f49b0480fbac2c10fedff65798404`  
		Last Modified: Fri, 04 Dec 2026 04:12:36 GMT  
		Size: 13.5 MB (13504499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ff81db50e65c03688ac060f9a9248cbf90800c062158d31bf640a845f9fb98d`  
		Last Modified: Fri, 04 Dec 2026 04:12:36 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b025d17e876b14d8def469f8b2e6bd60ef9bf967468046affba9330c02199699`  
		Last Modified: Fri, 04 Dec 2026 04:12:35 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f345450e35ebdf7a0a36eeb91b8f97ad2bc16c3fdd23de11205c9cbb16da9c7e`  
		Last Modified: Fri, 04 Dec 2026 04:12:37 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:b72656e93ec0c320c6b2d6d06c68dbdaac13f4cd0abc52ddd27dad755ed10ec4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69657237ecbc5a99d9292f74f6cbdf3a60504517a45d8bd353ae669d4fe5f740`

```dockerfile
```

-	Layers:
	-	`sha256:3bad74e0fb53c75cfbf9ced7b1f6ae7e02ce66e1757e1f05f01700a6d541694d`  
		Last Modified: Fri, 04 Dec 2026 04:12:36 GMT  
		Size: 6.6 MB (6622719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2dbea72d6cbcdffe9f139315d1dce47fb83bc6793ec5955b7451c44e157f9f84`  
		Last Modified: Fri, 04 Dec 2026 04:12:35 GMT  
		Size: 17.3 KB (17289 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:ca330be460075d0e323ae62c35fde7e70d21a7b7290d1fd87fe91299d6ac988b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.2 MB (361186598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12b61c567cd5b7858a844451efebdb35facbbad78ba3c65bc2d0bddaf0b26dec`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:10 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:10 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Fri, 04 Dec 2026 04:12:18 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Fri, 04 Dec 2026 04:12:20 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Fri, 04 Dec 2026 04:12:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Fri, 04 Dec 2026 04:12:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Fri, 04 Dec 2026 04:12:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Fri, 04 Dec 2026 04:12:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Fri, 04 Dec 2026 04:12:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Fri, 04 Dec 2026 04:12:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Fri, 04 Dec 2026 04:12:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Fri, 04 Dec 2026 04:12:20 GMT
ARG USER_HOME_DIR=/root
# Fri, 04 Dec 2026 04:12:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Fri, 04 Dec 2026 04:12:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Fri, 04 Dec 2026 04:12:20 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed077e3695bb23085f706ac05af5a9f8c4f88bec8904ecefca9ebd37ed3d28c9`  
		Last Modified: Fri, 04 Dec 2026 03:09:29 GMT  
		Size: 118.0 MB (118014786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86580ce5e246e063fed2dca47943c27135954e2d2b4f4606e469cb6201acc508`  
		Last Modified: Fri, 04 Dec 2026 04:12:42 GMT  
		Size: 166.6 MB (166622385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:308dfa3b93e9e4b7083e92235292178ce73de1e937da6553a13fc0a38bdee734`  
		Last Modified: Fri, 04 Dec 2026 04:12:39 GMT  
		Size: 13.7 MB (13747778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33ba772c7814a5b4ee0d3a309361dea5bfa20903f162ac2f6afb3f43e23b191e`  
		Last Modified: Fri, 04 Dec 2026 04:12:39 GMT  
		Size: 9.4 MB (9351270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:609e2232c8e7eb6c7bb5cfaafe3daed70df2ce0a42685abeef508728431e84f0`  
		Last Modified: Fri, 04 Dec 2026 04:12:38 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77206966f98bcadb4309f6f2f88d6c0320afcb4a236302e0109d0b531efb080`  
		Last Modified: Fri, 04 Dec 2026 04:12:39 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:9bdd7260efb4ddb447afc269b316b0dba2453bf70e625f26c6d079062439816c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e93e8e15c7d1c523084c90537aa92a5b96b891a65c451634091f6b3870419ab`

```dockerfile
```

-	Layers:
	-	`sha256:4491262f16f916c32e40d9c1901a333192eec9dd1be6b74edd8e8fd45b77acb5`  
		Last Modified: Fri, 04 Dec 2026 04:12:38 GMT  
		Size: 6.6 MB (6623009 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc6b644e9c490d154a87b527854766ab5e026ce621a85a4676abdc7249086789`  
		Last Modified: Fri, 04 Dec 2026 04:12:38 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
