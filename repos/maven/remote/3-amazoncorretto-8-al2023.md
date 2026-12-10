## `maven:3-amazoncorretto-8-al2023`

```console
$ docker pull maven@sha256:730c1089360b4bd824e60cb113e0cc7187ad223d08d60984a548b61a99564f98
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-8-al2023` - linux; amd64

```console
$ docker pull maven@sha256:23e67db733dd629b597766204c273486cc55d4fe8c5c3e6e1e8ef2ad43fbfb52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **368.1 MB (368149180 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9b89cdb119fa9fb3c81151ab6c8c142b3c2ba51bbd3c9320bfc4f3dd740240c`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:34 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 09 Dec 2026 23:12:27 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:12:29 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:29 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:29 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:29 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14be62229bc0c5bff74c173ec6e8d14e4cc532c154dd6c5a3e9b04d9e5b00be6`  
		Last Modified: Wed, 09 Dec 2026 22:09:53 GMT  
		Size: 118.1 MB (118126616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0db7b3e62fcedcdf20208958a54c8ff980ebbbaf7dc8c494d9d2830d98571d3`  
		Last Modified: Wed, 09 Dec 2026 23:12:49 GMT  
		Size: 172.5 MB (172541924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9260bfa8cd3dbbfee1d4d23136d27884738913f3f4edd012af9cfde652c38bf`  
		Last Modified: Wed, 09 Dec 2026 23:12:45 GMT  
		Size: 13.5 MB (13504818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2375963c5b7f367c976910de0e0bb68632a18fbaf9bee02eb6406aa934f4075`  
		Last Modified: Wed, 09 Dec 2026 23:12:45 GMT  
		Size: 9.4 MB (9351268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:786cbb762afc52858f134b769b00cecb950db57db305bb8161cd670f6877d92a`  
		Last Modified: Wed, 09 Dec 2026 23:12:44 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3c9b4f0215c700069a173ca3ff7cd75ca68cfc436d1d21a1558dd2e890adb10`  
		Last Modified: Wed, 09 Dec 2026 23:12:46 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5592f43bd8e026737b07627613a7c6758ccb1eedd4743a62d0747a6b4cd5239f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640093 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a78a5961faddc810207257456abca6562f681ed6617c081d3ebc56ebdfbc2a96`

```dockerfile
```

-	Layers:
	-	`sha256:37f673064a59f67b91e6fdcc3edc04d4d8e20789fbfcbb86ef201f235f957ccd`  
		Last Modified: Wed, 09 Dec 2026 23:12:45 GMT  
		Size: 6.6 MB (6622805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c9633b59960842c1140df6929cab8f3d4293f8a41ceb5918ee3f0dd5dcc3815`  
		Last Modified: Wed, 09 Dec 2026 23:12:44 GMT  
		Size: 17.3 KB (17288 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-8-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:712c021f856f4eefdf3c1fbd99f1a99631f3c0050ac0235077267a8e37b56c50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **364.9 MB (364888386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c0fe5bb5387399b9d9a7f0a3e4ebe1697db86c0341e8939b1e5229239c9bc84`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:39 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:39 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:39 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 09 Dec 2026 23:12:54 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 09 Dec 2026 23:12:56 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 09 Dec 2026 23:12:56 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 09 Dec 2026 23:12:56 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:56 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 09 Dec 2026 23:12:56 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 09 Dec 2026 23:12:56 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 09 Dec 2026 23:12:56 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 09 Dec 2026 23:12:56 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 09 Dec 2026 23:12:56 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 09 Dec 2026 23:12:56 GMT
ARG USER_HOME_DIR=/root
# Wed, 09 Dec 2026 23:12:56 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 09 Dec 2026 23:12:56 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 09 Dec 2026 23:12:56 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2d42599afdda55ccd9544cc40ce2635dfddd529f91da6542f2e9e1ed401176`  
		Last Modified: Wed, 09 Dec 2026 22:09:58 GMT  
		Size: 118.0 MB (118013529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ab11824f2e3877ac5c0df552b0adfd439e41fff6d5a8b2cddeac0d6e553e5c0`  
		Last Modified: Wed, 09 Dec 2026 23:13:19 GMT  
		Size: 170.3 MB (170289067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2eab9f6919a31e0f9728a05acd99e615a000d49b030edf86df655d5d6d0d35fc`  
		Last Modified: Wed, 09 Dec 2026 23:13:16 GMT  
		Size: 13.7 MB (13747224 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522f36f34551fcfc0a20dfe7fda79f198be878b5f7b160894048acb2d7acfe51`  
		Last Modified: Wed, 09 Dec 2026 23:13:16 GMT  
		Size: 9.4 MB (9351270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:479c827d18b4314a06de78d13f71056492ece1a000e6d596c4ebebccae57c2cc`  
		Last Modified: Wed, 09 Dec 2026 23:13:15 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ed21b6f7c361759af8421c36638db8e579c19178187a1f361259747b2f5e228`  
		Last Modified: Wed, 09 Dec 2026 23:13:16 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-8-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:466175125f2768541d813637a9dae93e6e878234e9b1cf4036853d385f546c32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6640568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c26337c1a5d517b30d7142da6fffebd16da128b84d71bba0d9ae2ecfed3c8a80`

```dockerfile
```

-	Layers:
	-	`sha256:bb8a96af00c2a57dbc5494c91affdc79776aec7319bb9eafc8a100a295ac6f58`  
		Last Modified: Wed, 09 Dec 2026 23:13:16 GMT  
		Size: 6.6 MB (6623095 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b69249cbf347863ad643a05f9ed191fe1bd61ee45771507a71b1fb2346c80899`  
		Last Modified: Wed, 09 Dec 2026 23:13:15 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json
