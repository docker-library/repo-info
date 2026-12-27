## `amazoncorretto:27-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:9cab73010676778543736e278fa4949d61023d79c6e3944d94c241d661493d32
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:910940ceaceb2bea3f3513efc66a041bffed747a6ed3c42b2673a348627ac201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.9 MB (159887497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d36f2a70dcf05e90d1239d86db23ebffa007624e21e996ad88b5aea414ffee4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:32 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:24:32 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:24:32 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:32 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:32 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d508202802b49a047b087ba5f365ba60e460b7bfb4607b5e572c780488f7af`  
		Last Modified: Sat, 26 Dec 2026 23:25:11 GMT  
		Size: 105.2 MB (105239344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ae668c1d486dd924c3f2902251b24dce4d542ad462105d5fa1ead3b65782f39f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5258807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc92b44dca0b3227566bedc5128300dea9699a63cc15de1dab4a0be360ec4d15`

```dockerfile
```

-	Layers:
	-	`sha256:23dbd1f661d8cabe6f0a8b7ef6dda6423e7980b9ac2a697819d58f32015e4c50`  
		Last Modified: Sat, 26 Dec 2026 23:25:09 GMT  
		Size: 5.2 MB (5249552 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1773d4cc81608fe630e043df7e448ca1931932bf44cd55377ee4777e46292a6a`  
		Last Modified: Sat, 26 Dec 2026 23:25:09 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7497aa6363d56d31c47b85938f1952fc5796632f19b7ef69609bfe7b8e41f288
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.8 MB (157806325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91bc9629c3ce52e212677ffbc6b8bd55266b483ab0a82fe9e7baf2e8bbf23054`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:38 GMT
ARG version=27.0.1.1.4-1
# Sat, 26 Dec 2026 23:31:38 GMT
ARG resource_version=27.0.1.1.4
# Sat, 26 Dec 2026 23:31:38 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:38 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:38 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7236d898c031f460b2d0b97463367c3c42736920a179ba536befb40f9fb36cbe`  
		Last Modified: Sat, 26 Dec 2026 23:32:25 GMT  
		Size: 104.3 MB (104294699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3b61bd2571930fba8d2de2f5a148f79fc4245b7fbba3d5a67b8960b645860f55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5257707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a74cc91b021cfd35ab592812ce5562d8c638cc3ac7ed5b09696da6323db7dec1`

```dockerfile
```

-	Layers:
	-	`sha256:8f10efb27f1697bcc7120cfd228b990d44227f13b6262af7728989e84cea252e`  
		Last Modified: Sat, 26 Dec 2026 23:32:23 GMT  
		Size: 5.2 MB (5248360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:398e1b72f6ea1b63cf95df0b6a271c16786e51b24564e966502fc701722330c5`  
		Last Modified: Sat, 26 Dec 2026 23:32:23 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
