## `maven:3-amazoncorretto-25-al2023`

```console
$ docker pull maven@sha256:e2d94dc62db4617a16bef9253221b275b4d80666ec631562ead0e6ef9f7f9aed
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-25-al2023` - linux; amd64

```console
$ docker pull maven@sha256:1f6283b3473e8bf897bb309cf5323f2beda0328192286fc399bf23825695ee35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.4 MB (440417438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18c8a1f9f549683b524a3bae32feab7c98915a82009bba17372173730c61cfbc`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:37:40 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2688c3771fc6b08c1e97089280057fe8a436768591bc1ec6ef9feab52d0eb6`  
		Last Modified: Thu, 17 Dec 2026 22:13:58 GMT  
		Size: 189.6 MB (189647914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3df11ce96358fed773352a426d0599ad28c5ead6229066f2f5b7070e43bc94`  
		Last Modified: Thu, 17 Dec 2026 22:38:26 GMT  
		Size: 186.7 MB (186718825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a3b71041c76628835f5cb669b2fc704f1d24db2697b74c84eaf7bc8c4de8804`  
		Last Modified: Thu, 17 Dec 2026 22:38:22 GMT  
		Size: 9.4 MB (9401480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df9f1820e4814fc9790dbe5b5f74b54a2a1a56ba38cd32558266301b0768cc5`  
		Last Modified: Thu, 17 Dec 2026 22:38:22 GMT  
		Size: 877.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4382c330da279ff46ce475c69fb319213bc28b79ee8697aee249d1054cf3b5de`  
		Last Modified: Thu, 17 Dec 2026 22:38:22 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:29a9aefef3e07e45be13d944c19c44383fa29fac8f74a5cba40962916de23fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6325560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4149b44a2605960354ff7096e12a5c4c378afdfabf85f36f1f3f7b83c5348c4`

```dockerfile
```

-	Layers:
	-	`sha256:e0dd3b02c9a597b8349fc3ed90f591b00da35fb5fd7362bf3d38f009dd2dbf03`  
		Last Modified: Thu, 17 Dec 2026 22:38:22 GMT  
		Size: 6.3 MB (6310043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c42437a55df44511f230c8578ff9bc89d2a94e6fbbdb0b51f6ebee53e97a0d16`  
		Last Modified: Thu, 17 Dec 2026 22:38:21 GMT  
		Size: 15.5 KB (15517 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-25-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:fbff55e236a848cd611904b5af09501221b13c3035bdc8db303cf1a6ddf6e9f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **435.1 MB (435083553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6850ada64789003eb2c71705e8fa50a774e4e3130c1579b229af6adcf55e9313`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:37:40 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:40 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9829c9bc6e17631d3ec6f0f7387d56ec403771aea7706ef31a3950fa064e42d4`  
		Last Modified: Thu, 17 Dec 2026 22:14:02 GMT  
		Size: 187.5 MB (187534269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ac846d2113fcaf9d0a45d7238f93af68ee0f41cc4c0cd38d32d5357cbc3d75`  
		Last Modified: Thu, 17 Dec 2026 22:38:29 GMT  
		Size: 184.6 MB (184635579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336a54c3f8e0f1b2ad412223b9c606e7a9872451dcd35d1be284a1c54b629edd`  
		Last Modified: Thu, 17 Dec 2026 22:38:24 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b893dea5feb8a8ca5cf84ddd233dee83e118c9cd548726e2ae9b455d1b404fb`  
		Last Modified: Thu, 17 Dec 2026 22:38:24 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3283e766a400c5fa754f7e1d0a3cecb55f1136e725b6c2dcfb78537de0d0a5f1`  
		Last Modified: Thu, 17 Dec 2026 22:38:24 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-25-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8d5f75815c226600b445d1d2950e10585ee1f3e8158f26775cec7fb50f008cc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6324710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21b95c2744aa5a4a3327b3f5f3f1648b59b91c97ca319538a3bd7889a665b911`

```dockerfile
```

-	Layers:
	-	`sha256:fc8b82714ede972d374d89a52f3233d79a46037ae8c4ca1786c75e804d3a031d`  
		Last Modified: Thu, 17 Dec 2026 22:38:24 GMT  
		Size: 6.3 MB (6309024 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1b432e0e349ebb346935c99af77b0029450f6921b6502830fb9e3225f31ddfc`  
		Last Modified: Thu, 17 Dec 2026 22:38:24 GMT  
		Size: 15.7 KB (15686 bytes)  
		MIME: application/vnd.in-toto+json
