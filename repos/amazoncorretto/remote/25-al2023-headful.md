## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:1bd2eb117aa69a4f0b77772ab297188959de201464b9f90086a7df7c2ea792ec
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7771adb483125307529fd3874f35dce2a860325aa2ec29e2c77921083a571b17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.2 MB (159197326 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c180db9610c5aa9dfcb9393b8eef56957a34e94be908d5a8b304479dc8a79a03`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:17 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:17 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:17 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:17 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:17 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a741df229fae25c3968a058eb7e86aa1d162a7d034818ad37268689a05f33832`  
		Last Modified: Wed, 09 Dec 2026 22:12:37 GMT  
		Size: 104.6 MB (104573782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3a54bea8c3f1ea64890fec40dfb6a95df0cfc8a44d70b901c74be710ef4a8b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5243631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ec783c96a9f034cc131ea1f2ae2c6598c87ab5255d4fad4025c323cd7eabeb`

```dockerfile
```

-	Layers:
	-	`sha256:5e4717a66463135fd472d78053d9c94d88a57feb9094e4b65ca4c97149c4a794`  
		Last Modified: Wed, 09 Dec 2026 22:12:35 GMT  
		Size: 5.2 MB (5234208 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d10a4fe1328f702a7b25763ad39440bc37a12d6e0a23561d5d4720ca1d5ef0c`  
		Last Modified: Wed, 09 Dec 2026 22:12:34 GMT  
		Size: 9.4 KB (9423 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f3a1313f9446f17d6dfc7694439494fd977e04647dae5d627f0fe9daaef88689
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (156990117 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b379b7155d1ef468a1e594929b3b34e5c709281f22faa4428b972160bd0ef23`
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
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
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
	-	`sha256:c90c5dc03b58ec8bf20e4cbf38d834561ff761c5b153f55e395acc3e3c895a52`  
		Last Modified: Wed, 09 Dec 2026 22:12:28 GMT  
		Size: 103.5 MB (103503830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:95558b7a68e764c756f1a2abccca8e81bf338514b03bd3a8ddde275d53809ca2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5242539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4aeb5017909621c1b48cbcd53a5d4fb6249a49db501cc7061858f6cc66c4420a`

```dockerfile
```

-	Layers:
	-	`sha256:cb1d3270bdb9ec9eb8d62c79672c144cdf0f001447411134b53b11de0731bdaa`  
		Last Modified: Wed, 09 Dec 2026 22:12:26 GMT  
		Size: 5.2 MB (5233023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3233be1665de80b68f5ccd4f3eced505a3f95da0c26466ef8a64258e0626bb87`  
		Last Modified: Wed, 09 Dec 2026 22:12:25 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
