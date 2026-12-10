## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:2c8e4361413bad43179e7c236efd8a062b9ccf649c6a6688166224bd12100331
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c7fb5ac7941b5a50870fcba8e494a5b0b25e57db9d1194c2c0e362304fc055b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150724195 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7890c49f93fa5d486dd98ab1f36b747370d9e4e9816c75cf21248067c38eb390`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:13 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:13 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:13 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:13 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:13 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d468553986f9fce3958a343429a20ea224c1ff032f5c41df2872d9a5e5e7fcea`  
		Last Modified: Wed, 09 Dec 2026 22:12:32 GMT  
		Size: 105.0 MB (104957152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c625f154d0602521fe1beaad7fff338890183baaa2a231308945f1ae70443d39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3173260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da81ff4ab64895da68c2736d115fd18166e8191bbd4dff80aa335f7d2395de69`

```dockerfile
```

-	Layers:
	-	`sha256:62e04799173c5ed8891e4687f32492f67a21c03161a33cb0a09f90351ef11688`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 3.2 MB (3164136 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ea22c4d838267999f1799f4ed502cd500ebc226e46cb39cc3ddb1b8f35f1e9e2`  
		Last Modified: Wed, 09 Dec 2026 22:12:30 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a80afad9492dfa431e7c805263c8c59dd59e2486f63912ff61bf9353a2ec4e2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.0 MB (145993235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94bea494100a6ab21c9a3adb27b2a26fdac68aff54a7bb3c4a3c6fc32b3f9937`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:00 GMT
ARG version=25.0.5.1.2-1
# Wed, 09 Dec 2026 22:12:00 GMT
ARG resource_version=25.0.5.1.2
# Wed, 09 Dec 2026 22:12:00 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:00 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:00 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b95bd6981717c8e9dc3b01ca058818b08e650dc3b005b9142aa23b9bc3cc8d7c`  
		Last Modified: Wed, 09 Dec 2026 22:12:20 GMT  
		Size: 103.2 MB (103230167 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:20a51f5548e7ea3404284b4d34f1a4b62eb7d2ba7d284821455277c3722b220b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04c9a976697801f7f7d4d0d456b80345098151efb2954cc137c052b1728c7578`

```dockerfile
```

-	Layers:
	-	`sha256:c75c8b47f27b35a0877ea44e9b717fde89ec509dea6a0b9bb6e5c450d33f27de`  
		Last Modified: Wed, 09 Dec 2026 22:12:17 GMT  
		Size: 3.2 MB (3163474 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b10a7f7bd944e0e0a7262ddc31f4a4f2a009c90e3e9380c94a495ab26ad3666`  
		Last Modified: Wed, 09 Dec 2026 22:12:17 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
