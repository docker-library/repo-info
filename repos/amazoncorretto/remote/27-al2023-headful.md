## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:b455a472875e23adac83ee6700753e81668fbdeb480d6ddd40336e3703c70fe1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5463b9ef0cca3696bff3815569b486efe819f713640ebdf4bc163a648ceff8b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160587128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cf70145b29d7725e56954bd76ecf520d5d382dc90497ad5449c7a9b092691b5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:25:28 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:25:28 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:25:28 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:25:28 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:25:28 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:25:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:651b670a53ab4167ce32a657680477381f736bdf18006e320962c3674049a157`  
		Last Modified: Wed, 16 Dec 2026 03:27:06 GMT  
		Size: 106.0 MB (105963237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:612666c17a74c7f67dcd5abe55acaec4824273aef4c0b8474f51ea1a6109fafb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5286151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bed73ed541ec4a359e44da9562bf9bba492f6bbf01cbe2afc5acdf6600e3b8b2`

```dockerfile
```

-	Layers:
	-	`sha256:233b7512cbc623c8fca67a76d4315ef117edaa96800ea04d7e16d82f52ada075`  
		Last Modified: Wed, 16 Dec 2026 03:27:04 GMT  
		Size: 5.3 MB (5276727 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d02a92a45a4127354840efb5bb079649146d49cba95d4fecc91a860064fb0a99`  
		Last Modified: Wed, 16 Dec 2026 03:27:04 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a1cebf0c1e5783f9e325ad54adc78fe6c72d29a5aee9caa58c60e34d1546b6f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158523485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:158d510fde43967447470cb854a22e870ff5be1ac3b0b326734a7ffbd37d077d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:08 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:08 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:08 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:08 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:08 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bab81d9785ea992a54055aaa233e78a42d6867b82769ac5905acee316379e976`  
		Last Modified: Wed, 16 Dec 2026 03:54:55 GMT  
		Size: 105.0 MB (105035691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f74fb8c65bb362fdd296eaa6e6aa45f66a20446323d9bea4ce7f79f3467c72b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5285054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d023d45243dc64109894f70b8b02dd80736e5639c11925212578a2090c1d4f8a`

```dockerfile
```

-	Layers:
	-	`sha256:70f5016cfdfbd00f5e90796fbd2f2740d9dcd7ef40c7e4a2e9f2b1fdabe9a8b2`  
		Last Modified: Wed, 16 Dec 2026 03:54:53 GMT  
		Size: 5.3 MB (5275538 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ed562f30175224d3228220ac536c01f7256ac4e2f7811f53273a3cafea733cd`  
		Last Modified: Wed, 16 Dec 2026 03:54:53 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
