## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:168774a60dd6389732c9f99e04818cd9cd00985f26fd6b28f58dc15fdc336d76
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:25edc8a361cc321cf897e4798ae408f0fe5f984a0d6bf7c2fd2a5417a1083f90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.3 MB (244271059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c444b6289c224bb20656fc3e14ea54543fa4a435114557b50475e1a7a56f4c8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:09 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b2b688f6541ce9b19e57c72ee7c83431b9c9a550d9d2638d74b53458fd1e08`  
		Last Modified: Wed, 09 Dec 2026 22:12:32 GMT  
		Size: 189.6 MB (189647515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:26e0b1d7e90e6dab0337517c03ff6d359b100602833f18e2fa17568b9a89481c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5354276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f887fec319e3ac611efaf5f4c88fb25081108310d84ee2d956dd5993c39b5c2f`

```dockerfile
```

-	Layers:
	-	`sha256:7f5fedd27a2e57baf0e2416490a13fa19f2957edd51860ad0265d2d5551be6e6`  
		Last Modified: Wed, 09 Dec 2026 22:12:28 GMT  
		Size: 5.3 MB (5343570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71a278e0681b226665cf320f9f4118befd3992d3ab1808e70371dd9decab594c`  
		Last Modified: Wed, 09 Dec 2026 22:12:28 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e4bd67004ade7811bd982887d6b9bb0ff8d2c83c1824f7b0b3596c0ccb409895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241021580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a4d7732f0cfd0abccf8723db34e2287d951ec1630b105aa607f5004f29113d0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:07 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:07 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:07 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc25359efadc20a68b8ec462a9f34915c2c11994f09030b4367e95229d84c930`  
		Last Modified: Wed, 09 Dec 2026 22:12:33 GMT  
		Size: 187.5 MB (187535293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:46544f51feb06a9298ac374a107a64c1122c5eb6f7c3b694ed4b333b3908162d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5353385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cc925457053bbe9f0d84925ca5fa945b04d61b1a56be4fe9939dbe43207246e`

```dockerfile
```

-	Layers:
	-	`sha256:a65eee20d52ff65054e70ed2d801f68a4ae3cf5583268009f6ad423784c55dc5`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 5.3 MB (5342551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8fc7797f69fc21d0770b6a949c1da336d43f1efe29aa79869950fffd0ed25714`  
		Last Modified: Wed, 09 Dec 2026 22:12:29 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
