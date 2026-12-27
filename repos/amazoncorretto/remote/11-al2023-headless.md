## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:ace3908ba3f685c6966b80a6fc5b44fa9d68581ee36393c54c26a8941e03884f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:1aa610034a6a1d6e9d23952a15247665914bee5e4f0ac1eb84445ab19c0e3d8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130741674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f37d9eb92fac23ad08a55c2439f141fc575a741412eac4071066100f8a394328`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:00 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:00 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:00 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3910ef79075bb3c0e15df1e8e1124bdff1b78ad934e7c1a3a67dae710c650ae0`  
		Last Modified: Sat, 26 Dec 2026 23:21:42 GMT  
		Size: 76.1 MB (76093521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b3df7194f70062a70a6bd6e43e014389d62d8e52eb82eed91a97f810183e3a3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263533 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae12bddfc581201e9826dafdfdd67e14c3b747a6a121324795a4d335682006a1`

```dockerfile
```

-	Layers:
	-	`sha256:b7c0bf9527bf4a89a1da60ebbe976b41ab8653e3e61edff226c1493927954060`  
		Last Modified: Sat, 26 Dec 2026 23:21:40 GMT  
		Size: 5.3 MB (5254370 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3531b449e61ac514fa0f31d52fdf4bd2b10e42778c15021c89122e71f6ca86b`  
		Last Modified: Sat, 26 Dec 2026 23:21:39 GMT  
		Size: 9.2 KB (9163 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1334ce4c77630eb08c66486565857f2abb31238f6c419ca1faa5b43fcdc7d896
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.9 MB (128858027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7195188202959766ad42550705469a2dba59f344edceaae79bf668241099e4fb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:43 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:27:43 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:27:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:43 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e03837797279eaeed6fc4749fc3c21bd0d71c8e78e9ec2ef55f281a94ff1deed`  
		Last Modified: Sat, 26 Dec 2026 23:28:25 GMT  
		Size: 75.3 MB (75346401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f6d787301821b3dfad3de8c0f8659a658400f5c0981deee4023240a0337ab77e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5263255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a65339b5b3d43b8a61eae4f3b653c5eaf0cb188866123dca6138dd3cfccbe1e`

```dockerfile
```

-	Layers:
	-	`sha256:a13e0f7ce5d47bae97c7f8484402968eed74144fcb550bc1bee5bfc3d3ed1655`  
		Last Modified: Sat, 26 Dec 2026 23:28:24 GMT  
		Size: 5.3 MB (5254000 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:73fd3b0eb09300b51619be78b29ee82a1d85726bf6056eaebc8055eedfa67227`  
		Last Modified: Sat, 26 Dec 2026 23:28:23 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
