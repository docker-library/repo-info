## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:3812afea84bbb3e39c590f9d44f80988e12ccf56351d8e5f7d3b6fedb3f5ce65
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:1895153f3bae83934fdd5e2cdb4076ac8ad484a2f76a04b34d9017f8002e203c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **371.6 MB (371564213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37bd722d2a02497ea409cc41ab61f3a2fb17287aa22cea5ca53e91986be78093`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 22:38:20 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:38:21 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:38:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:38:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:38:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:38:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:38:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:38:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:38:22 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:38:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:38:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:38:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029bd032c02202957edcf6c89a92ca5d24f99268af7bece3ff36bf89556b8bc6`  
		Last Modified: Thu, 17 Dec 2026 22:10:13 GMT  
		Size: 118.1 MB (118127443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b2ca0f61c1f3d33b9340513b47d5d88865f6f00530281bb425fc3402f2102a9`  
		Last Modified: Thu, 17 Dec 2026 22:39:04 GMT  
		Size: 175.9 MB (175882105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7b0b8dee85f0d2a63f123de41e5e729f65dc284f3d81d35bc82d0fe6589d53`  
		Last Modified: Thu, 17 Dec 2026 22:39:00 GMT  
		Size: 13.5 MB (13503958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ff8d4965a6e9afda7920d9d22defbaa59073572f2089e805f7b73c2691dd0a1`  
		Last Modified: Thu, 17 Dec 2026 22:39:00 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eefa618eb25fb0ed1fa9ede4fd981cf354137bced778a208082bdfb8803d2956`  
		Last Modified: Thu, 17 Dec 2026 22:38:59 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f846503f1bd8bf008241cf85b2fc48fea286304927da9c53862b24734f25b4f0`  
		Last Modified: Thu, 17 Dec 2026 22:39:01 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e5899c81a4c08c46a106a1f99fb3885ad434e77a31596da5704bb09b9527cfeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6745614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42344e918678f9ec24050d1106311136a8d7b80296ab50246328d5248ad89186`

```dockerfile
```

-	Layers:
	-	`sha256:911d5a6b1f0ae22e77d72afaec4beb76fc4344a60ee06389a224017b65a40fa8`  
		Last Modified: Thu, 17 Dec 2026 22:39:00 GMT  
		Size: 6.7 MB (6728326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:55419b8e8206ba90e424ff4b6b71b16859a7b3370fe89e5be6de8ce4a56ef4b1`  
		Last Modified: Thu, 17 Dec 2026 22:38:59 GMT  
		Size: 17.3 KB (17288 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:699edcd177139aad3c17cd73ac51dbd39f18a542c24a074fb6bc957d2fe3593c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **368.2 MB (368227586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c20bb958ea48047aaef5a1bf30adf643e23aec45b03d42050ad466ae535ac70`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 22:38:35 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:38:37 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:38:37 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:38:37 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:37 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:38:37 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:38:37 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:38:37 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:38:37 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:38:37 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:38:37 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:38:37 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:38:37 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:38:37 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12cd0427cd6602c6eeac1054e0b41469f9abc9fc79651b093a36d3361b4dd71d`  
		Last Modified: Thu, 17 Dec 2026 22:10:14 GMT  
		Size: 118.0 MB (118013078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d60ba832f9aaa40824705480b6085d4d20472be50d76a26f32d4e464bf0e6ad`  
		Last Modified: Thu, 17 Dec 2026 22:39:26 GMT  
		Size: 173.6 MB (173551563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd026d4758f0129783c8ed912f9f887c35a210a8f40a437e541a5f9dcb654247`  
		Last Modified: Thu, 17 Dec 2026 22:39:23 GMT  
		Size: 13.7 MB (13749257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6892d2e90d1d0461f356ded387cdeaeb9f7b5eee1c2f38aa55fb7baca0a1e57c`  
		Last Modified: Thu, 17 Dec 2026 22:39:22 GMT  
		Size: 9.4 MB (9401483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:218736b3935bbe808c4d496043044879f1e8340d9365f061ef4ced7440cf8f78`  
		Last Modified: Thu, 17 Dec 2026 22:39:22 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bd2d2a42131795882068ce19844a79c60d6e8374d33b30afc1a9592cae6bfdc`  
		Last Modified: Thu, 17 Dec 2026 22:39:23 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:7c1cba0dc8f186fc53c583d9dbe196470c2b275d9a754aaa769b8e9aa4a3198b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6746089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50b82f5faf03303ec0c0f7938f401e2c0209c1677fd9f2569389b3179eb8acbc`

```dockerfile
```

-	Layers:
	-	`sha256:8d98f25a9c0de07adaa311e9a15e4949b3ff34a0e4c9d16474149f89da86414c`  
		Last Modified: Thu, 17 Dec 2026 22:39:22 GMT  
		Size: 6.7 MB (6728616 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9f4bb1e30cbd9919b72826cbedd60c625aa61e498315ff8c63aa70e7e75e889`  
		Last Modified: Thu, 17 Dec 2026 22:39:22 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
