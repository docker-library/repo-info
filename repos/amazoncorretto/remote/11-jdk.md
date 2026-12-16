## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:231910f7dacb59152339bc82afede8cf231b6e3b9410a6f99f13162c3bba2748
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e66a498efeab4a761dcb6c21f10bd47a112146f13ae339bf6156c475734bf350
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208163445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97bc963857147c256a2fa876fc573d5988963957277820400152abadc1ade1f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:04 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:04 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:04 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:04 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a37393d7fcbfd5f5f7eddf37bd2c49658be154f6eca0e350a479e482db056f`  
		Last Modified: Sat, 12 Dec 2026 00:09:23 GMT  
		Size: 153.5 MB (153539554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5d2b4620358f1da2cd296ff3fac3b447e73be92f01124137c9b03bad23bacac0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5364764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e18549f2e934235668a4125220be27a91246020f362a1842f07b21c632570352`

```dockerfile
```

-	Layers:
	-	`sha256:14267010af5b43cf04e6207de34078e054450eb1036c4b09e0ab42f6a7c6770e`  
		Last Modified: Sat, 12 Dec 2026 00:09:20 GMT  
		Size: 5.4 MB (5354278 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ef46d70ca40445778cee267a009b377c342ba98ac26e8970443db6766ae1bdd2`  
		Last Modified: Sat, 12 Dec 2026 00:09:20 GMT  
		Size: 10.5 KB (10486 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3d7b51e44511903b70600e896e5ce49970f2a145cde4101f292182ae3d8f133f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205621757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2207a6ebd5bb57a69a457623dfd9236a294c6e9b5d01dffc56f0efc3300530f2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:12 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:12 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:12 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b044a4ccb3d5451d3334acaa30d7902319a95fd82c64285e8cf7908f37d8da`  
		Last Modified: Wed, 16 Dec 2026 03:51:13 GMT  
		Size: 152.1 MB (152133963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:77506f2f498f07da3cba2e67db150b6668a7871ac45befce1f5a58c50af0b017
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d374ffff1c1b3f446af837de55ce1f8bb316f6f432937565c125a39dc957777`

```dockerfile
```

-	Layers:
	-	`sha256:5b6d1b65eba687f864f7a4b75925611394ed31fcf9a6313a02136d16f14fe8d6`  
		Last Modified: Wed, 16 Dec 2026 03:51:10 GMT  
		Size: 5.4 MB (5401746 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3aa88ae471922306db5ab3a3d53732e4c2dd82ab1d80a93cbb3df2830bb2ba4`  
		Last Modified: Wed, 16 Dec 2026 03:51:10 GMT  
		Size: 10.6 KB (10613 bytes)  
		MIME: application/vnd.in-toto+json
