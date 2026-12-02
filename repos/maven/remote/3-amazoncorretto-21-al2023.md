## `maven:3-amazoncorretto-21-al2023`

```console
$ docker pull maven@sha256:f5159bcb06d72ae2a2c49ec803c23724706f5626e9b7d50d3c04bd69692bfbac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-21-al2023` - linux; amd64

```console
$ docker pull maven@sha256:a419a0ea24527bc606744ff43002800d35bf559525e933e08a459d9981844616
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **416.0 MB (415994005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d5f57dbebf59e7b34f83dc08d1d4802da6d8075d979cbb339588ac44ca34b38`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:10 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:10 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:10 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:10 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:10 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 02 Dec 2026 08:37:36 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:37:38 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:37:38 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:38 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:38 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:38 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:38 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:38 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:38 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:38 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:38 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:38 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:38 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:38 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8e73054eee66204c4cdf6fd0bc50066ac938949202dc045d51a5fb24558d98e`  
		Last Modified: Mon, 23 Nov 2026 21:11:31 GMT  
		Size: 170.7 MB (170740292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff90fb05c53977d3d07a362803e83b95d4771b9db4bc865af20b060e565c6503`  
		Last Modified: Wed, 02 Dec 2026 08:37:59 GMT  
		Size: 167.8 MB (167814799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:376d4fcfbb1a21aa767987c3944e51308f3785001fa2a54869094850c81c70c8`  
		Last Modified: Wed, 02 Dec 2026 08:37:56 GMT  
		Size: 13.5 MB (13521459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f0e9a7e96696fd6d02fc4d70141fcb89d68d0548e5a311dc305a2377f39a88`  
		Last Modified: Wed, 02 Dec 2026 08:37:55 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbaab4c0a7ab6c2d95f7fbb7bc52fbde4756237e0388608d9fea9d1ed8ecff08`  
		Last Modified: Wed, 02 Dec 2026 08:37:55 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4805f4710f1014e2cd6d30750c5be862ecbe368fb7716bc245de615a0b0dbf1b`  
		Last Modified: Wed, 02 Dec 2026 08:37:56 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:7701d8b892e62787139ac1a1ced2ac6aa99a45b569b234b01a6b208523cbb3b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6266021 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c32ce53caeaf9964cf61e9dfd5cecf631b46dc68a07f769495618d5ad088d72b`

```dockerfile
```

-	Layers:
	-	`sha256:bbd8f376176382b30e7b9fff5165c4075a527583707c40f07a3185df889589fc`  
		Last Modified: Wed, 02 Dec 2026 08:37:55 GMT  
		Size: 6.2 MB (6248722 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f64441baf8502cb21a897bd4232ff7863456e3ceb0da77bc696441d490fbe7d8`  
		Last Modified: Wed, 02 Dec 2026 08:37:55 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-21-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:07ecc472354f3b5ca9772852c6c032a57cf22408605a497003492c40d66ee4b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.4 MB (411385124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed51883b68b3f87850bba155cc01356ccc4f7150ec1c9b6d2ebdddcd067fef5a`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:11:33 GMT
ARG version=21.0.13.1.2-1
# Mon, 23 Nov 2026 21:11:33 GMT
ARG resource_version=21.0.13.1.2
# Mon, 23 Nov 2026 21:11:33 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:11:33 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:11:33 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 02 Dec 2026 08:44:15 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:17 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:17 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:17 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:17 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:17 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3c5906de93097486d58f51f3713562f2ab1fdaaf15d9ffc6925f4d84d7760b6`  
		Last Modified: Mon, 23 Nov 2026 21:11:57 GMT  
		Size: 169.0 MB (169031685 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2bf4a235930f4d74ae71208b389f7c51f61c13351a870b5f2aa79bdc8acfba8`  
		Last Modified: Wed, 02 Dec 2026 08:44:42 GMT  
		Size: 165.8 MB (165785583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a4d9363a2a65eb96c84e119256fa47622867f9f479b070adefe3cdad084f194`  
		Last Modified: Wed, 02 Dec 2026 08:44:37 GMT  
		Size: 13.8 MB (13765985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2144a34785d4cdcca8867984e6cfc43ffaf75d805e8712399f68a614dc7bbc1`  
		Last Modified: Wed, 02 Dec 2026 08:44:37 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6470e7e7449c74840771b955d1aa6b6c2e55ef2d695a8c671ea0550b27436107`  
		Last Modified: Wed, 02 Dec 2026 08:44:36 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02aa1aaa858daed6f51f1dedf89ab41a522170c57a1090e8c03b5c7cbf1289e6`  
		Last Modified: Wed, 02 Dec 2026 08:44:38 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-21-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:06996c91c531c460decafc7b20e5834f371d2ee52fe100b1f383a2b3a1a55a67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6265175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d68b6c311c24da15428e5e619ce928196851dd48f984637b2ee8df8d0848b9df`

```dockerfile
```

-	Layers:
	-	`sha256:07327d5263b6e2540d9f32848c331e8560fc4f8f0ff883848d9acc079d55162d`  
		Last Modified: Wed, 02 Dec 2026 08:44:37 GMT  
		Size: 6.2 MB (6247692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0aa8653c005afc5b30f3997c8c5dee3a323edf495f77aff1c039880d7cba4e93`  
		Last Modified: Wed, 02 Dec 2026 08:44:36 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
