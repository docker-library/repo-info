## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:461a67b6f4f07320b1241751b26896488e72bb75092375a69e1b2afb53081820
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b5a11f373c84ab354a404630fca2a5e44af1aa43955026a6a579dbd8aa8f3937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.2 MB (159222596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a21090024a37f242fb32a7f7dec5e4b7e8f8c10ad3a3ccef86b1e4f0fb0abdf7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:08 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:24:08 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:24:08 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:08 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:08 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5427ed9b743b316d202c3a42c56a7fc6edc91eec810b72ea3fb47d02abe5e747`  
		Last Modified: Sat, 26 Dec 2026 23:24:49 GMT  
		Size: 104.6 MB (104574443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:48fb4344ead305b35282f07d4f0d31cdcc5c8915ab755b35282e945a0f789467
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5289430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87f58fb689574f3a862af6ea7b27896dbd614c1f81b29bb9b669b95b08931912`

```dockerfile
```

-	Layers:
	-	`sha256:8f4f8742875f5383126d0ec06691cbca4404c573a91ccdc4eb670b19b67b944a`  
		Last Modified: Sat, 26 Dec 2026 23:24:47 GMT  
		Size: 5.3 MB (5280006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2d5605f858c1c4e9e47b557f41d497b86769fc190decc088ac71b6e5b97f05b`  
		Last Modified: Sat, 26 Dec 2026 23:24:46 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:cb0476092564b96be9ceed94b0ccea08dde68c214405391a64318caf904eaad6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (157016645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f914a69499cca216e257e05c359f8373702dec3093decae76ac321f0c7ecc06b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:47 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:47 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:47 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:47 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:47 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4117fd98c18c96aa097ba659eb9361ed3a7cad2babb03aebb02362551a21b1`  
		Last Modified: Sat, 26 Dec 2026 23:31:33 GMT  
		Size: 103.5 MB (103505019 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1cb7bc193cf43268581eaf7a13d2395e63bcc61bf848c0fcbb7685897557fff3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5288337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17dc49ce6624b6f29ee26e4cc4e5005d89f9ea27b0523487bb2502c493aa0c0b`

```dockerfile
```

-	Layers:
	-	`sha256:93dc30d530d4f94098334fec624cb076396c173c9e7f4035e6219690c5f2938a`  
		Last Modified: Sat, 26 Dec 2026 23:31:31 GMT  
		Size: 5.3 MB (5278821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddf6e15d9f51a0d41ad8b99563d4e91603560e67b769b915442bdb01b59e9e00`  
		Last Modified: Sat, 26 Dec 2026 23:31:31 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
