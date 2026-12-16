## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:79a12adb242b5858de159068940f0d6b9f2d49c98a537990ddeb190aaf9a59f8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ae7edc52f89cb37dd05f3b4b75eed3c26d58c9d63aca3f8f16090eddb89bd426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.4 MB (154419629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7d608b6e083bb687290bb29c212de2762f945e18243745450155f466dedd927`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:21:56 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:21:56 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:21:56 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:21:56 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:21:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69a7b7590147b91ba78bd7db5e21872364a84d7b69b4c1c50e62e7638a97f6f7`  
		Last Modified: Wed, 16 Dec 2026 03:22:43 GMT  
		Size: 91.5 MB (91479960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b1c3c3836f0620d38a56891d10ed4a9fca4e3d1854072bdc25651e39bde3c8f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5980965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2dcf14e2de917d6425b2710b2850c936c6824a34fdb127a124fa1a244510024`

```dockerfile
```

-	Layers:
	-	`sha256:d65e2dac67f38bc8346cddd159e0ef4d921c53e716dc39b377664dcdeec1c141`  
		Last Modified: Wed, 16 Dec 2026 03:22:41 GMT  
		Size: 6.0 MB (5971486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d44f73867aab5fa33bff3f6e4a53479a601d469d1caea3c59692d215560e8b1c`  
		Last Modified: Wed, 16 Dec 2026 03:22:41 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f5971e0181dc062a643d7fa2ad01d865fdab1bc62bd5310b3a6f1d8b3facb244
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146908119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:659e5be95fbfe706c0732f19f2ffb211bd6791def8cf07e3ac36337ae3a1b772`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:43 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:43 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:43 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:51:43 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:423c8ee9591f38e69eedcbcded6458b8127df05c5f748b1ae52662e2e3c23207`  
		Last Modified: Wed, 16 Dec 2026 03:52:30 GMT  
		Size: 82.1 MB (82108658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:220961d0db6a4c8394a13fbcc49c938570f7d59a4a20ee6653570d23ed8042cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5711277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3abf06c252febe202309485d5b8d113dccb638b8a90660e44c081a27b142a3a5`

```dockerfile
```

-	Layers:
	-	`sha256:5067a688b9d90d311fdaf85c9d8ed677b870e7ff489b541844cd024e7b01b0c4`  
		Last Modified: Wed, 16 Dec 2026 03:52:28 GMT  
		Size: 5.7 MB (5701718 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49500c307bad112a08fa58e7720b385899c25559e5394c54233800f9edb0dc3a`  
		Last Modified: Wed, 16 Dec 2026 03:52:28 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
