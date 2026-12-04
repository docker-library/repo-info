## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:7dea106788e62a48de8d143152b770b25f11711a8132ac2f5392630eb63d23f6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cd51251ad5b8087c15c5367478502ed280245aff38c2ec287f0634c756abaff6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144808573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ec94c0bd7355fc4fb60cdc5a3d141fa072f0047e31a70ecf2ebc4e121605446`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:08 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:08 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:08 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:08 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:08 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d13d62109a3114e2c7a9102d0ebbf8f1440aa911d4d4c63e56a0450430f5fb6`  
		Last Modified: Fri, 04 Dec 2026 03:11:25 GMT  
		Size: 90.2 MB (90242739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6f5aa3092640490437bd9f2a2d54e954386aa4d865a003ba21acfd691fd35f2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5233614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21162005269e278bfd582ed5ed814b8fc74bd4157ffdfc3db7fb057e40e5bb0c`

```dockerfile
```

-	Layers:
	-	`sha256:ce834acdac0c777cb31f9c882327b65cccc14f9c7134c71005b11fafb56ca189`  
		Last Modified: Fri, 04 Dec 2026 03:11:22 GMT  
		Size: 5.2 MB (5224183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46edcc980be5cb464d4ac773de8ba02098a4693e1a6c13798cf4bc27f2f8ad07`  
		Last Modified: Fri, 04 Dec 2026 03:11:22 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:93e9bebba49b6017e4eee780b7a91667b4bf9e2f4d30a5e3e876c918fbf3e624
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.8 MB (142828207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:239150353e56cfd07b51499b5dd2388706600751584aa7eec24107dbfc40db43`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:16 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:16 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:16 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:16 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:16 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96987d2489765c5bf5283bf5383d04a0618001104288d41f6bfd8a773707ea56`  
		Last Modified: Fri, 04 Dec 2026 03:11:34 GMT  
		Size: 89.4 MB (89378838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b3a86d1241e90824b519bbd9a0b4cf98424e25b1fee30e75effd606985e6adb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b63a0c4ce61a73b61338f7cf2a771e554d1697cd44c672e46d5f02475f7d093`

```dockerfile
```

-	Layers:
	-	`sha256:8109a1b5e124519d2db53bf3d8879e25e4f55cd2c094d33fd799356b8e8c219a`  
		Last Modified: Fri, 04 Dec 2026 03:11:33 GMT  
		Size: 5.2 MB (5222989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a98f1b16c5d95e16db0fda152d5772ee7c94088695e7daa4dca6a069b54e3cec`  
		Last Modified: Fri, 04 Dec 2026 03:11:32 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
