## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:56c711cbbb21c8a8bacce96b406bbafb4c8ecabcfa77199166f19c1f83f0cb89
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1fe5144f0f74b43bf44fec1f163156386e1845ae0ee17ad8081688f7677af81e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.6 MB (246647854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61262fd43e620ec1758183e01475c02a85930aecaac1292136f8743d9b61875e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:18 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:18 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:18 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:18 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:18 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c1071f386334f7918dd14e72a9f66087f87d0b1a61d261c41486a4bb8f7106`  
		Last Modified: Sat, 12 Dec 2026 00:11:44 GMT  
		Size: 192.0 MB (192023963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:62624981b804d875a8d139e9a44508d4975caa638db4cdef6e2569dcf6ea9f0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5346061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e77a74d9ae165ed82f51809f4467e84c1bda4818e54600b0f5c4218e477dec59`

```dockerfile
```

-	Layers:
	-	`sha256:b7af4efa30be12f212218721722c56656237d0725e50eb4e5830df495de46da8`  
		Last Modified: Sat, 12 Dec 2026 00:11:39 GMT  
		Size: 5.3 MB (5335355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac9d89e78dff3daa0adce7557f375ef4a327189fc7a9763fafe47871b7452966`  
		Last Modified: Sat, 12 Dec 2026 00:11:39 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4753ae8ecea0c1451b8661ef257667936764c5174b1b428628dcf14c0ee71233
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.7 MB (243678095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a35172ffe70ca4b4d3bfd3de4e6f9b0562a6e7a59cfa5c20e1a7e8bff5acf087`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:19 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:19 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:19 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:19 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:19 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f968aa42f38d8e093dd366357af2df741779f72434b9fe58985682850329af20`  
		Last Modified: Sat, 12 Dec 2026 00:12:44 GMT  
		Size: 190.2 MB (190190301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:929f3f86836a4424f9a2ff19f707cea22be6b843d417fb425a4732475eaa1b1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06cd296925055841da986ef982a935a623eccdd0d4b3ff464ee81931da04e09e`

```dockerfile
```

-	Layers:
	-	`sha256:94ee48550a12035e7a3a0ea85f1bf45926c3a3705c345a58ee7ab81a8eeab422`  
		Last Modified: Sat, 12 Dec 2026 00:12:40 GMT  
		Size: 5.3 MB (5334326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf51dc5f842ac0cdff257452f5b687017540a50e8b6f201c9ab755d398b1d509`  
		Last Modified: Sat, 12 Dec 2026 00:12:40 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
