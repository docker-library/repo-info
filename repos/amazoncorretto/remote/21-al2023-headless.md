## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:c866f5213c988e77984a38565d23757334a90c788a4b384d5b4f529ddc91939f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fa494ccddb7515bf43917b32e0c028943f1441e41242558141ecdcefadf8c4e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144134364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8c984e9c90744611c57fb3e60fbb3490b0780bd449d14f7dfafe55efa2e0840`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:31 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:24:31 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:24:31 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:31 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:31 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c013072c5947760bcaf0ac8d9adaa914cad1d27bc248d5f8396abd8c47391d59`  
		Last Modified: Wed, 16 Dec 2026 03:25:17 GMT  
		Size: 89.5 MB (89510473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4c7950db84523b2f308e8f175644eb237deb1e8382901564b224437cf62d685d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a706a60638544438109df88077e3c94bfcd8d946aeda5659ef386d91539c22b2`

```dockerfile
```

-	Layers:
	-	`sha256:5c1b2a8bf0b032ef48e9994616e1bc9d1d77da2ab8bef6f6f4f81681ee4e8f18`  
		Last Modified: Wed, 16 Dec 2026 03:25:15 GMT  
		Size: 5.2 MB (5242886 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:244b012a0d1bfe0909db38b84e2c9ac00eb95af23514aae67cad4424e2a279a2`  
		Last Modified: Wed, 16 Dec 2026 03:25:14 GMT  
		Size: 9.3 KB (9261 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:be7dd44804bf4d3e579142a4b2ec1913c9eb4ff9b7029e080d511fa89e6bfa20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142131124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:508d777bb047bc56e15c652ee42c7e75f3f7727cfef4db6396d753ec921d54f9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:44 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:44 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:44 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:44 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:148297907819b008e6af384dc59de1e21982fba44e0b3ee3f08442329ca81fb0`  
		Last Modified: Wed, 16 Dec 2026 03:53:31 GMT  
		Size: 88.6 MB (88643330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:400e53f1c5f6b227552440eb5168de8015d9a6b695d43f699c15a00a766f1d18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5433e69a68380c2c2ce0827bc69c743ee8adfcffc40b90fa20a56c8eda1aa6bb`

```dockerfile
```

-	Layers:
	-	`sha256:23e26a081f024d8ed8ab3ba993ccf8a21e0664263492ec4d1e3414be72920f1b`  
		Last Modified: Wed, 16 Dec 2026 03:53:29 GMT  
		Size: 5.2 MB (5241689 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8c8ab4ac92c5746b614127c6fdf3763391ed2a8b0cb2001ea7901b6ab0fe845`  
		Last Modified: Wed, 16 Dec 2026 03:53:29 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
