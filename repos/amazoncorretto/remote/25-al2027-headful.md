## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:b48b9ee375d17eebc400e5ad870a33417f7a0eaa26f48e2465585af4582cd447
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:059e387b505fadad6919ef4f87ba76d79be671ff1d82f49dea1b269096aedb4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150606759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a302e6cc9a9263232a4c25d78e47ab30a0797ac5d572bcc3cf8395f1e77f7798`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:37 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:37 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:37 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:37 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:37 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b74fae430f6276c13bc1bcfb3fed016fea504e033677c3fa464ac914de0531de`  
		Last Modified: Fri, 04 Dec 2026 03:11:54 GMT  
		Size: 105.0 MB (104962412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1b591c012f56d6e959157309c956e223fe43fcfa5c658cef209ad6e61a2da090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d2f020d3cf63ed020e62a59509718cbc9ab8e346a5e8b933c08fd350daec4d0`

```dockerfile
```

-	Layers:
	-	`sha256:314d806214b4ff8006eb0794d7c75f3b0a45f29cf22b32658bd4ff5fad47ecb2`  
		Last Modified: Fri, 04 Dec 2026 03:11:52 GMT  
		Size: 3.2 MB (3163508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de811bbcf77a358eccefc0d5a05a5bdc70ab6e97ef6b89b868195ef5a73c5ca9`  
		Last Modified: Fri, 04 Dec 2026 03:11:52 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:57013560212431170af3fa1c02da3fb99267b49eab7aa73403f7ab5d46e194b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.9 MB (145876524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a71979eccc65d5093a6e5e33596c0c6e33e527723f827d2cab534c9b584eecd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:44 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:44 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:44 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:44 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:44 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1014de099bf159203e38c772ab381f623680dea70ed9bd3daaa9c0e6c18eae43`  
		Last Modified: Fri, 04 Dec 2026 03:12:03 GMT  
		Size: 103.2 MB (103230317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b747e5cd7058ee64006f59dc4ece4795314ff3bc130b5874ddda1abbb0e09e75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13f3d6c9697ab371b63848f888c0ebe6ea8901ba155f3ebbbf583bdca949f2f8`

```dockerfile
```

-	Layers:
	-	`sha256:771aa50769ea946986f420ad1fa5683e41e47a12fe4d89b1beb8a8362a18c44d`  
		Last Modified: Fri, 04 Dec 2026 03:12:01 GMT  
		Size: 3.2 MB (3162846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67852a9d2237433f0ec39f5636e22fd63905653de8ccfed60113ccb438f3ce71`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
