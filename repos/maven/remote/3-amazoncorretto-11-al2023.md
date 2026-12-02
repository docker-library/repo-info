## `maven:3-amazoncorretto-11-al2023`

```console
$ docker pull maven@sha256:acc7a8386583faea486084c4e851e61500f8b4e9e168f62661e7483aad7ab19b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-11-al2023` - linux; amd64

```console
$ docker pull maven@sha256:8021fff56e2516dc4440d9e92b1ebd3f7a2fb52c5c59fddbba57309e664bdfdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.8 MB (398798764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a437522db4677e385438e0d31a4066900461faeda442396b52543d025fef7bb7`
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
# Wed, 02 Dec 2026 08:37:14 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:37:16 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:37:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:37:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:37:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:37:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:37:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:37:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:37:16 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:37:16 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:37:16 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:37:16 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:37:16 GMT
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
	-	`sha256:311b66a435b7ea9437dac8058206a9271d61d3b2c9d1d35e68ac06d3d3bb2266`  
		Last Modified: Wed, 02 Dec 2026 08:37:37 GMT  
		Size: 167.8 MB (167815188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a30c6296881da916863aba48f0ed2adf381075675afb820f6372739285a627`  
		Last Modified: Wed, 02 Dec 2026 08:37:34 GMT  
		Size: 13.5 MB (13523327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7790051bc47c8a96e98d743f2891c9373a319eaf3ae2bc5ff36f5ea6cdc95d3`  
		Last Modified: Wed, 02 Dec 2026 08:37:34 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:064d176a295167fc60ade373ab30044a390c6d9af8d078fe0934e46342a83226`  
		Last Modified: Wed, 02 Dec 2026 08:37:33 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfa78e704d1e2fd12bc4485b85bbe7ee35910125555a5833b1ede7ed02b7a0ac`  
		Last Modified: Wed, 02 Dec 2026 08:37:35 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d5372e0a7f5ba5bad1e64fc4b4020f46639b5bfd79daf764fe24927f289b2cab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c818dd5f3707fe460ff0de657b20bce5298e61816c7cb316113c2deced09e427`

```dockerfile
```

-	Layers:
	-	`sha256:2823acc493df3c5263ea16addaec7323b6f4e3e917ba8e5e582a0c22a97cacb9`  
		Last Modified: Wed, 02 Dec 2026 08:37:34 GMT  
		Size: 6.3 MB (6270987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03ec113fa4cf439e8dd74f24f55ef3cb83ac99a29f7425914b1afb077d38e67d`  
		Last Modified: Wed, 02 Dec 2026 08:37:33 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-11-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:c8855b95566c72583d3b7394c18ae15a9b3aaf7db69d2f8b775f2056a24e1da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **394.5 MB (394485762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:521be13052ed8344e860249ec3145877a01cf19b7561558f0d1bf875763df37e`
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
# Wed, 02 Dec 2026 08:42:43 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Wed, 02 Dec 2026 08:42:45 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:42:45 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:42:45 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:45 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:42:45 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:42:45 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:42:45 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:42:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:42:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:42:45 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:42:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:42:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:42:45 GMT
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
	-	`sha256:f8b43f196d3aca2cf2db17e01e472a55147768d55d477c514fdc6fce3f86564d`  
		Last Modified: Wed, 02 Dec 2026 08:43:08 GMT  
		Size: 165.8 MB (165785539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b73fd3b3cd76b57dbea2d784143ac1b6c9372f5e7d6dc6feb640904f05be7c54`  
		Last Modified: Wed, 02 Dec 2026 08:43:05 GMT  
		Size: 13.8 MB (13766014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c1897201d8da9bc74c8f94de8569b7ed89a16762c34d375037a340f5c1390e`  
		Last Modified: Wed, 02 Dec 2026 08:43:05 GMT  
		Size: 9.4 MB (9351290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75e4025b656312461a64befebb8dd8d7dfc732cf8fa3a4b62d12f0e43da33eaf`  
		Last Modified: Wed, 02 Dec 2026 08:43:04 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e79e1678ab6f1b948a20cc2a904628ab7d104f39a8265f28381cb3b77f940c8e`  
		Last Modified: Wed, 02 Dec 2026 08:43:06 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-11-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:d63630d0a328fafbbfd0f15dd574ae67073561b4122e60f5b925424e11655aa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6288280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14799946f8a31e49a4f9fc53c3323554ca0663e2b9f274f62b9d535fd54f3432`

```dockerfile
```

-	Layers:
	-	`sha256:97dc7b9c319745fd2998c94de1d28878d7ac3d9092c20cd86f463686adb7ff10`  
		Last Modified: Wed, 02 Dec 2026 08:43:05 GMT  
		Size: 6.3 MB (6270797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76530140d4da0671a570277c939c6b88878dfafd221b32fa324451b2ee344f84`  
		Last Modified: Wed, 02 Dec 2026 08:43:04 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
