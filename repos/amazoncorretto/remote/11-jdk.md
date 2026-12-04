## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:0e9d1e34281c5c3061a34ce0dc485dc0c2cb53b0758d739045c7b257c33a49ad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e4e576534458ab518f79213982bdc9b6394e44df7619e111f837ad86b642b49d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.1 MB (208108725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78a98357008ea95ec5f9d1f7673b30ddc63ceb01ed6014d0438bd4479e339071`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:53 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:53 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:53 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12bc8f6308add674e5c5110520bbde9ddc837524a159fec1a4db04c6f39157`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 153.5 MB (153542891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6417146b7b55160b148b1da702d55658bd35197b4c56161dffaaf80e84eeac8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364677 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:594f591959048f7d76aa96465740db49c2711c4a7e48417b271cf6076aab3e73`

```dockerfile
```

-	Layers:
	-	`sha256:5026b40ab35b9172d9cd7ad7ea3cd71b84d606dc8dab9a5bd4ebc90a2b171ce2`  
		Last Modified: Fri, 04 Dec 2026 03:10:11 GMT  
		Size: 5.4 MB (5354192 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc5354fec611923f04dd407b6e6466b1d95499c626f58581ef5833f6105da974`  
		Last Modified: Fri, 04 Dec 2026 03:10:11 GMT  
		Size: 10.5 KB (10485 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5d3a687f7f49131e65df08a1a0eee05b646bea93de5f1d781e22eebea00a0685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205581598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2890894f7ab17b777fa61539c9100a1c5b9231900c0488c2f006171f34e5282`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:54 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:54 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:54 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:54 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7871a7e8f9af6d2b828c83b3e0c093286ba237f9b4e954efa468576f33a387d3`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 152.1 MB (152132229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:37367a5269d37e4f9c33eeb11dca6242a9e22850e28340cace6ff23c76e92c4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364616 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4dd6c5087bd75dfd2063104f6138544601c2f32b395c5a39118e8f2c7a301945`

```dockerfile
```

-	Layers:
	-	`sha256:3a5d4b3c7aa6b8ac62524cbd187feaf0f9834b2cd0967dfb33796a19db34f696`  
		Last Modified: Fri, 04 Dec 2026 03:10:12 GMT  
		Size: 5.4 MB (5354002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02c5102e62f4668ffac84825c3fb37b2500f1eb740e2446396a550e8d57ec589`  
		Last Modified: Fri, 04 Dec 2026 03:10:11 GMT  
		Size: 10.6 KB (10614 bytes)  
		MIME: application/vnd.in-toto+json
