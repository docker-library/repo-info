## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:edfcf7b5f64bf1635d27a5d9de8b6c71389f7cbbe46ba2403885aee9609cad82
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:59e4092029faf32dd7ce855c7e9b6d72a387401a9c644c025413315dce4a713c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136396636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f51908d293893066ab1882a5d072b852c48e930769eabca057a823c557b4a575`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:42 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:42 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:42 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405e106bee0c5f39aaa609d1956f21909427a00afb9edfcb7b4ceca26ed7b6bd`  
		Last Modified: Wed, 09 Dec 2026 22:11:59 GMT  
		Size: 90.6 MB (90629593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1e3c1f76defd1e5c28a5451ff66c1d061ef47417d0c7370ab70b5bb8634e7fff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3163324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22a1b54a60ed743cd65649d46b30b4154bd8582863d579befbe27826f4d41485`

```dockerfile
```

-	Layers:
	-	`sha256:a02214a0e04c5696219ee7657054fdd237588833ef8efa8d0f32fcc48f69ebce`  
		Last Modified: Wed, 09 Dec 2026 22:11:57 GMT  
		Size: 3.2 MB (3154197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1d5af1c9dcc6245ccf15c3af9a79953847c207df09f643f03b2107f75cff0d1e`  
		Last Modified: Wed, 09 Dec 2026 22:11:57 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:77ea01227b2ec59e779978d040803fffbb56712fddcaeb572b423085f53fba7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.9 MB (131930462 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8a65fa21cde8e27cc5ed8610e79ece5140a11897e409c4e5fc3b23a882cfeb7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:29 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:29 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:29 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:29 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:29 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef3dff2a4ef8c66ae23eefdfc4746ace54e74440786aea7e75dfd749703c5a8e`  
		Last Modified: Wed, 09 Dec 2026 22:11:46 GMT  
		Size: 89.2 MB (89167394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:41b0101029bde2c110f629b9f95757a96ad4e8ff84902d6156bd48a309092bd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9640e30ec2897e047d3e039166b15322cc9aa5bb82479ab21baba43d4c52671a`

```dockerfile
```

-	Layers:
	-	`sha256:c3348e0ba676014943d94c5f1aadddfcc373f6a2fa677e9fb68eade98155ca37`  
		Last Modified: Wed, 09 Dec 2026 22:11:44 GMT  
		Size: 3.2 MB (3153526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26b2b079a0f64edd8a991c42e1107fbba7000f705d93d95036835ffb94aba409`  
		Last Modified: Wed, 09 Dec 2026 22:11:44 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
