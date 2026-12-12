## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:2faeeb0fa7486821803a731aa5b80646a2a856437f22077216842447e7ae20c9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b0e19968a4cc1b91dc9b46a310de7f9a7f2197a1e525e5eb1c45d8a64c91eb90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158469252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08d32f88993ff39eccc672724f4660035280c9943da377560189b0c708136964`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:03 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:03 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:03 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:03 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:03 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05edbf9c0211cd2b03714ac86b0b73ea241f794592fa9d5ed2d53aab7a84a106`  
		Last Modified: Sat, 12 Dec 2026 00:11:24 GMT  
		Size: 103.8 MB (103845361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:36ca6a7fbe34f598e4f889acd1de2b5d7bddd5cca5926b7aee5de5f36e4bc764
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5218036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbca8a94b5ae74b0b4369479827270953a94446e8ba48bfe90d55d2cd1e13c0a`

```dockerfile
```

-	Layers:
	-	`sha256:99e7383551c77b81b4659e711a4c7be00f218e3003e06ce9aca4dddf272afea7`  
		Last Modified: Sat, 12 Dec 2026 00:11:22 GMT  
		Size: 5.2 MB (5208781 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8565c6e3e484cb7860f970402be411a400bbb1cf85292ab646bbfe185f2a7ec2`  
		Last Modified: Sat, 12 Dec 2026 00:11:21 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1937b2de3214c902762020c8ab7b7ab0ccf51a17afbfafbee42c71624636227f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.2 MB (156243044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5680dba47bf2d66aad0a8fdd525aa731db734b8064307b27c7fd51b0f2bfdf88`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:50 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:50 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:50 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:50 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:50 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:311fa6e29f76fd3bc2c8a8e121c15ac1ee0ea7147039c4db14b0348593d0adda`  
		Last Modified: Sat, 12 Dec 2026 00:12:10 GMT  
		Size: 102.8 MB (102755250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e2a64cb1dc48d0f9606b8bf400b31780cf9273633119ce82690723dc69cd0a6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5216939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb42835513a2e9b8cebc9e21e60de208e2b42a43077c5bf61719b0502a8ca543`

```dockerfile
```

-	Layers:
	-	`sha256:999740e2b25a2731410a8a9925bb19e4836b6e7626a7d5d0f7b421b283df7c04`  
		Last Modified: Sat, 12 Dec 2026 00:12:08 GMT  
		Size: 5.2 MB (5207593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6788d1d54ba65d46d725d77e09a544f088e7776c26548ade3dcc6343381068a`  
		Last Modified: Sat, 12 Dec 2026 00:12:07 GMT  
		Size: 9.3 KB (9346 bytes)  
		MIME: application/vnd.in-toto+json
