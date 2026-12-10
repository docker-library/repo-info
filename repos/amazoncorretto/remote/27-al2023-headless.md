## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:be8f52817f0bda4f15b4d8137181caf7f9896d96dd96a45865604bf3cca57865
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5ec36d9bb8c52de6604cb767be2da2a13a5bc7c95474d1b4ff0ad5fc09ac5d9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159863299 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dbc5578e4099a7796d4b3a687f142f7b7040b317998c7431c00ff2494b3cda5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:37 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:37 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:37 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:37 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:37 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300f18bbec1784e371f9b99cae545908eeb8c794483e2e457264cae601430964`  
		Last Modified: Wed, 09 Dec 2026 22:12:58 GMT  
		Size: 105.2 MB (105239755 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b43c45d9bdb57ebf3ec1255cc79db9c5c82bf5968e666eba34b890b1e5d3ad78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5214758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6867f4e2b4d21d7903e00bbb91f3052c64d9ece2bbe7aa2983bef6f06492467`

```dockerfile
```

-	Layers:
	-	`sha256:578d66191a41c3b2d18100fa52b496fd204167f4719925d62de2db6ef3d88b15`  
		Last Modified: Wed, 09 Dec 2026 22:12:55 GMT  
		Size: 5.2 MB (5205504 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:350ef118c7f856949885075eb5ed8041d60453a6c9d4367bdd52bbed978b6864`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 9.3 KB (9254 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f7badab79375f6d8705322f3d0a6bbb5f7bb524120d2184ba3d495f9582806dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.8 MB (157781819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b403a00f9441a4eb48c398e1fb2f8f31571eedddf2ccc2d051a282a361f9860f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:33 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:33 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:33 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:33 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:33 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef574dfe2d662539c91249c3561d4a2c038b3178b9a744bfe28585de737a313c`  
		Last Modified: Wed, 09 Dec 2026 22:12:54 GMT  
		Size: 104.3 MB (104295532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9006fd9a7767dd0cde0172e0c275e47ca2d5f5238bbfce2829f48ddab6bbc260
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5213658 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a0b6addf389aad8699bd8248947bce567f91fba0057c12bde73efd8dd68f6c6`

```dockerfile
```

-	Layers:
	-	`sha256:6c6af9b291ecb6b47b7e0f8cf0577f42cf77d31bd50b402c20094d1a32b01be2`  
		Last Modified: Wed, 09 Dec 2026 22:12:51 GMT  
		Size: 5.2 MB (5204312 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d13cee0013b5ed728fedcc3b4d80723fa9d1a09d1214f30cdd60e6d66e35a6d`  
		Last Modified: Wed, 09 Dec 2026 22:12:51 GMT  
		Size: 9.3 KB (9346 bytes)  
		MIME: application/vnd.in-toto+json
