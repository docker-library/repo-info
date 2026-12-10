## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:145a31806fc1f8fdd94601d61b6e15ee39f2dc9f96793be7f9ebf9ac81051ca5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:cadd363fd258dec38e09e33e9f1ccea4b70c9e8cf1747797d2293abd2a8caae5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **439.4 MB (439367805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43b4c992e9c2d91aea7898c3978e5b52f6ef0382c55577b7b3f49d53ea4f145a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:43 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:43 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:43 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:43 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:43 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 09 Dec 2026 23:12:28 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:28 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:28 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:28 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:28 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:28 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:28 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:28 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:28 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:28 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:28 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:28 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17203ff5a246b27828700f248df524a006efb5d8019ce7834bc52351b3f214ce`  
		Last Modified: Wed, 09 Dec 2026 22:13:06 GMT  
		Size: 192.0 MB (192024300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48c151843c370d0c20b2f00c05645294ee56d0f39bd2c45d762153d06df99f4`  
		Last Modified: Wed, 09 Dec 2026 23:12:51 GMT  
		Size: 183.4 MB (183367678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73bec3b14ceb1f1457e60a131b355fa0b8bbca318a9cb725d2bc320ca99d9793`  
		Last Modified: Wed, 09 Dec 2026 23:12:48 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6d4332c3a63a7d9942bb07c9b4b4001af7c6e3fb1d2e1658b71683d4d1fc44`  
		Last Modified: Wed, 09 Dec 2026 23:12:47 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c8994baf5d43c9839623c54b1e58c733b7fb9966dd871503b601162be4f2712`  
		Last Modified: Wed, 09 Dec 2026 23:12:48 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:af7603ef4b70900b8e18c5b39307394feb4b377b5708b5046f90dce0b0fbe643
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4494a9475807d8d0b28c7155274f974cd09aa101c8f4580ff839af2a5fa89dc1`

```dockerfile
```

-	Layers:
	-	`sha256:6e7afaa81f72fb25e5e8ef2018b140b8c29a501f46468250bb695c5d1be00018`  
		Last Modified: Wed, 09 Dec 2026 23:12:48 GMT  
		Size: 6.2 MB (6215203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f4887be2429b84d491ca709e6a261b396eb5ca31a8649c03df321fb233edf31`  
		Last Modified: Wed, 09 Dec 2026 23:12:47 GMT  
		Size: 16.8 KB (16793 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:b77e99902f26b3a887938e5b5d25956817d8ebaf51f6c9ccdd1f8acf623aace7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **434.4 MB (434403477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a7fa5299ebaf6af938739410e1688d49aad57c3b7e7a00be98bca4c57f56e18`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:32 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:32 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:32 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:32 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:32 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 09 Dec 2026 23:12:52 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:52 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:52 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:52 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:52 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:52 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:52 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:52 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:53 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:53 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:53 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:53 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:53 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a51cf6bdd324c2ca49984434ee57e293b830086966a58e809efa6d572fa5b25d`  
		Last Modified: Wed, 09 Dec 2026 22:13:01 GMT  
		Size: 190.2 MB (190190483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a1df270c787a7de074658337c8e84b30da184e99223840faba9412ac8473aa`  
		Last Modified: Wed, 09 Dec 2026 23:13:17 GMT  
		Size: 181.4 MB (181374427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40ee73bcfb6a873aa676410e454887490fa6f586083d8dd4eb7bc9bf93e1b7d1`  
		Last Modified: Wed, 09 Dec 2026 23:13:13 GMT  
		Size: 9.4 MB (9351270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b9847f36ff0863b83b67258f29e5754b105e80b399fdc55cb72f3183b62dc55`  
		Last Modified: Wed, 09 Dec 2026 23:13:12 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d065cab1ed0ef642047ec86b6e88aad8300eba8c5f2a52acb92c81cf4857e6b`  
		Last Modified: Wed, 09 Dec 2026 23:13:12 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:4cc0697d52bfc0ef18ca706b18086bb59cd22f23821bb8b2e7869fe4ca069500
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3122444b8195f0b395795a0d7884968344277d72f5eff869e6b4a13e72477a95`

```dockerfile
```

-	Layers:
	-	`sha256:0bcb43181025e36488f17a102bd14fe51c632bc84ea1990f896c841037525378`  
		Last Modified: Wed, 09 Dec 2026 23:13:12 GMT  
		Size: 6.2 MB (6214222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5b90164b210ff230022a83e977cfcf3084362e168e790cdb3385e6995d3265ee`  
		Last Modified: Wed, 09 Dec 2026 23:13:12 GMT  
		Size: 17.0 KB (17009 bytes)  
		MIME: application/vnd.in-toto+json
