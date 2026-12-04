## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:1825d2f26fb0e0877e68d884a27ed997a10279ae51e5e243bfe8f60db4364e5e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c52635c07694d412bc341fc719b522de9187a684c659f25a30a551080bbbd3a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.1 MB (134081593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7c60c20351bb4bb7e367b56d8d5227dee34a92745f63e7afc976fb19cf7c275`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:27 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:27 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:27 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:27 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:27 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a079d6bece8efa8dc4a7efefdcef41152f18b2a8a80fd8a16160d25f3c3481`  
		Last Modified: Fri, 04 Dec 2026 01:11:45 GMT  
		Size: 88.4 MB (88437246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a018335074e7cb54f26c19840dfa4a9e487e7009ec60fd146fb1889ad100c51a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2956511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:083204558ef9fab78eeeab022641667ffb2eaf400e378934384d2531370a82da`

```dockerfile
```

-	Layers:
	-	`sha256:05bd3dd03eadcc447c000b8b590b05abf4c95539fdcd3e88618653d169c0a49e`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 2.9 MB (2947555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d10fab1af1a94dca894e44e39b10a13cb71d1ca8b3ea051c665763b0f3cae4f4`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:021c8dda44e5b5f772430af066f316c81140bc2cd9f750065a54eb891971cdf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129641816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:931475392131d3d4d0c4836a8a1bbd56b6afb110228ceeaf1593745acd19d0b0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:08 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:08 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:08 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:08 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:08 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45eb8ad425f17194e5eb346d47f79cbe7bf6d6ca63f2474917bb871a367de0d8`  
		Last Modified: Fri, 04 Dec 2026 01:11:26 GMT  
		Size: 87.0 MB (86995609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1fb54f898bd987fab4b6dfe23c3376e4009c1ca03c94bb8f7a22705b5a25a077
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2955917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd1b578a445d1bc98ae85f46df2bef64741651e4814916bfc7018937196831d8`

```dockerfile
```

-	Layers:
	-	`sha256:30186295dfd7a23e07fab1d453ef8841a635bcfa82c12fc71555bd62a36929b4`  
		Last Modified: Fri, 04 Dec 2026 01:11:23 GMT  
		Size: 2.9 MB (2946881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f2bd2c5d55db6ea7e1ac858c39ffed3e3c34640d6deda91c5fc72863f3bf7c0`  
		Last Modified: Fri, 04 Dec 2026 01:11:23 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
