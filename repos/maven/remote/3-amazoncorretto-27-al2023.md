## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:d5c7931650021c513927e2fef1c77cfb4666a94124effeae3f4197c539be2604
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:f6127412616cf44ac2e3f44b29f7d051f09b6dcd10037c6591f61eea05813b12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **434.6 MB (434575388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f2d8e2732d4a6bbb16ea19dca4fce0424d42b2f7e16edc129486715b9c5457f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:03 GMT
ARG version=27.0.1.1.4-1
# Mon, 23 Nov 2026 21:12:03 GMT
ARG resource_version=27.0.1.1.4
# Mon, 23 Nov 2026 21:12:03 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:03 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:03 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 22:38:29 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:38:30 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:38:30 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:30 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:38:30 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:38:30 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:38:30 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:38:30 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:38:30 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:38:30 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:38:30 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:38:30 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:38:30 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1717f9b0b98bfb08e823ec71fb79b4dd96d1dd07eb65bfa718200690b9464de4`  
		Last Modified: Mon, 23 Nov 2026 21:12:25 GMT  
		Size: 192.0 MB (192023230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f31c79aef47b42ac52f5d7892fdd369b35ace3c64d7e9a3ea4756e3032b93aa`  
		Last Modified: Mon, 30 Nov 2026 22:38:51 GMT  
		Size: 178.6 MB (178634703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d9e35d30bf7bb89a0e807f354340d92b5135f69cf21051f35cb4b33a236bd4`  
		Last Modified: Mon, 30 Nov 2026 22:38:48 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24eaf6bd8a51adb8f43fcbad37f9b12c1ad1e7acb7b44e130bb1f38439d363d9`  
		Last Modified: Mon, 30 Nov 2026 22:38:47 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892de8c0d37ab265770916223478f05373f0fbb29b0de15cf71b7fc4e0342387`  
		Last Modified: Mon, 30 Nov 2026 22:38:48 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:40568eca66bfbc8fece50c888e16c5ebb0fcc94c7e0bc558199db088b1c3e8d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:119cc9b00b77b83ee9aaf22d389b6871c4e9e97c71f385ce740b13c2ddc68abd`

```dockerfile
```

-	Layers:
	-	`sha256:4dee68c444e44fa1cdc88e67ae816c24c0f512c315c6ebc2ff8e59f322d07baa`  
		Last Modified: Mon, 30 Nov 2026 22:38:47 GMT  
		Size: 6.2 MB (6215117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2cdf137b1880a5d193bed99225c14d463e0cc7b07e9211c5eb6e0a4e8bb74b1`  
		Last Modified: Mon, 30 Nov 2026 22:38:47 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:901e43abaf6a56197b0787f3e3ecef69a871214eed03723b7edd21eba4a817bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **429.9 MB (429850050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12c1e699a7b142940a2040a856a43aa308d0417220e4e87a808326420e94195b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:12:30 GMT
ARG version=27.0.1.1.4-1
# Mon, 23 Nov 2026 21:12:30 GMT
ARG resource_version=27.0.1.1.4
# Mon, 23 Nov 2026 21:12:30 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:12:30 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:12:30 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:12:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Mon, 30 Nov 2026 21:40:09 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:40:09 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:40:09 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:09 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:40:09 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:40:09 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:40:09 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:40:09 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:40:09 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:40:09 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:40:09 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:40:09 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:40:09 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0687269a2b943f4e29bf7eb92bb698ec1b3f4f1e862908a4347a89236116e81a`  
		Last Modified: Mon, 23 Nov 2026 21:12:55 GMT  
		Size: 190.2 MB (190189838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4433c9ebc418705513bd8615cee755ef22adfae31da517c703fc3da56915bc7`  
		Last Modified: Mon, 30 Nov 2026 21:40:34 GMT  
		Size: 176.9 MB (176858331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f184f203a2126807e4a5137c225181046a2ba58343c4d99420ae1c2c88b5106`  
		Last Modified: Mon, 30 Nov 2026 21:40:30 GMT  
		Size: 9.4 MB (9351289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4eca89e2bde817c231c9f2f72af5868c647ffd9817ee65b03683bfc69a04de6a`  
		Last Modified: Mon, 30 Nov 2026 21:40:30 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d2ac1991f3e9c14991223f074fca537e40087c3f4e2d302c8b56b0ac9dea5e7`  
		Last Modified: Mon, 30 Nov 2026 21:40:30 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:db109ec37cd1e5ebd5b86a795e8ec55d6931ebbdf359dadb4fcf38d45dd593f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc46c385fcb6af7544e7785f8dd1e6c47f61abec4a65277f7ba956875739d825`

```dockerfile
```

-	Layers:
	-	`sha256:a2d15078d9027d869c83d9ceed30518722c6ef7a6794c5bc8fc35f15523ab6d5`  
		Last Modified: Mon, 30 Nov 2026 21:40:30 GMT  
		Size: 6.2 MB (6214136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca50d5941384e631a130671078745d2ec0913fad307f16e8fcfed6ab726c8a39`  
		Last Modified: Mon, 30 Nov 2026 21:40:30 GMT  
		Size: 17.0 KB (17009 bytes)  
		MIME: application/vnd.in-toto+json
