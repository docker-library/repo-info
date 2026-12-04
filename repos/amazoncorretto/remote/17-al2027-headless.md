## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:5a6b48c1455918b83b9543114d6ee62d4098a9562e9444fc92d5d1608809a48b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3cc2a75f63b0bc32000858fd7d35874bb629b07ab5a1b91bd29baee641ff9d3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.1 MB (127110738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f120f96fe5e782f6b0e15b349621940587e9ffe8ad2bfaceff92d1153bd2a3fd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:51 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:51 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:51 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:51 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:51 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65c45116f7b370270be08ba64c7af1e7834b130f671ac256b983d102d0adcab4`  
		Last Modified: Fri, 04 Dec 2026 01:11:07 GMT  
		Size: 81.5 MB (81466391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7d0749d273be413b163cc97e39e87add96b8513d783a4869048aad249a07dda9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:844b4da798d1e11562b053ceab32ef834561581d6c56c5f8957f5800d5eb7c14`

```dockerfile
```

-	Layers:
	-	`sha256:9113a8b0c8e4867e06e90902586d3cb7a1d74f39f1fe14910116e9e6ce7521f6`  
		Last Modified: Fri, 04 Dec 2026 01:11:05 GMT  
		Size: 2.9 MB (2945929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae415b0117dcc46647e7a7c03525528a858ad6a06bb617e6e8a112f879e30c78`  
		Last Modified: Fri, 04 Dec 2026 01:11:05 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:80b40561341fbdac9f24ca5a2fdd71fb1af66221a78f367c07933eaca3ee50be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (123041679 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd3fbab57234c464e0fb4ae08ad3d1c2faa5b6d510ea8ee71ea1552321539e7c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:21 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:21 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:21 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:21 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:21 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b4502571f06e55f62e0369801617815623c4b7eb7d3f628cf9f0f90721c68c8`  
		Last Modified: Fri, 04 Dec 2026 01:10:37 GMT  
		Size: 80.4 MB (80395472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e0f4e6d08fdd217cf61329a36aa49843797abbe2a63386d7fb6802e7cde51fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b608b948d715d9698d23d697a9abcb24746facb8d94999dccc284b58e007d928`

```dockerfile
```

-	Layers:
	-	`sha256:d623625915de5b6f9bb3b269805da3fcce92c5f4b546874f1a58712599e882e0`  
		Last Modified: Fri, 04 Dec 2026 01:10:35 GMT  
		Size: 2.9 MB (2945253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7854729fca34c37a3b8f940b7100c701d8d71890142e9171bae596e3e0fa1013`  
		Last Modified: Fri, 04 Dec 2026 01:10:35 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
