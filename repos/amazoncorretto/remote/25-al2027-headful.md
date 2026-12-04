## `amazoncorretto:25-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:08f9a6f366cb38abc8ea693c9f196226ba831f09f79d480a8204863b910e358f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a240a1d193f289bd1cfeb81bef501afbc72fd31c1af1fddc282fa46da6f3ece0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150606696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3657b68dfa280a662756b85f602e69aeea54cf0cf453662a31c4626263539098`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:12:00 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:12:00 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:12:00 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:12:00 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:12:00 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:12:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22b4fec6596d362493948022e57580199fba672fdd4dcd71b5799908a397ebdb`  
		Last Modified: Fri, 04 Dec 2026 01:12:18 GMT  
		Size: 105.0 MB (104962349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c72f8c7cda3df45c4327c29be9a680e4c6bc5f0d0cb770f88986d511bf02f537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73bcc3c50d9f901da4cd684e25b280320dbc2d4e2e6c2f6ca1a04b7cb2e075d0`

```dockerfile
```

-	Layers:
	-	`sha256:12a5663270b51253cef43d714626efa785b829e35bcd15cf3e3ad1a32f234078`  
		Last Modified: Fri, 04 Dec 2026 01:12:16 GMT  
		Size: 3.2 MB (3163508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d13451d7244e1836b9a12cf3447f82bb52b1b125f47d9d30f2e42f327c25751`  
		Last Modified: Fri, 04 Dec 2026 01:12:15 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5ec19de008045281e23d66312075a72c917309f2b9d5c9e97e6030ada8198f0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.9 MB (145876600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aafffefde6b2ec6509898a2213eb473434441d5fd03373f869aefb7ec67b562`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:44 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:44 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:44 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:44 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:44 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29b73b9579a88f8375b352f84e757c90d9cef503643f5be6c596e1a7680ed114`  
		Last Modified: Fri, 04 Dec 2026 01:12:02 GMT  
		Size: 103.2 MB (103230393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:01188ad6abd5bd144fce7d0ac73e8ee624fe86b0168f847fd10040b737f924ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3172050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f44c266e8daba842f3799299e5961bfa92419cc2b0dde2f266d73019b7796f30`

```dockerfile
```

-	Layers:
	-	`sha256:3bf29fbd2c9388578af7a8f81841390b945f68c21e8b3f4a5f6d326b641fc18f`  
		Last Modified: Fri, 04 Dec 2026 01:12:00 GMT  
		Size: 3.2 MB (3162846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be8d3edb30c2b6f4ab856088fbae9f5690550d455a7482ccf553720911d17caf`  
		Last Modified: Fri, 04 Dec 2026 01:12:00 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
