## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:a8bc238021f6da9cb9e2678cd5623cdb818b54367b228e6cd31e3343696c2773
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1719141966b9c10d18d0a0402a666941c21b1e49a620acd1654c05e9e088f6aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.4 MB (148412997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:354e3fd4040b56ab8ff3b0e464681a544b96bbac3dfd810babdfb61ad216b28a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:39 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:39 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:39 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:39 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:39 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ad8288f5f7f6b0d1d7190c941713a635db17b1b2cc36844969277645c705051`  
		Last Modified: Fri, 04 Dec 2026 03:11:56 GMT  
		Size: 102.8 MB (102768650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c00cca40a1a0b0c0f0deea87c5976df15f78d13fa7c3d28d8bd8ac8557493df0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2966449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e3c69c8a5a627f9ebdc2c67dac09e3a02feb33e803749a268eafb3e851a1827`

```dockerfile
```

-	Layers:
	-	`sha256:a51378d8600bff925ee7a43d5f1d912bef35e53372ff8c9a2581fdab45d62c61`  
		Last Modified: Fri, 04 Dec 2026 03:11:54 GMT  
		Size: 3.0 MB (2957496 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f9e622d57675bf4eee4656580f85c60c53cb5df7cdf7b63d4408a6fd39d6840`  
		Last Modified: Fri, 04 Dec 2026 03:11:54 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5aa72d7d493a73b228cc7ba80965314277870b1115d24dcfaffcb98b29fd3811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.7 MB (143718868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:121aa070f32ac0d65221f0b4e49fb0030e32148c9f6f8e42c7af6bb4337e51e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:41 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:41 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:41 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:41 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:41 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6d7009bed248d48ea7f6eb7477509d6fc36693bf5f23c980dcd26077a3bf6a1`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 101.1 MB (101072661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2577dfa03a66a8f91516b46e257ff5f288db747a0bbd494a43426f381f14ebb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2965864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a1e5842dd9a9a41913bbd5ebda298ee0a4928262fb9ffc353f5f6378d57cd5a`

```dockerfile
```

-	Layers:
	-	`sha256:4c40e0b5e768d257dce8ca6debbb68661040326bb979c7d531fbc03616cf87d6`  
		Last Modified: Fri, 04 Dec 2026 03:11:58 GMT  
		Size: 3.0 MB (2956831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be7045568f9251ea913f0e7c7531fc97516f639598513cec282bf795b26aa298`  
		Last Modified: Fri, 04 Dec 2026 03:11:57 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
