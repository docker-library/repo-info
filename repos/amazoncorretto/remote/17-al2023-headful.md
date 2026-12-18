## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:4a8fed7e7ce01505df3e5ce3f60f4ebdbc3e5d666ed1d349948baa5ea2577783
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7342b05fdf39b2b351ed5aeda67c5dd69dd9e91a44ba53df17de587f3f3efed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.0 MB (137996947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef403b7cdf1918ae6594f8eeca5f530305424c2c68e3e800dd92a774620d01c3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:53 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:53 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:53 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:53 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b31342788963236bd47efff3604f0d417c1014d1d2519fba56a73c4c839f990`  
		Last Modified: Thu, 17 Dec 2026 22:12:34 GMT  
		Size: 83.3 MB (83348763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:70acc80d83be91f02fde6cb1f8bed1521f722c95a0a222b1cb3379e2c55c9bcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5277873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a7b8c972fab98377b4bc381959958dbdf4ae6fbec76ef0d3aeae68ebd829432`

```dockerfile
```

-	Layers:
	-	`sha256:116a8daad3a084b8d8255eaaad7136dbfa94b62d0c72a5fb1ad38630252e8f58`  
		Last Modified: Thu, 17 Dec 2026 22:12:32 GMT  
		Size: 5.3 MB (5268443 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b83a24f75accd407ef16af6a7f4b57e4029d6a12387b922b2c502dce3877d24`  
		Last Modified: Thu, 17 Dec 2026 22:12:32 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:eadf55a09e9448b27b9e6c0237992d5cc840be280d697a47c651f4086c9e8d77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136302292 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d61b9049d1aec19d5b9577a04568e854d22512c5105fffd62910a6cd0c71ebf6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:44 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:44 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:949ad4ba7eae116baef5f3f980ffb6fe5ab377eab0b294ae3eb6079130fab769`  
		Last Modified: Thu, 17 Dec 2026 22:12:31 GMT  
		Size: 82.8 MB (82791119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bbe9fd8e254db19ce5eddad27f50873dcae62e12e4980bbf1a11d5821f55778b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5276770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c5ca4406c3aa3fc95e35654e8628374ca881fcd5697a1a4c62e01980e9ba805`

```dockerfile
```

-	Layers:
	-	`sha256:690420d7f0907b23352d8d6684bd236435f80b55caad2a53012523053067b5bd`  
		Last Modified: Thu, 17 Dec 2026 22:12:29 GMT  
		Size: 5.3 MB (5267247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2a8d02e892d4f308cb531a5c8b2d894b18952e14a3a23c7670ee1b6293f173d0`  
		Last Modified: Thu, 17 Dec 2026 22:12:29 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
