## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:0d17a90cbbf5bd13854ff96a5f83efd8c16a949834cebf58310f32e29b0d242f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:34d0765b31a7a93696b91f7f7478dc50dde85ef20c60bffd785625d03c333ac3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.4 MB (158412330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:644060682f39bb8f2819d022f157bcbd6ecab44d4db14f23c6b59a7d31b81e78`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:05 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:12:05 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:12:05 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:05 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:05 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5b9466ac151b8ba68c05336f4632dbf23cedaa911ca30a44936acffb53d0f69`  
		Last Modified: Fri, 04 Dec 2026 01:12:24 GMT  
		Size: 103.8 MB (103846496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:234712db32b50da7bb4728581023e821e7b9e6c9c850481ebc7845e8a6cb0cd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5217948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:413b70628ed1885d56a887bef31b9bdccc7237a9404f5ecfd44a3ec2a5d25b55`

```dockerfile
```

-	Layers:
	-	`sha256:1c636387e270f1abbdfdd47079a3521a7289ec60b8ad65df74b030bcebd23e69`  
		Last Modified: Fri, 04 Dec 2026 01:12:22 GMT  
		Size: 5.2 MB (5208695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0771b4dcc202d445ed2bfcd5a6820e174b5b59df5f42069c433c37770cd101ff`  
		Last Modified: Fri, 04 Dec 2026 01:12:21 GMT  
		Size: 9.3 KB (9253 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:59cfe22941f84d6f36679dc126e7ab149eaa802f2b4544629a2139a884b66ffd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.2 MB (156204793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d1f9196bb5f3ee1748ffd3ce9572f71191b780bc17047225a6c9393e6a431d6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:50 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:50 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:50 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:50 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:50 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f636b8fe566c068898ef93badee0bd7a5026f58388a1773eef976b4e7eb50be7`  
		Last Modified: Fri, 04 Dec 2026 01:12:11 GMT  
		Size: 102.8 MB (102755424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:31c6edfac91d507035f0249664922342b2d4ccd963fac3b194645f0553af1994
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5216854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6022e04cb75f91df3898b1b53c0ed93a93e30bb32706284410160db573279ad`

```dockerfile
```

-	Layers:
	-	`sha256:622989f8618d9a9cd2766caa66c38909c34df93edd35f1a64262f94010680a16`  
		Last Modified: Fri, 04 Dec 2026 01:12:09 GMT  
		Size: 5.2 MB (5207507 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64490b62b491fec7b0f7e4cfa840ab2dbef841ccbf62ac6acf0d64ae15d9e0fe`  
		Last Modified: Fri, 04 Dec 2026 01:12:08 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
