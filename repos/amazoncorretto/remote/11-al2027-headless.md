## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:bda8aefc217e6814c438440325dc800e83c694547984d0f4bbaa389038e0e529
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:331a0e86a738630266a6166cada39a775619ccb67c81a76023122f525843a569
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120757653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef95146cce1948a3c6313ab5cb8e21a1dd86f93f4ca54744022fe4bfc59d632c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:59 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:59 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:09 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:09 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:09 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:09 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8b3ed307b79e0a05c0a30ca04bbdbc820d48adacea830f2f594b5e487af2d0e8`  
		Last Modified: Tue, 08 Dec 2026 13:16:01 GMT  
		Size: 45.8 MB (45767043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:611e4573112a88fc5f0085046c58833c87a56037d697726031bb2123a6d13b3b`  
		Last Modified: Wed, 09 Dec 2026 22:10:24 GMT  
		Size: 75.0 MB (74990610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c39c246d8cccda0d2e3279518a5bcb3c0ff5ef82aa9a8a209b955e703052d6cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968522 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bf3e3f850dcbbea5b60892438dff028fd7b57060244add855df2cc38612d142`

```dockerfile
```

-	Layers:
	-	`sha256:724dbbe733fe30ac662b8e51738d6e8d09d68a88b64ec72321f39134f1359ba6`  
		Last Modified: Wed, 09 Dec 2026 22:10:22 GMT  
		Size: 3.0 MB (2959665 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb6f7cf4fde7d638ca1d1577401e25e7efb5a37bacbdf8301d44cb760f31509d`  
		Last Modified: Wed, 09 Dec 2026 22:10:22 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:74ebac3bc842d060671e6603b337c699dfd4d5da4e28bf51c815b8377c4b3cbf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116479084 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db4d846d3bb90750f6f3e9fca5d0037789fd4005050cf44c9bd9b107da9d7bc3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:56 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:56 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:00 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:00 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:00 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:00 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:747cd9aefb981b3d41820377b44fc0d61a953ac40f474ecc13482a4fc22e8102`  
		Last Modified: Wed, 09 Dec 2026 21:49:08 GMT  
		Size: 42.8 MB (42763068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b33519a98b9a9fdb593ba023126ba5c2750af396cb42e23a4042eadf351e9ec`  
		Last Modified: Wed, 09 Dec 2026 22:10:16 GMT  
		Size: 73.7 MB (73716016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5e22513f9fc134cde94fb4fc222da8b3298175377bf3b6d6490a2ebe15f1022a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8ab57355efd0a5ce71ff1175e50fa1b68f0487a613586ffeaee28699138f5bf`

```dockerfile
```

-	Layers:
	-	`sha256:962dd115a7b06795044c23c541a5d51c0b1be3d324e88ca002cfe47a6b01966d`  
		Last Modified: Wed, 09 Dec 2026 22:10:14 GMT  
		Size: 3.0 MB (2959818 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:091938e76a4e0f05c90eb35d9f08788a7087c141456b1e3d12116653de87534d`  
		Last Modified: Wed, 09 Dec 2026 22:10:13 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
