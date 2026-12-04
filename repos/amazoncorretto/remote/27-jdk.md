## `amazoncorretto:27-jdk`

```console
$ docker pull amazoncorretto@sha256:0b6cc521a500e2ba3938bab47d866191b294b9866e9895afa1fdc2970652865a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a011eb498dab16d9277faf325378ebfb050d812f12a29ff377d77a2a22c62eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **246.6 MB (246589040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c30bf2bc0ec5027e86c3b0bc7fd91bcbc2688aef83b7d0cd40c6cc7c5bf8438`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:57 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:11:57 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:11:57 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:57 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13b26fd80b302daeb7b0e0384415e1b18433f3a1e1821642cbeb7110bc4644f1`  
		Last Modified: Fri, 04 Dec 2026 03:12:19 GMT  
		Size: 192.0 MB (192023206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9d6675cac326caf58411145cb72b01257504001ece7ae185498d39df2befe3b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ef5d81d750601259ce3cfa79702a93f84786de74efa5bd243848829a7e06fc`

```dockerfile
```

-	Layers:
	-	`sha256:86e7ab359808478514bd7e4652d57bc2f0f7963e52739808735586ed30a0a1a4`  
		Last Modified: Fri, 04 Dec 2026 03:12:15 GMT  
		Size: 5.3 MB (5335269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f39b9f7124ff2e7ac545a6dfa8d938bd9d6a0aa61d060ec85b01b6bb2b8f8e3e`  
		Last Modified: Fri, 04 Dec 2026 03:12:15 GMT  
		Size: 10.7 KB (10705 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:58106080c24e8b0b0f5ba8926496acf2ebcf2fbfd21e611076366a6cf9551658
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **243.6 MB (243639027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a962a39edb8feddc33b2052a25b30f01100f33bddbd33d7718689e6d2fc97fc8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:10 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:10 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:10 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a64c6f9fe7d3f5e58611a4788e21b03df35676252d2c9793c56bbe5aee9a2d9`  
		Last Modified: Fri, 04 Dec 2026 03:12:36 GMT  
		Size: 190.2 MB (190189658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:66fbcbd0e3cd5c6c0ffae067eb17fa6d72c95e05f3ae47c1d5055bf749625048
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5345074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbc5dd64696f8db5eeab9582d5e2d3f928e0b3d7a8570fe0ba4587c83c5ef923`

```dockerfile
```

-	Layers:
	-	`sha256:db8e2d0585023b5d577ff955305bacac8feb019786f1e19de6b06e6e6596e5d4`  
		Last Modified: Fri, 04 Dec 2026 03:12:32 GMT  
		Size: 5.3 MB (5334240 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e73d91a4332caaee0a01de8e57bc9a02ea6e62b69f747eaee9eb5010d044ea6b`  
		Last Modified: Fri, 04 Dec 2026 03:12:31 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
