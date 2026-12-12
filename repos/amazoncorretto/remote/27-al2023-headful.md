## `amazoncorretto:27-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:4c381ae762a3f6d0d69efe03b0f7d511377da37c5070654fed5da96740c1bfe5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0deef32bc44e3983c5dd68b86ee467f4c8ecf3dcd3a270edc9a71639df564a59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **160.6 MB (160587003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a25a2ed8b61407efc330c780d73927ce477eee0aac538ecfaf5529b9b573bfe`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:16 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:11:16 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:11:16 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:16 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:16 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:16 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7a7f68d17aef3f7016aa6731cc846a8399e83e129df9b23cd6dc3cb169dae65`  
		Last Modified: Sat, 12 Dec 2026 00:11:37 GMT  
		Size: 106.0 MB (105963112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c724f30395bed7f032562349b3604871722777b1f98f1f77348a0f6fed27ec46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5240355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312ff2a65aff22aac56894b41bf6e2b21582be14866b8e046cffb2632ffb74a`

```dockerfile
```

-	Layers:
	-	`sha256:735f6243d202c1e3734287ac77e51ce0a5496cf2658db5dc6730aa0f7c43c6d9`  
		Last Modified: Sat, 12 Dec 2026 00:11:34 GMT  
		Size: 5.2 MB (5230931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40c716426c60c334964d032a2c90baa6fc218b2ba17c05eaec6d6f31a42bf233`  
		Last Modified: Sat, 12 Dec 2026 00:11:34 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:010807db848f858dcc7eda68e082e5dd4c08347ac7e4bbd92366cda159bf5986
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158523420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9eadd648ef3ecf9f08ff35c42b6becf6c10c6076297f25fbb4a886bd71aa236c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:12:25 GMT
ARG version=27.0.1.1.4-1
# Sat, 12 Dec 2026 00:12:25 GMT
ARG resource_version=27.0.1.1.4
# Sat, 12 Dec 2026 00:12:25 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:12:25 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:12:25 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:12:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aff569949ee6ea5c577cd8061785418ff3055809527549df3bdda2a53e932b0`  
		Last Modified: Sat, 12 Dec 2026 00:12:46 GMT  
		Size: 105.0 MB (105035626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fcdd061f5f10caf83d6d1d04b28d3d3fda0754a62951d7d30894a96adc0f6aeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5239258 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bca810f79106f6dde0f243ff365e7c80ad5aaa0ea4b6d1a145b6278b609fae0d`

```dockerfile
```

-	Layers:
	-	`sha256:a7753ef9c15a437529ea97342ee12ab7583c820d4ff469d34909629a820e71b4`  
		Last Modified: Sat, 12 Dec 2026 00:12:43 GMT  
		Size: 5.2 MB (5229742 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:571a93f90c62d714c5c91f929460b71708a40f7abc5850c9d9470a321a963625`  
		Last Modified: Sat, 12 Dec 2026 00:12:43 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
