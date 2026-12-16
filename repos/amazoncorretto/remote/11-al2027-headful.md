## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:09ac7539195d5829f549295d7af7ca10b344dbfc4e8f7c5e51288d130bb6b384
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:dd1ad6e5be912ec4400de5a9b8e4d7884b39c956cba99fe6a24df4dff265b4f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122942129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3201f766f132b5f188f1f028e8d319c45c01985d4b5df74e63dccbab09926ed7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:26 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:20:26 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:20:26 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:26 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:884360338249d0cd2c511f07c9f296d9d1254b17bf5a6c6c5774fe2dd43fea6a`  
		Last Modified: Wed, 16 Dec 2026 03:22:02 GMT  
		Size: 77.2 MB (77177264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7fad57c966da50f8df39078699c81b2f701915337cd363991203374919850160
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3205796 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a979ec2b8afa64f185078f43c999a2ca04e45c01ad2706d3d1bbf6184004ea05`

```dockerfile
```

-	Layers:
	-	`sha256:40fbca7498e698400659eeef0d8f696190433c95539aa626fad97093ac23b089`  
		Last Modified: Wed, 16 Dec 2026 03:21:59 GMT  
		Size: 3.2 MB (3196811 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54afeadb00a5565bfa5ce92c1e9153a1d1453fc787cac924cbe56df10a32a077`  
		Last Modified: Wed, 16 Dec 2026 03:21:59 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e76baf0b161596af0d5a60230394aed428ba3d8f099df3e607954eeca837a818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118616652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bbd56346aa74ffee2546eb9c382ab649570e505620d17849e645acf6e9c29c0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:56 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:24 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:24 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:24 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:50:24 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd210017bebc515926b39a271789bf93e42ae68af8b5ab1c5df1522780bace23`  
		Last Modified: Wed, 16 Dec 2026 03:51:07 GMT  
		Size: 75.9 MB (75870148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a26d15000d911d8eaa48a4c14ac164d335af153b6f7d063034f4ccf212e9cc07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3206032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d4a13b779ab0ae49869313cb185578155fb1ef3333fbc8789eb40fa523bae05`

```dockerfile
```

-	Layers:
	-	`sha256:9dfd97876480a5e5a72f4bc88c6a467af7729d6d689297faf2caa75e2c8c4985`  
		Last Modified: Wed, 16 Dec 2026 03:51:06 GMT  
		Size: 3.2 MB (3196967 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ddd008757bcf55368436c441278265aec9c945fa5264a962b0d7cc02bc5be19`  
		Last Modified: Wed, 16 Dec 2026 03:51:05 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
