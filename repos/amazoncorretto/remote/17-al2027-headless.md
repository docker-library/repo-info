## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:ada3386a6d2e0e7b63aa2b5c980b8868e376d951ec0d88a2bc3fd1486f6fcf9c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:bf46d7db1c9c82d893aa83c69a84e0126969aab6547d48d0e08c3d3466bf6aa9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127228430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93a7e64235a57843c29994782935a069103657074d2077b1881f93c67df1136f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:58 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:58 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:910e27a099925bd735d22e234920cd5af931037e2027d0f77ca3659db43ac659`  
		Last Modified: Wed, 09 Dec 2026 22:11:14 GMT  
		Size: 81.5 MB (81461387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:82810b1295b257986935be3eb0e6fa8eb7d5195803ac97e2d45ce85baa99ffe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2955513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b73109f53dc883e0520bf0987ad7f250059551364e7232334d1383e8c6795b59`

```dockerfile
```

-	Layers:
	-	`sha256:65be464bd7620147c57d5776d2874d4142631ac5b34e0efacabf65549805c72a`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 2.9 MB (2946557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db514886ba806d00c16648860ebf611c19e86b6143f680f0e56ab6093f99c8e9`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1dd3db3f827e15802395c6d16b9c7dfc45955ed862df3d04dda5ace969a1e98f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.2 MB (123152490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:571ee1e8e716fef741072c4d006461c7a76092cb4e1dfc46041f003b7081b23c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:35 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:35 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:35 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:35 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f8d7c9f47f58bda5f5e0cd72eda1f45a4ed66556cb703c0112e6fc9207e237`  
		Last Modified: Wed, 09 Dec 2026 22:11:05 GMT  
		Size: 80.4 MB (80389422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:26ec966651418025eef185448a473b370add19e6a26ac7cb80788e7066f3e8d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35d2f771be75d8f8b1448d69ccafe59b90ddcfbfebaf833d9ca2c5a59e84c436`

```dockerfile
```

-	Layers:
	-	`sha256:e9ebe8d4fd2520de8c024ce55570d15c7bd065c320100431068ec6a7f9dee6a6`  
		Last Modified: Wed, 09 Dec 2026 22:10:56 GMT  
		Size: 2.9 MB (2945881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2dc229623d2366f93503f20a9ca1cb612b2cd4e58fe9c48dcb53b5e157918799`  
		Last Modified: Wed, 09 Dec 2026 22:10:52 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
