## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:4664ac3b4eae6c73a3135e3043758ff66624b1271bbfd5a7aa94e8b6d9fb2268
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d7db3d920403bb443e5b8751786beb6d3e5c3d0bf24f525bb2f438aad27d0781
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136286731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b3ee7305ca2577e31b2c78080e56f410150c6e49210c92af3c4f52bfb5d8159`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:15 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:15 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:15 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:15 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bc806b68212b3a78038182f5f0844fe389406337f90140189bf5b13ae7c1fe4`  
		Last Modified: Fri, 04 Dec 2026 03:11:33 GMT  
		Size: 90.6 MB (90642384 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9fa8dd990fa1692458f21bdf73c18903f45e1591274815e5e86cacf9ee3e3ec5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:228c39f66d074d504983bcb2efbd4e4e0b252d306fe9c23f0f88eb6869921334`

```dockerfile
```

-	Layers:
	-	`sha256:bb48dd1ccb82451eed1bd9e34b1c63a675c515ef079a3aa7a8034b236325b90b`  
		Last Modified: Fri, 04 Dec 2026 03:11:31 GMT  
		Size: 3.2 MB (3153569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e21b08641fa500b878efacb3c874a050bc7784da21527556267c7f837c12561`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0da85be2e13c5f03eeecb1518bde8d81766a8e2c8a121a10bdf11926a0b28911
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.8 MB (131816030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:696fe19a01badd512a6095ee080a95ea6993d6032ceb4b3f4dbc66fd22ff3e66`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:12 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:12 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:12 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:12 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:12 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70c7e92c74c13ee152e405c4fd1301646351e948575d0ad845bf44dfce891bd4`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 89.2 MB (89169823 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f9f14122d03686f9c52b1cbf377dcf72421197957c1cb0a9ca7212bb79dec943
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:624318f54cd32e145070bc7afb839ee4677466918fda964a384ebf86b5623135`

```dockerfile
```

-	Layers:
	-	`sha256:41a8b3d03509c9d2174714e7585cef307c4417506ec779ea4fa1df144576b363`  
		Last Modified: Fri, 04 Dec 2026 03:11:28 GMT  
		Size: 3.2 MB (3152898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dba29c2111ca346d84b88527f59a4b007cd2df9c4f69a17b488a16fd56140d37`  
		Last Modified: Fri, 04 Dec 2026 03:11:27 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
