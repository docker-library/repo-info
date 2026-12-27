## `amazoncorretto:11-jdk`

```console
$ docker pull amazoncorretto@sha256:15bd37532c3e595863eb07abfce895e6788de8148e4a7b48b59c0c9c48b6503f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:853c76aa01c106dd7cf4090fb25b17f9fcca1bc8d8a42a9904b62fdce7efd947
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.2 MB (208188576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be19b7f7232063cac79a07f541b1ed92888b62c8bce51bf7bad085933d0dbda1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:58 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:20:58 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:20:58 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:58 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5fbf7f369ab714a6253824326b92798bff48d1987777e0fa07747e4dcb4cb24`  
		Last Modified: Sat, 26 Dec 2026 23:21:40 GMT  
		Size: 153.5 MB (153540423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e1090e24386db50e632443e61d2ff362336c34a0fd0bec08643f2c789f3efdd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97f9ae2dac7961f4ee9cff5ccf39355445e42274b9b63235eddddc8a5c3d7ec7`

```dockerfile
```

-	Layers:
	-	`sha256:a09c1e0e95a001bf6edcb6edcf289e54e5ea129b7b7d54af1a0db043dd907596`  
		Last Modified: Sat, 26 Dec 2026 23:21:37 GMT  
		Size: 5.4 MB (5401938 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:afcabe9aa4db9361a93a745c912dc1697cc0ccfe5563bc9c0cce71b00d6917a0`  
		Last Modified: Sat, 26 Dec 2026 23:21:37 GMT  
		Size: 10.5 KB (10485 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3b193b73a6b84c993bc2a6ddbffd6898c9ddb3d888ddb2b17e31027cd35c3fd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **205.6 MB (205644637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0556505841a6284c349364d86603cd01111e834d3cce74a4e4afaadff9571cea`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:42 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:42 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:42 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:42 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55608c3a3f1fc761a72d3eabdd5ad6c969b3a3dbeca5a41bd6f64562656e84d2`  
		Last Modified: Sat, 26 Dec 2026 23:28:29 GMT  
		Size: 152.1 MB (152133011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2a87388ce379a5eac9b9e20425b37c9e6bd70202995bfbd301c4b8c0e6f7f657
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5412362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a60f52140d5c48bd055c8df41e837a0a78d976274adfe484bc2d69d63781966`

```dockerfile
```

-	Layers:
	-	`sha256:6cd5fa3b6785ff76c65fc95d2251631c6059ccba1a6d04d4984928af4281d611`  
		Last Modified: Sat, 26 Dec 2026 23:28:25 GMT  
		Size: 5.4 MB (5401748 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:471434202772f47f08d468cfb1af299b046d8e813340956a9c5350dda94e92a7`  
		Last Modified: Sat, 26 Dec 2026 23:28:25 GMT  
		Size: 10.6 KB (10614 bytes)  
		MIME: application/vnd.in-toto+json
