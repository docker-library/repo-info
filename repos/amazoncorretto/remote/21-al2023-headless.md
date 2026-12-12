## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:6fc09d2a4cb2fa2471a3b5b07611b962d09ce9e3ae662193c89cd53a244f02a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:04ea952149f7d68720096096fa4100300b07de5d0e45f6cd05e74fda3e810dc9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.1 MB (144134302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7c3fa9912283b544266c1074c9916cff36600cf34322079650ffd428feaafe9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:24 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:24 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:24 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:24 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:24 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcebce08314e04b855baa1d4a7f6337b64ad0f62c306a053545b9b28bbefa892`  
		Last Modified: Sat, 12 Dec 2026 00:10:42 GMT  
		Size: 89.5 MB (89510411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:29cf16c0a053e97fcc95f06fe02e810bd2b898eead21c1aaaae8308465c144bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5208102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d18391b634ae5e39df54d453c288654f7404a84e21a27ad964c14de1000c987c`

```dockerfile
```

-	Layers:
	-	`sha256:881af5943b2c105c74a59da1127fc01e4b39d9a5988df1deeaf83c80345e5a2e`  
		Last Modified: Sat, 12 Dec 2026 00:10:40 GMT  
		Size: 5.2 MB (5198840 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c624c27695919de968743842d288829c0c7af3eed76b4dec630ccc97ff035b19`  
		Last Modified: Sat, 12 Dec 2026 00:10:39 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f58acd0462eeea1fa5eebf46e0ec8f8f0dcabc105f74805891f12ca21115650f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.1 MB (142131134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb273e506005bfd10031b177fe076daa47907dc51656acacc994d6a20f3bb8e1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fcd384ad0f8c90924f3ced986a591679bd174ce051f7ff0fa2b6dbfbfece933`  
		Last Modified: Sat, 12 Dec 2026 00:11:45 GMT  
		Size: 88.6 MB (88643340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6199a4e4e01c0a5a69113ec5648e3f3aeb4f4700f4478c0736313dd82fb2da58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80ff3a314679dbc9a0fe5cad607a396548f63f7b23ac2dbbead177c6404a5503`

```dockerfile
```

-	Layers:
	-	`sha256:920ecf80a741ef5e3ecb65f14e27a29e1a9050f5b58cd400c46fb6305e5c5f07`  
		Last Modified: Sat, 12 Dec 2026 00:11:43 GMT  
		Size: 5.2 MB (5197643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9950ec7f89e73900364d45771719160320b16b63ddfa97952c16e1e1eddda897`  
		Last Modified: Sat, 12 Dec 2026 00:11:43 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
