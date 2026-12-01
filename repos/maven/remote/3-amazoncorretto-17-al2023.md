## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:662e4b7c65039915de805595fbbe903f22c27daba8f709d679c055d4bbb528b6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:f4105ea1df53f7e9c6fdf1835fe3c59e566c22683233c8a3677a39e8ab93b0ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.7 MB (402682597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a23aadc523fe4b4ef13a67f9872cb9c4b109700d0d2a146925c8c74d5b5caac`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:31 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:31 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:31 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:31 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:31 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 22:37:19 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 22:37:21 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:37:21 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:21 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:21 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:21 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:21 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:21 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:21 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:21 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:21 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:21 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:21 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:21 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44d6529d3caa0fcb41a364e0ef760f10afc5823e13f0ca2301e3dd98832a778`  
		Last Modified: Mon, 23 Nov 2026 21:10:51 GMT  
		Size: 157.4 MB (157429062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36a38b0534f295f6c712c5b2c477290f1f7c05108c266cb986818f2e9f166e77`  
		Last Modified: Mon, 30 Nov 2026 22:37:42 GMT  
		Size: 167.8 MB (167814296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c18c8c0336a2759bbb1741ab6614ac6fdbc785e9190750445ca8c620d2a3b3d`  
		Last Modified: Mon, 30 Nov 2026 22:37:38 GMT  
		Size: 13.5 MB (13521784 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ff3aca7b296a0347a8690bffd5913b3b6a3e0f39a494df3054cb0aa09a24aa4`  
		Last Modified: Mon, 30 Nov 2026 22:37:38 GMT  
		Size: 9.4 MB (9351277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ba06235482d223b16d3e93d8a758db5313bb2f7d1856fed84942818dcc7d164`  
		Last Modified: Mon, 30 Nov 2026 22:37:38 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ddf393c6b9331bd9c448ba2d0d56914f9a03d9c843c5df15a16fbb0205f87d`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:aaa05cce6eb4a38127d53732734845daeac829500030ad4ec22c32fafa82e828
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6263595 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d23ab99b473a914baad1018e8337826cec8c5347d78c692c47d463319e2492e`

```dockerfile
```

-	Layers:
	-	`sha256:650d2adfb037f00150c7bb9bbe12523520d6cd45bbcb8b1dc488f40124689587`  
		Last Modified: Mon, 30 Nov 2026 22:37:38 GMT  
		Size: 6.2 MB (6246296 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb7f9dfab9a508b4dd329efdd0a691de42f698c609ee12db030fc8440cf2f7d4`  
		Last Modified: Mon, 30 Nov 2026 22:37:38 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:4d690564303a5171bc1a7199f735d80fc3e6c32b051a61fd439d100e627657bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.6 MB (398643442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c27070ace2653df23b6c5274d3a8581a1da343db45afd06a7d92bdcd0a09166f`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:40 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:40 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:40 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:40 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:40 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 21:38:59 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 21:39:01 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:39:02 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:39:02 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:39:02 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:39:02 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:39:02 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:39:02 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:39:02 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e33c73016e1d6b3bc81bc6d12ff14660c126e269d5dcf85457e97bf178a75ca`  
		Last Modified: Mon, 23 Nov 2026 21:11:03 GMT  
		Size: 156.3 MB (156291177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:335f8702c499724bc6602e927784085da7adc21fcfa0c7a26b28f25e765ef4e0`  
		Last Modified: Mon, 30 Nov 2026 21:39:24 GMT  
		Size: 165.8 MB (165785382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b90fb6699f25bf08d8c2ab1c253ec64ef591caea32bcff3a4f3d169dedab093c`  
		Last Modified: Mon, 30 Nov 2026 21:39:21 GMT  
		Size: 13.8 MB (13764987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecf85151a9ff0575571dc01936dab08c71bcf680bdf31d9f770d94a954836ce5`  
		Last Modified: Mon, 30 Nov 2026 21:39:20 GMT  
		Size: 9.4 MB (9351304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eee6a65eeaf27189bac0b83786049ca7c0097d36bc80b5e38d7ff4c469c8245`  
		Last Modified: Mon, 30 Nov 2026 21:39:20 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a17242ce70901ab9cb6fd97c312846089fba1a6f989f0ef55a704449bdc2142e`  
		Last Modified: Mon, 30 Nov 2026 21:39:21 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8bb2b6d4af13a78777d4e115348718fc68767df826edb6cec6f79dabd0c0c678
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6262746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7afd438f946f62a6bbb238c328503f4cc8f4dedcb92b35aa49d2a5eb94224de6`

```dockerfile
```

-	Layers:
	-	`sha256:d5cb2d79ed815b2e111638127f8952407b2a9e62cdc9d3d48b5d7fceb28e9b4c`  
		Last Modified: Mon, 30 Nov 2026 21:39:20 GMT  
		Size: 6.2 MB (6245263 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30a76b269400880993debee59fe844ba3c2eb454202290cdda781999ce8a9b3d`  
		Last Modified: Mon, 30 Nov 2026 21:39:20 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
