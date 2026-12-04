## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:8fb1f6d69f0e1fe1591c86ce7f9f04fdf4cf58fe50583e5246300886b3405232
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6013eb703e13547a2973dff6ec0c7c2aaed1a4ff6039edfee9e292b6df0d9bad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.7 MB (172693927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23a7b1bff81fc4c4f3f7db6fab919ad827640ddc9bf500b3d659b6cf950f3bcb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:01 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:01 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45603a13293e4efb94e28ef88c3345d9842827c95b0511299ee7081171c54283`  
		Last Modified: Fri, 04 Dec 2026 03:09:19 GMT  
		Size: 118.1 MB (118128093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5a17edee399483bfb0acd36ae8376d89b404a9d9122550c0c215940336c105fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8ed4c87087458fd47d565cd9635d607f046fe34e60b247c452597e57227ea5a`

```dockerfile
```

-	Layers:
	-	`sha256:8099830291324ba9f86e511db7ef1a536b6cd285577acb3c96c934a0910313e3`  
		Last Modified: Fri, 04 Dec 2026 03:09:16 GMT  
		Size: 5.7 MB (5706234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b616bfbdd0aba07a438a5a6f66f4ccb997e07bc75df9d5486e7b186c614d3fc`  
		Last Modified: Fri, 04 Dec 2026 03:09:16 GMT  
		Size: 10.9 KB (10901 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:fd7a8dfa293e5b02d6f721f7155ee970c4808de8bfa09b7f6fae57eba9a0e25c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171464155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66060d72f75bd39dc7cf597e11a0fa8ecd2c372cf18f63071fe20a03bbd5ca44`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:10 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:10 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed077e3695bb23085f706ac05af5a9f8c4f88bec8904ecefca9ebd37ed3d28c9`  
		Last Modified: Fri, 04 Dec 2026 03:09:29 GMT  
		Size: 118.0 MB (118014786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:79ff8800d816f2ba05baee14e1f9ea0a2355c944e675d5bb0c0dc6aee1327a0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36a9035ada9935f494419641143f6a566d0119eea6eabe180db6d376ad4cee26`

```dockerfile
```

-	Layers:
	-	`sha256:3f2ba7acd049f7aa666dee35992d50b62235339b286cadad325fcf89ce9338d7`  
		Last Modified: Fri, 04 Dec 2026 03:09:27 GMT  
		Size: 5.7 MB (5706536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39988ee00c3cf38b7ea1ef7c1c4d96e57a11795b081d7b92cbc2af7fa74a3ecf`  
		Last Modified: Fri, 04 Dec 2026 03:09:26 GMT  
		Size: 11.0 KB (11041 bytes)  
		MIME: application/vnd.in-toto+json
