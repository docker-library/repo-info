## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:62c7a4b5a0742ad148ad5949170efaeed9db5f01c56c9ade8bac2b5ec4a03793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:013216bf73bd12e40d92a036267430a4178cb9119e7a8cc3ef619a4118c0c85c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.9 MB (144866319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab4f1a332013ab6892d3465829a6e5a3e96fde95e77df6ecf3805e7b25c3ea32`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:47 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:47 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:47 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:47 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:47 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f9ca03a12a69d9a1ac79db562c3495fb9ed6b5e046c858fe03aa05874be9012`  
		Last Modified: Wed, 09 Dec 2026 22:12:06 GMT  
		Size: 90.2 MB (90242775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0a60e272a30998133be2a3587919738b7f66a889bc9df362400fd3e3f9c948f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5233699 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e5aa48b85ed8e3a34dd90cdd316c1d7b782c9f12afa5275af500d16cd2064c`

```dockerfile
```

-	Layers:
	-	`sha256:d568b135ac723ffb976d25c0658b8e1fa21a004a80b91f37bfb1c02d0fc8d02f`  
		Last Modified: Wed, 09 Dec 2026 22:12:04 GMT  
		Size: 5.2 MB (5224269 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c7932cf13512f054f4ca3c070f54da1df0d78c292bdb8c88913efa8b70f605f`  
		Last Modified: Wed, 09 Dec 2026 22:12:03 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0415b2baca1fe9ad23f7e1da633e58d7373e5f072924d6e09036481ad3e8c001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.9 MB (142865415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2cbed825b909fde7eaa28ff8aeeb38e1ffc330c81b662616ba0911953efc85c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:39 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:39 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:39 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:39 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:39 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aca3601acbb44ac7b518ac63308f5be772f547705eb74b67b9a63ca3e6e1e6e0`  
		Last Modified: Wed, 09 Dec 2026 22:11:58 GMT  
		Size: 89.4 MB (89379128 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bad3c4573c7069db8c5d459899ed44358f6ff68509f9566b242eb654a5c87d52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd4c5b41fd4014e0e24b9e1e44a7feffcb2f783964097b9da16ffa0dd208e683`

```dockerfile
```

-	Layers:
	-	`sha256:f507e00ed42b02d6c182931b8a3068fff183e63553f99b891310ed8928b5ce65`  
		Last Modified: Wed, 09 Dec 2026 22:11:56 GMT  
		Size: 5.2 MB (5223075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2942c15abe6460fdc2074127f329881ca32be02a5e119ea8124b31e0a8e5b023`  
		Last Modified: Wed, 09 Dec 2026 22:11:55 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
