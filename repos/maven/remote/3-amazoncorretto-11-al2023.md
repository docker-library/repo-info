## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:993290cc76743cd1a1fc1f36e952a42d62627c0d1cf3c33dc957c978c4a9eb24
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:d9abc32549248a8b87a737843a80e27707e316f78e5a805f66f6790edcfe0a61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.8 MB (398798873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b28b8c25594414b9c4084e7fb69db3e9028b78a5e3025425635bb3177b82eed`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:02 GMT
ARG version=11.0.33.1.1-1
# Mon, 23 Nov 2026 21:10:02 GMT
ARG resource_version=11.0.33.1.1
# Mon, 23 Nov 2026 21:10:02 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:02 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Mon, 30 Nov 2026 22:37:18 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 22:37:20 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 22:37:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:37:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:37:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:37:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:37:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:37:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:37:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:37:20 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:37:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:37:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:37:20 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:971aab513093bfa28107b959e605a27d39d3c32c3aa1ca789ccda9ebfff0eb94`  
		Last Modified: Mon, 23 Nov 2026 21:10:25 GMT  
		Size: 153.5 MB (153542790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aede555ada7ba80c0ca41b82b7ec513be4347010b6fae50aadcf57248e12e969`  
		Last Modified: Mon, 30 Nov 2026 22:37:43 GMT  
		Size: 167.8 MB (167815277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88acb4b9e32a308c96bbe6e8e77311f74ef95b7da7c4fad3bbce313478645037`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 13.5 MB (13523351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e808985e181138060140ff0b2ac17917c4114a007068f83613d5ece95546692`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d09deee14d45671b5c1f7cc9f98cd1a68ca1dec201930c59ce0f5b3df900a17`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45aed7def861089f1f3544b56fd45f9255d13fab618156a556d29eb68fa6fcb8`  
		Last Modified: Mon, 30 Nov 2026 22:37:40 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:e007e3a660a92e75d906243ae729ae2e7d0b0b3e66d8deccc4fc9ca347653e5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99ec4cfc6a5dffb36b02943bbb9470e67796b3b705c5c46fe21157a303476748`

```dockerfile
```

-	Layers:
	-	`sha256:3afdbaa75c11b20e59181d9215649b7023a9261e5769893ef82ce26aa170574f`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 6.3 MB (6270987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c747663300f348ff85f4be5d3e9686eabb76f34688de82e872ff3b934c6e2bbd`  
		Last Modified: Mon, 30 Nov 2026 22:37:39 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:4368862271216b26c45935e6c2a037a6f0cd60bea2d9aaac72fbc7bc7b7ff6ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **394.5 MB (394485907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:424f8be42add1c9168169f2538428263cc3d4c919cc1a79fd6d3bead28004544`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:09:57 GMT
ARG version=11.0.33.1.1-1
# Mon, 23 Nov 2026 21:09:57 GMT
ARG resource_version=11.0.33.1.1
# Mon, 23 Nov 2026 21:09:57 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:09:57 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:09:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Mon, 30 Nov 2026 21:38:39 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Mon, 30 Nov 2026 21:38:41 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Mon, 30 Nov 2026 21:38:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 21:38:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:38:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 21:38:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 21:38:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 21:38:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 21:38:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 21:38:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 21:38:41 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 21:38:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 21:38:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 21:38:41 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c196ab692f8960f6930d428824c89ffc63333f40833a8e75a11339f426963a4`  
		Last Modified: Mon, 23 Nov 2026 21:10:18 GMT  
		Size: 152.1 MB (152132328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff10baeca32f5ce5215232b81f28e1151b6203cc78c76fdb0171aa4dc73c4ee0`  
		Last Modified: Mon, 30 Nov 2026 21:39:04 GMT  
		Size: 165.8 MB (165785656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e52cad3382c060449fd40480073d5a243ee1ff4ead5febd82b46dfa004e333f6`  
		Last Modified: Mon, 30 Nov 2026 21:39:01 GMT  
		Size: 13.8 MB (13766041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c88e4c1b9114f866004f385bcd16f9e346336cf7ab5950499a67e43e85459e0`  
		Last Modified: Mon, 30 Nov 2026 21:39:01 GMT  
		Size: 9.4 MB (9351289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46b2ee6badf343fe08b7d4aedccf176facb82efc849d0e5f00606997a342ca9`  
		Last Modified: Mon, 30 Nov 2026 21:39:00 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c0f2aa18ba1698e531bc8558a6543cf2721d3831ee5d2c2295f0d328ee02d60`  
		Last Modified: Mon, 30 Nov 2026 21:39:01 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:8930ee072ebc609c90593f69c9ffae9d449c75f27bacdc695e9724d46d311523
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fdf43a73e47f8703db74ead89438b12f9222e100ec5d519e70f2dcf80c84b6c`

```dockerfile
```

-	Layers:
	-	`sha256:00ec805b6e1e0528ed82da50fb4f9b502e62540c2fb0cde60e0da399c94a37de`  
		Last Modified: Mon, 30 Nov 2026 21:39:01 GMT  
		Size: 6.3 MB (6270797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99ed9bca0062dce9778d85e83c5ba8b8321ea531dfeacb032b3a28111cb644d2`  
		Last Modified: Mon, 30 Nov 2026 21:39:00 GMT  
		Size: 17.5 KB (17482 bytes)  
		MIME: application/vnd.in-toto+json
