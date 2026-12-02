## `maven:3-amazoncorretto-27-al2023`

```console
$ docker pull maven@sha256:034e2a24164c45100343afe47524ccad3f6b3e544b309be68dbc849b7a80b11f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-27-al2023` - linux; amd64

```console
$ docker pull maven@sha256:a0f492f3fae00c57e2d8bd9b0f8af32eb1b7c67f3d8d780cabc3971af62b4232
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **434.6 MB (434575585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe1c00fba069ea67bce073a45a85d360315e2ab2ab4726e4f14e03dd6cb0580c`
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
# Wed, 02 Dec 2026 08:38:26 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:38:26 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:38:26 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:26 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:38:26 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:38:26 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:38:26 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:38:26 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:38:26 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:38:26 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:38:26 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:38:26 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:38:26 GMT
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
	-	`sha256:00731361a391efad2823c7c5ae78e2aacaf0b6cf66ab03fcc30e7c218d543519`  
		Last Modified: Wed, 02 Dec 2026 08:38:48 GMT  
		Size: 178.6 MB (178634900 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37eb1aebd210d1eb2e998ab7557491340f2b5c2cc9950d25dae2b295106dd2d3`  
		Last Modified: Wed, 02 Dec 2026 08:38:44 GMT  
		Size: 9.4 MB (9351276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c9161e3be7067ea149ee2471a11ffdeabccf2e7ad0ca0a60a712f698a6d13ec`  
		Last Modified: Wed, 02 Dec 2026 08:38:43 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6bf43175f2b14baec0b99b5bd972d839985491760207665cb2fe2b37f333d85`  
		Last Modified: Wed, 02 Dec 2026 08:38:43 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:9d8a4eb300652a8e55d24fa75f1b61665141e45321db077974eb6fab602508bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49de9efd191a7ff0e06fb76f928222dd158e4bbf3fccee062e0f8490fc036eb8`

```dockerfile
```

-	Layers:
	-	`sha256:8b67a6ec437332d0254ec29d489e1fe38b4c4c17857050614ce9547720f0615f`  
		Last Modified: Wed, 02 Dec 2026 08:38:44 GMT  
		Size: 6.2 MB (6215117 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e2bff579b60ac5eef5b1da7441016fc6302655aacc2e89a8cb3ee38c6daa8cf6`  
		Last Modified: Wed, 02 Dec 2026 08:38:43 GMT  
		Size: 16.8 KB (16792 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-27-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:5dee59f9ad0c91b3d7347f6cad45e1ecdc01224f17c3d94a477b00ba9dde5c29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **429.8 MB (429849498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2311381432122ebffda0e62ddde1d92f0204f272328b16589fe99a6c7ad052ac`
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
# Wed, 02 Dec 2026 08:44:07 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Wed, 02 Dec 2026 08:44:07 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:44:07 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:07 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:44:07 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:44:07 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:44:07 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:44:07 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:44:07 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:44:07 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:44:07 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:44:07 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:44:07 GMT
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
	-	`sha256:c7d1d9208695ab6f1d4fe40a2174beabf569d0fb089a60d4a852fff6b91aebea`  
		Last Modified: Wed, 02 Dec 2026 08:44:31 GMT  
		Size: 176.9 MB (176857778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00e240cb747092e69cb50765f1135947904022822d9de536cfebe902453bb4ad`  
		Last Modified: Wed, 02 Dec 2026 08:44:27 GMT  
		Size: 9.4 MB (9351290 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae1dc30405fbb697be63c391f5269dde177525a714d0b97d513dd7948bdfff00`  
		Last Modified: Wed, 02 Dec 2026 08:44:27 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac2c0e68efb0d3cafc2c8a7a1f63aa8c7439811eac2d5cc391f4e938dd024686`  
		Last Modified: Wed, 02 Dec 2026 08:44:27 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-27-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:39c24db351a7fddd2f00601d19657b5f3554b600cb40002b4c83d433f2d05c78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6231146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:399508068472b7149f331fe830227e441990906b96a3efae2965a0f6d57711c5`

```dockerfile
```

-	Layers:
	-	`sha256:34e0663fe571689cc9eabe01367bae9aa75bb7de19d3c69c7cec595351c3182c`  
		Last Modified: Wed, 02 Dec 2026 08:44:27 GMT  
		Size: 6.2 MB (6214136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:221fab261ddc7a9c3092ec7c005f769b46e46c0957de8572a12338fa19effd87`  
		Last Modified: Wed, 02 Dec 2026 08:44:27 GMT  
		Size: 17.0 KB (17010 bytes)  
		MIME: application/vnd.in-toto+json
