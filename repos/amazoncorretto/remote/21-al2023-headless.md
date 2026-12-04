## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:ffc954d9f2bb0d7d3d1ff01ad420ec3f4d44334275b6e39002f60f365bf7e1a8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9ea04b7b3011ea3588602e5d9415ddf0e80303c64391e3d10958bf04d8485b6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144076597 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55a7a11730944c34666f6be45f0e0a194cc9ccedd11b3d73d4064e28914a702d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:07 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:07 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:07 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:07 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:07 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ddb7f54f3c4971c01d2ec4e27b03e72078d891c20d564886bb298690398ae8`  
		Last Modified: Fri, 04 Dec 2026 03:11:24 GMT  
		Size: 89.5 MB (89510763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2d12cfe48688f84d4b2c274134eef13e394c723183a802f8ea3934b6d7d42005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5208016 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e62ceddce62c5be0b2cb1b26bdeb973d041826a3a6e468467759d4606df13908`

```dockerfile
```

-	Layers:
	-	`sha256:7f5cfa3b5045687fd8e39545f0a2a185803012e5a953b88582a4cfba08d75cfd`  
		Last Modified: Fri, 04 Dec 2026 03:11:22 GMT  
		Size: 5.2 MB (5198754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:046f8039b733b35b45c9bf458a518dcdb9e67a48444064e477ab410aac4837ce`  
		Last Modified: Fri, 04 Dec 2026 03:11:21 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d0f1fb698ebab981fc5ef7ea6f2e5e58b7fa8bf20c3f7450d6f9c53555637c81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142093183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ffba9c8a9d88efb7908b385bb952d416e1c4ddf3d4a06626a0c73c1a546f482`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:14 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:14 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:14 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:14 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:14 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4403b0e91d4385214d4b7cd5a09c7751134324842a87515778523c1f83518775`  
		Last Modified: Fri, 04 Dec 2026 03:11:33 GMT  
		Size: 88.6 MB (88643814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2b765cf25d8b3f9bfbaa6bd4479730a4e234f373270307132457647b3b4f5629
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:586fba56271555f65753e9fa0d93e3f154c2644c2cf38b61f3158e968ad20fcb`

```dockerfile
```

-	Layers:
	-	`sha256:662b6a0e3a8da711fbd51edf62fb1eb2a80c8f27d565812d9c11107c01989760`  
		Last Modified: Fri, 04 Dec 2026 03:11:31 GMT  
		Size: 5.2 MB (5197557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d40ad0011af61d396493579412499c6938e2c6e606a87540dd2767a550c9cb6`  
		Last Modified: Fri, 04 Dec 2026 03:11:30 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
