## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:cd749929abe2abea8e66b69b78caa16d11294a4289aa2432bb1d5cf7c5fbbe9b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f5151cfe44b36eb6ad2df9a637c0777d0ea30f524c50904a869f5e332ec96869
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.8 MB (172775759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a70b26243594b5b26de54b301c5ea7ca01e7c8ae76c14cda966de4ef4a59c1f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:29 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:29 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:29 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7621e2dc03606ae2ed6ccccf783f44d4f652b65ff8c189dd72dea6d52240ba`  
		Last Modified: Sat, 26 Dec 2026 23:21:09 GMT  
		Size: 118.1 MB (118127606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6b3a6a8661b79f22cbe747df63f1032bbd18f3e6529bee43c34b848ce9e2ea72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1af1e0b258ce96d1119d249acdca963aeeaaed5e14e9fa0ee9a3417eb9fe8b45`

```dockerfile
```

-	Layers:
	-	`sha256:61e51860a54bf8e8c523847347d03d6f8bc2d93e3dbe952a65f89517a5e468b4`  
		Last Modified: Sat, 26 Dec 2026 23:21:07 GMT  
		Size: 5.8 MB (5771338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01c67d774c54b26a5e400402e7fabd1e91feeb94dd09b9e29620ae972d83b3a1`  
		Last Modified: Sat, 26 Dec 2026 23:21:06 GMT  
		Size: 10.9 KB (10901 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:90937df2bde7e71bce4631ee9a419667b8ca7c0568ffd4bbeed18455729b88c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171524847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e082e0d8b5b6555b3a5aa751674069109b2261c9bbd0a03dece203c75d98efa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:02 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:27:02 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:02 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53a73b3445eef2d8efa437ef0549995db111afdc7f579f50dcfacef45d00be3e`  
		Last Modified: Sat, 26 Dec 2026 23:27:47 GMT  
		Size: 118.0 MB (118013221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7a8fdd169d5a1c748997796cd261a00913525e7867deba79cdfe38bbd8cf9ca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e55af9055dbb3b30508fbf13ebfe85e53ee87946bfb30e2329eff6fd92ca245b`

```dockerfile
```

-	Layers:
	-	`sha256:03aa6570727e0c556222f638cf55b6eec76e7ac5942a8a008489877bc238993b`  
		Last Modified: Sat, 26 Dec 2026 23:27:44 GMT  
		Size: 5.8 MB (5771640 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5f52f8a0301adea27fe6f3ff48740a823682f33022fb066614e15890a1081fe`  
		Last Modified: Sat, 26 Dec 2026 23:27:43 GMT  
		Size: 11.0 KB (11041 bytes)  
		MIME: application/vnd.in-toto+json
