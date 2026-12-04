## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:7870e85490dbfee88215ece0d8e02bc0bc582908943f8bc17def3b796508788e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8b420378c858e2c38cdc57d36efe74d98d5cbe28be3a4c2ab497937d4ff1a473
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144076660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dc6f10869bca034c6fbb8d5dff3fb1b6df338e8142b875301156077e67cd073`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:37 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:37 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:37 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:37 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:37 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce801138884937704a6b7e072bf02ecf21cc3a0214951d0645bfb45ad8b98207`  
		Last Modified: Fri, 04 Dec 2026 01:11:56 GMT  
		Size: 89.5 MB (89510826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e24e890896f35405b38e5ba513b8c1e736416fa5dce957decff9caebf8489b77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5208016 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06e4aaf2020619299ad9adaa0a6b2974f5f691ec3575615f5cd6a1cd0600aa7b`

```dockerfile
```

-	Layers:
	-	`sha256:fced3de025da2054832016d274d4411fd605fd97ce5b8ca7382754b3f0746982`  
		Last Modified: Fri, 04 Dec 2026 01:11:54 GMT  
		Size: 5.2 MB (5198754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29a44e8d77c8f48b1d1ada766cf55dbaadd544c8590fcb2696195087c6ef3acc`  
		Last Modified: Fri, 04 Dec 2026 01:11:54 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6b7992ea5abffe5023a3308ad4121382225b7840d1b6950729711a9eb629c45d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142093132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a559b9d1c49a93f8f67e40f84d7dadf4268ab4d380d3466d81002e531e166c1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:26 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:26 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:26 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:26 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13eee6fefa8c768b3cc3b32f1e38c1cde3f340bba6b71940284264c26047417c`  
		Last Modified: Fri, 04 Dec 2026 01:11:45 GMT  
		Size: 88.6 MB (88643763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:432403e76aeb2bbc53b17764490703839104d93a8e5f25907da1280dc37d544d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d7d490a492158dfae4344c1fdf8523a989586c5788d327bba54404ef0bcc7a8`

```dockerfile
```

-	Layers:
	-	`sha256:7157619cbb5bb8917d2c7935044553bd59c677ad91551682036103178fd02a77`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 5.2 MB (5197557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7c6e8ce5fd3991edd55c4ea8c48d3f19de9409f794582008fc2bf2bebb867880`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 9.4 KB (9353 bytes)  
		MIME: application/vnd.in-toto+json
