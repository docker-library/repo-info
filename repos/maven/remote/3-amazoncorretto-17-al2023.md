## `maven:3-amazoncorretto-17-al2023`

```console
$ docker pull maven@sha256:caaba01114b65defced153e0ac4f4b36dd2e316802129af18016adc75a00b813
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-amazoncorretto-17-al2023` - linux; amd64

```console
$ docker pull maven@sha256:d48b5ee42a972cbc3040bdd359a1ea68f88c0123865e0868b87e75634212ff1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **410.9 MB (410895725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7997ae6a6f01a3d0220b36a8f2dc5fc48539303e8ae75a273c1bc2650b56e6`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:33 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:33 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:33 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:33 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:33 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:37:15 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:17 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:17 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:17 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:17 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:17 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:17 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:17 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:17 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:17 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:17 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed27fbbad9e79284561195f9d13912b719c35788be6dc7215f0b9bf8a676131`  
		Last Modified: Thu, 17 Dec 2026 22:12:16 GMT  
		Size: 157.4 MB (157430146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20ce689813dd92b10be519e52cf4dde28bf2dfbf870ebb131e4ac675ea35ffd6`  
		Last Modified: Thu, 17 Dec 2026 22:38:01 GMT  
		Size: 175.9 MB (175890882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b646cbea645aa9dc7dd3b715eaaeb9046e420e9d4d99e467fa5f50095e621f5f`  
		Last Modified: Thu, 17 Dec 2026 22:37:57 GMT  
		Size: 13.5 MB (13523990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:620a735f1768f66bcbee7076f3e8cde90b26633616519056d41c69dbedf49974`  
		Last Modified: Thu, 17 Dec 2026 22:37:57 GMT  
		Size: 9.4 MB (9401489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67cfb35027752cc8a8bf7692960a0022158f4d71394f3556e17caa242701ce8b`  
		Last Modified: Thu, 17 Dec 2026 22:37:57 GMT  
		Size: 876.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d1520ecec0aa914d2bf925d27b5120d690abd3dddab8216182f88a1fe6a2b3`  
		Last Modified: Thu, 17 Dec 2026 22:37:58 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:5fd1f8ed11196332aeaceb6eafd19aaa3bd5434abbbebcead14d727923254e89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:999a735d9a033f66f431a695e9dfd82a251029bd3ebaab1de55279870e95ccb9`

```dockerfile
```

-	Layers:
	-	`sha256:0ec4eaad741e1b3c2a121489de8abacfa750afb7f5e6a6e4700acb53fd453f11`  
		Last Modified: Thu, 17 Dec 2026 22:37:57 GMT  
		Size: 6.3 MB (6334557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ad6ea540b4971a5479b39aaa19cc2beeffe44e73dae1f69d849167e2b257b89`  
		Last Modified: Thu, 17 Dec 2026 22:37:56 GMT  
		Size: 17.3 KB (17299 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-amazoncorretto-17-al2023` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:bf6ba97e705efbf7b4ac76808571db4b97eb8b37bc1804e276100af2cbf8ec05
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **406.5 MB (406533898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35d98deb784fce6247b556945483aac0b6887ba8962c49a28b4e159892f24ad5`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:39 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:39 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Thu, 17 Dec 2026 22:37:24 GMT
RUN yum install -y tar which gzip # TODO remove # buildkit
# Thu, 17 Dec 2026 22:37:26 GMT
RUN yum install -y openssh-clients findutils # buildkit
# Thu, 17 Dec 2026 22:37:26 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 22:37:26 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:26 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 22:37:26 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 22:37:26 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 22:37:26 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 22:37:26 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 22:37:26 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 22:37:26 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 22:37:26 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 22:37:26 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 22:37:26 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11c8c0fbd782ba75f77c9cfc8a234c50763d218ea8390a1f7bb23700a1e9429d`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 156.3 MB (156292810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1cb8504348395b2640af7bdc560562a14237d6f090676d35e44888f80f2233f`  
		Last Modified: Thu, 17 Dec 2026 22:38:12 GMT  
		Size: 173.6 MB (173559516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e529ba2f8308a8fb36ae44caa9a8e338002b1f8203280d7aa977ce64aa0fc805`  
		Last Modified: Thu, 17 Dec 2026 22:38:09 GMT  
		Size: 13.8 MB (13767867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dabfe33c6a394aaef3c752de89b979cc75a7b315096210b9e0222cb8496e7fb1`  
		Last Modified: Thu, 17 Dec 2026 22:38:09 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3fe7e2fd1794daba83b6f56cef7cdd10545aabf36cc668db072d8da1170aefc`  
		Last Modified: Thu, 17 Dec 2026 22:38:09 GMT  
		Size: 878.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af8bdecd8dbb08494e812ee048967bff2dd1088cd56cc2123ad43af7b43eb7df`  
		Last Modified: Thu, 17 Dec 2026 22:38:10 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-amazoncorretto-17-al2023` - unknown; unknown

```console
$ docker pull maven@sha256:487ff8f081e88112843cc8382e2a173139ffcaadccbcaf00e6b97bbbb67f69b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6351007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fd872578e3713b0356c11e71e19cf6c1b7647598b8b483f2eda2521d2b1b7de`

```dockerfile
```

-	Layers:
	-	`sha256:81abdf3379f0421d7bf2017d285a6f179ab48adaae00f00e67acc4934b4c44fb`  
		Last Modified: Thu, 17 Dec 2026 22:38:09 GMT  
		Size: 6.3 MB (6333524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a540a1dea022a153cb52db7b15f32af210430dda70bf85420f8199c2a5cfb1b6`  
		Last Modified: Thu, 17 Dec 2026 22:38:08 GMT  
		Size: 17.5 KB (17483 bytes)  
		MIME: application/vnd.in-toto+json
