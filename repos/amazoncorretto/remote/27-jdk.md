## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:956d3f9c9177de6ccb86a48a81e7513f487d3b5d7a585124fe87e8a82506b0c2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:178fabda2dc03642bdb4cfdf8279ebd84aae5581613ddcdd79777b34fbd8db96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.6 MB (246647844 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8899c46e9b3363d05ddf20699d1a1e7271c83984eb22d36cbd4ea1c5d35db258`
-	Default Command: `["\/bin\/bash"]`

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

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e02ae45c572e7ddcd54d112f103915cc35876b39f48a63179de9e302df99deb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5346060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d47fc2eb7d89fad0d38dbe346082e64ef9f5e1fc81b8d8b049ccce32931f5eb5`

```dockerfile
```

-	Layers:
	-	`sha256:1be11def424c9a8ad77a29dbd90cf03436b50ccfab36a5afa689e0a949928c18`  
		Last Modified: Wed, 09 Dec 2026 22:13:03 GMT  
		Size: 5.3 MB (5335355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b5f333cd18e7ff9a4c2287b27794dcee6d2ad3aeab6c0469f7b26923e4388d2`  
		Last Modified: Wed, 09 Dec 2026 22:13:02 GMT  
		Size: 10.7 KB (10705 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:21d5f1f8752b2b62928f8813d96d6db343eadb1a88d4357adc282f490b45f0b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243676770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4778f46d47ce3f2a7e578e8b491a194f1e57ead01847cadc4e5ae516a989d954`
-	Default Command: `["\/bin\/bash"]`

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

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:941216488cf57e587587b9ea5db9a43ae0e3aade79b95c9a8c0f895ffd7203b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:881f9b1a5941135fd140e80848154ae7a727ac925bca12b2318f79c59f162cc8`

```dockerfile
```

-	Layers:
	-	`sha256:1ab3f3ae2188524826d6344b7a0afa0a69e28fca8d9a50c41c0ad455b282bf0c`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 5.3 MB (5334326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fada61b5721878fd909a684cb8a5d72c053eb1ab6c4ba61b748b83afd31d9a88`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
