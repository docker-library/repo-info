## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:39d4777656028087d06726d0ea499b994e0937c713b45dea1093579332da7a2f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:173d2d8f3fb4445ee40aafc3a5ef9edfa0ee6c64ed7ba7abb678fd0506fea7b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144808568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af64d25607f9f705a5b778bcdb020f3d843dd3dd1d0ad379abee313f01f9754a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:43 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:43 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:43 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:43 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:43 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:440b56a54a8ccdbf9e78a7bc1825687d38b1146914d2d501fa6daf85ddc30efa`  
		Last Modified: Fri, 04 Dec 2026 01:12:02 GMT  
		Size: 90.2 MB (90242734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b869f364f6a73f895da20c7a68ee92a79256c58de01989f7fa858b531b331f14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5233614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d25a3e719fce70687414a652d2f9109ddc3182b4410c89fe3e5ec06176344425`

```dockerfile
```

-	Layers:
	-	`sha256:9ce570427fc3e1e3462e8e3bb63905848930231085e04d229f795b46fdb05f63`  
		Last Modified: Fri, 04 Dec 2026 01:12:00 GMT  
		Size: 5.2 MB (5224183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:683e303d99129671bb356c7cf082d8459dd2cb22cb9637707eee131a4de012d6`  
		Last Modified: Fri, 04 Dec 2026 01:12:00 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7a781ff1c62142787bca2a2268759576a15d19bc5f22778d9da0bd29ce828df8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.8 MB (142828242 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a170e8e829eb73dc97fd112f85bf7dec58ed5bcae04cdc03557f91c8eec7868`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:25 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:25 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:25 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:25 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dae3a6d96c8b241e685a64bf795ef706e957e7ea61fff09a813942b1c4506fc`  
		Last Modified: Fri, 04 Dec 2026 01:11:44 GMT  
		Size: 89.4 MB (89378873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:48b7d5dff7cadb04dd5996a71e9b064428fa561d8903577b2808bbd64ca82044
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c30901dd877a5e6c827fe885cb39ff9e424c6d6bd19e3013e11e7dded881ff44`

```dockerfile
```

-	Layers:
	-	`sha256:ee75c8ca626c3efc9893ee1b1579d9c63687a328f8098a7dd46d9671e66f1354`  
		Last Modified: Fri, 04 Dec 2026 01:11:42 GMT  
		Size: 5.2 MB (5222989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a37e7c56f59691f0f69673fe34282d1884bc185e39a6da63a1ba6c8a676c6972`  
		Last Modified: Fri, 04 Dec 2026 01:11:42 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
