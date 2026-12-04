## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:bb5f01e56c401248fb124f19939fb7ba06a7157c73693065de49ce2bf7d3042c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:843428e52b9fa1ffcde1002a8c22d89cfef6011bfce9bf300d7b50a49d9037b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131358943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:137b6935fd170f32b1872e2ba0872d29c991181a397484d8bc6fe4811d331b82`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:39 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:39 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:39 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:39 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daf8b4d26bc0665d1ec57dc568ab4b5ad4c0bb797446df05d376b5d71c91015f`  
		Last Modified: Fri, 04 Dec 2026 03:09:54 GMT  
		Size: 76.8 MB (76793109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1e8004080ad00827630a8f912c3ae91e06a179d41567ed3f36a932457eb8c8ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0bec63aba9326f00527e04223e1b9a0cd87ffd2aebd0c6570dfb2d0ab751c1d`

```dockerfile
```

-	Layers:
	-	`sha256:d6aa9b2d869e78c04ef4997c1f171ece3fc37c42253ba71502f956ea2f4816c4`  
		Last Modified: Fri, 04 Dec 2026 03:09:52 GMT  
		Size: 5.2 MB (5235661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39d5a70709a0be5b5113e9fa791139e53e73b97834cb8b9c2c36d3ca4a9b0338`  
		Last Modified: Fri, 04 Dec 2026 03:09:52 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:6de1c8cf182aab4c636276bacee1f4c13208935a1580feb3ab06ae26ae3b91b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.5 MB (129516465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53186de4edc6a592a327eabfde78863956a5961f68fe4cdf3763ebb18e333dd1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:29 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:29 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:29 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:29 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00bcf7d4821d752f57f701c578cbc3cb130df2982efaba20c5cc583667ccdd9c`  
		Last Modified: Fri, 04 Dec 2026 03:09:46 GMT  
		Size: 76.1 MB (76067096 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8cc04eca8c07b11a39ac41d223cc1ab22a20427f6fc2830d2988f5ab817901a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8b2de5c76b46e331dffd41df2337019899f8c12506f8510332e97d6adcbccf5`

```dockerfile
```

-	Layers:
	-	`sha256:87d2baa7b99df792fbf786ac70bfde45e70f6cf9a4f5494472e8715987beedf1`  
		Last Modified: Fri, 04 Dec 2026 03:09:45 GMT  
		Size: 5.2 MB (5235294 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c985548b5c14ff786e1348994ce27f5c3dc9c705cb1f6706b1dbed51dd9c6f8`  
		Last Modified: Fri, 04 Dec 2026 03:09:44 GMT  
		Size: 9.4 KB (9377 bytes)  
		MIME: application/vnd.in-toto+json
