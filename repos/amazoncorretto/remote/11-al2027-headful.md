## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:81f5f735fb6cd8439a23dc9b07fdf7a82f41b53a6bf3a342f27f4f7bedbcf0b2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:adbde2c9015d10334303207605f7225bddeb0d42c50f20c0923f85dd1dc6704d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122943907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e37c7d6ca1a04e2296919f9f21427770fc7fdaedabb7ad5e93ffe86e92dabe4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:11 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:11 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:11 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:11 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5dd5512698a74ebff28b339ea6af0df575953f14252e2aece8fc9291a49e620`  
		Last Modified: Wed, 09 Dec 2026 22:10:27 GMT  
		Size: 77.2 MB (77176864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b33f10a01cb8346823bb77c3c7479b9b40d1668e39f24dcf8251ab8ce8d13272
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd6f9018d76338607e60efa4d607dc3c2d0231e7eb117e29d3ef88c7b91af7a6`

```dockerfile
```

-	Layers:
	-	`sha256:1b8e030361bd5e97cc302d1c976c4be5ca0d16d78ba00970b743d677e4276b15`  
		Last Modified: Wed, 09 Dec 2026 22:10:25 GMT  
		Size: 3.2 MB (3165675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a36a3041f990bed57c93ac292cafac6188cad5d6346107b9e6dc814057d5df9c`  
		Last Modified: Wed, 09 Dec 2026 22:10:25 GMT  
		Size: 9.0 KB (8984 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8f8ce3f271f21cffe0c32f37976e8b5ed32d818b5ee1dba001f6f234b8865ba7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118632982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38d4c76b2fa2dea2cfca6198faf226aee4f482231c8765a769c78ea75f6fdfbd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:05 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:05 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:05 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:05 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d16e7d7b2daa2827f3faf84c045996ff32bb332444991254ba723025ad0aa962`  
		Last Modified: Wed, 09 Dec 2026 22:10:21 GMT  
		Size: 75.9 MB (75869914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:016d8bbe90ee87e5ba39db3cb90802f3ed2474f7d848223e62488abcd971366c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ca9ec8117df7c4f4793dce011090d69c685c9a6851d54cf1506889f176f4157`

```dockerfile
```

-	Layers:
	-	`sha256:88e0582745308e8746f1dc2de7fc117b6d298641fb0242f207ae374715ae9de2`  
		Last Modified: Wed, 09 Dec 2026 22:10:20 GMT  
		Size: 3.2 MB (3165831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29f24a6978a925a712ba2e2377784570d3f93917be220311dd510ba8eb5af81e`  
		Last Modified: Wed, 09 Dec 2026 22:10:19 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
