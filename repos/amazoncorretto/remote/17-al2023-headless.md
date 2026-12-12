## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:f7779478df96e345663dfa8adcfc7d98b0ca6d9857134299ac36b55889d2cf16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4ab52ac422216e96a365d1354bc2a5878e2bf41be1e4ad9aca49d18e81d9e36f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.2 MB (137225317 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbe8df86f9658aea8500055340e5df086df2c621a0dddeb4d544381bd200ac01`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:44 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:44 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:44 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:44 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a279364b46159a3adcae5b8b7cac36323ad7a8f0bdfdbef6e2340de3dcc363c8`  
		Last Modified: Sat, 12 Dec 2026 00:10:02 GMT  
		Size: 82.6 MB (82601426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:03cf003a5514270f05782209c2ecf20df91034d749a8a878f38fd9af6bb66b8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5206476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2958521be3f3e87a50302ecb9777463671f2a86f8f2151e5026cebd75652631b`

```dockerfile
```

-	Layers:
	-	`sha256:e18652eb99c7212eaa01c08841edf241dad227323ca7dc27fd435ec89cfe24d8`  
		Last Modified: Sat, 12 Dec 2026 00:09:59 GMT  
		Size: 5.2 MB (5197214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43c25ad353e572bffa8d0a75d3be4baf5f1ca30e1c51ee3bcb673e64582cea8d`  
		Last Modified: Sat, 12 Dec 2026 00:09:59 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:eac2ef3af7270e33e0f67ea55f76b8bf904404b1a5a31a14b181415e8ceb0e37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.5 MB (135537769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:759c63679d6d4605947abfec305f9c9b39afea93cac48e8180e6d6e0c1af9320`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:48 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:48 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f8dabbc41ab2f5ec3c1fe28e74131db8c65ecc8037f117ba402c507bdaea1a7`  
		Last Modified: Sat, 12 Dec 2026 00:11:07 GMT  
		Size: 82.0 MB (82049975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0324a44e424c2f9ac5c7dfe45eeb2e8747474e6ddef6a6cdf05e01cf844ac4ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5205367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfd32f1d5974b93e5c0b81748e8a677fb7a2a733abf290132b22ab006c80c820`

```dockerfile
```

-	Layers:
	-	`sha256:bb43cfce037badcf67bd16fe2e90f19d3c6f6eddbf2391e7cbfd42876d32b8c3`  
		Last Modified: Sat, 12 Dec 2026 00:11:05 GMT  
		Size: 5.2 MB (5196015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df8a263a964b4b8f50933f946f270b31780ac4e8ce18e86e91c69e999d0753da`  
		Last Modified: Sat, 12 Dec 2026 00:11:05 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json
