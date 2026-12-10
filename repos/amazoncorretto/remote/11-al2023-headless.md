## `amazoncorretto:11-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:ebba13000aed82c58fceb92c30e8dfb70e7c8c0fe7425ffe3c4b116b46a2de69
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3d0d8c6d37e7b5b8d6f243588034ac3f0e32810e579b3a2f3041e7deb8291fa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.7 MB (130715704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2415082c0ba7f154fc237fdfb7245fa59307fbca8b8d7a145082ea30a71b0775`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:27 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:27 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:27 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:27 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c90b7b0e01a824f156ae971daeac2e17d548bff41227a90878a4d289a03af330`  
		Last Modified: Wed, 09 Dec 2026 22:10:43 GMT  
		Size: 76.1 MB (76092160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a0697d5e870a19af5f3c01b170f756ebb4b8cd88d204669e20591c204fe2fe5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4395542bddbaa84c43a94273c8172d551b52d6786f335de108f8e0fa23bfab60`

```dockerfile
```

-	Layers:
	-	`sha256:f6d5bf62e8a6e4756edcee77710f63c60bbbca2be957852d83be34c2e7a33074`  
		Last Modified: Wed, 09 Dec 2026 22:10:41 GMT  
		Size: 5.2 MB (5210322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a782d91501a740ce7ee234e9be6454af29af9d12128c0c6d899e10cdae7660b`  
		Last Modified: Wed, 09 Dec 2026 22:10:41 GMT  
		Size: 9.2 KB (9163 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c99781303c092e68913e4f66fb6e3394c532111eb53999d5103350898c414ccd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.8 MB (128833940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19856370cc3cc4c24cfa62761b299c7631f8e8804147fece0b904fe1ce680258`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:10 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:10 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:10 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:10 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e37ec4b9712ebe3d0ce663e6f7973d2bde3039f81b2d144c3e0ed31cb276552d`  
		Last Modified: Wed, 09 Dec 2026 22:10:27 GMT  
		Size: 75.3 MB (75347653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fde81d09c841064a816df28d6e06f6acf9e156799aa3cc84b5e7fb8a5e145a15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5219207 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb7998f2d0b22a2a268136a506b69f68dd2939ba07ec3e92cfa08a3da2bfaf8d`

```dockerfile
```

-	Layers:
	-	`sha256:16d4475a6becb4955a54a78d972650187d202764de4ad548be408b99a84672c4`  
		Last Modified: Wed, 09 Dec 2026 22:10:26 GMT  
		Size: 5.2 MB (5209952 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbff05261a5788b48ddbbcdfb1f36d749f9070de99983bc1d51117d7167939a3`  
		Last Modified: Wed, 09 Dec 2026 22:10:25 GMT  
		Size: 9.3 KB (9255 bytes)  
		MIME: application/vnd.in-toto+json
