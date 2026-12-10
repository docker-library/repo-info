## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:32cc2b6ebc750fac93c69d6f8d45f4e85c00bf93d97b2bee04936c69560ab287
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0bd6f142d788af873b791607a99a3a3c187eea53cd56147954c505e6550d519d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131414170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c4f445f703471772404f2c5bf92878d1c38e486c2b09a77e392117b095e9df2`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:31 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:31 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:31 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:31 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee557637de2c0debb4cbad05931d9b805f340a39c2d89eee8a793ec17d81d4a`  
		Last Modified: Wed, 09 Dec 2026 22:10:48 GMT  
		Size: 76.8 MB (76790626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e671f62a391fc59bbe4c0572fd91e956f8c505a6a2f37d18f5658cd07a3b768b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5245032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bb36cdf15253491d54d0566d0beaecf887bd41a0732097318d73cc142edccc6`

```dockerfile
```

-	Layers:
	-	`sha256:7674c8eebed6082a83b98e5e92f475aa8f12747b829003f77c729fc41bb85717`  
		Last Modified: Wed, 09 Dec 2026 22:10:46 GMT  
		Size: 5.2 MB (5235747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cd793e206f47cf82ac856d92202686f6832366c0eca1211aca10b8a08781dcc`  
		Last Modified: Wed, 09 Dec 2026 22:10:46 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b185da4188773a63003dc9b26d24f19bb6a7981604d359de082613026c404f10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129555053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d316f0ff96970e8c6c324022290f3ba904aba11865d207562c1e632312421f7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:24 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:24 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:24 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:24 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39c8a48eaf4296c4255969390aaa5864be1fc75f186a744b2339ac0db59ae3ec`  
		Last Modified: Wed, 09 Dec 2026 22:10:42 GMT  
		Size: 76.1 MB (76068766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f4e9da692d5f534831847d6ae31092b47d4664bceab14e6468f684ddd470d069
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5244756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26d603987a09adcc3f02ffb5a1a09916205a9d2ffdced405c97cc19d70daa0d8`

```dockerfile
```

-	Layers:
	-	`sha256:85c5af8c7e00b5e679d74d0281716d61e38956f337da06efa992c6cc761a12a2`  
		Last Modified: Wed, 09 Dec 2026 22:10:40 GMT  
		Size: 5.2 MB (5235380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d65320950a6476a6de058aaaf13fc700f7cfabe75233e46e4275b7eb83521094`  
		Last Modified: Wed, 09 Dec 2026 22:10:40 GMT  
		Size: 9.4 KB (9376 bytes)  
		MIME: application/vnd.in-toto+json
