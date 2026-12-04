## `amazoncorretto:11-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:c4ece7d96234a6066735a97b777d263b823823a845c13270387b65ccee242bd6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e667fa1614bcc2606c32beaf41da7d59f3fefcbe9be4e9c02079058ba6eb8b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.6 MB (120646037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ccba8eca85bf8757be1a2472fa2ffcfc71cf46d6e386a1ec32fafdf441adac3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:21 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:21 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:21 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:21 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee5b34d119745cbf05c3d95b7af93350f023e692f407fa3abf3f1a6d5001a4a6`  
		Last Modified: Fri, 04 Dec 2026 01:10:36 GMT  
		Size: 75.0 MB (75001690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9c0e3b2a1f64defc68d206f5ccdf109dd588e17e3b21374048e69d11576043b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2967894 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1408095a9784b11a9702f38875c3a494affcdcf420f6b93ff1c2b0e528c99f2`

```dockerfile
```

-	Layers:
	-	`sha256:3e5fe16145e58520e97c73e98d8a4dca30a3c967c0f878c4b926c4c43ccc7896`  
		Last Modified: Fri, 04 Dec 2026 01:10:35 GMT  
		Size: 3.0 MB (2959037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03b1c5c2958926e643e2f3115af1c52ebb77d80f5296e62d390deaffb9c0a009`  
		Last Modified: Fri, 04 Dec 2026 01:10:34 GMT  
		Size: 8.9 KB (8857 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2ce8d82fac7ea5d87030e1161744bdea8231ee490a3bf04f6f911170f7fefc04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.4 MB (116366687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:220ad862432d64e284203a8db19a28b6dbe446ee149449a102079d27edee35a8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:49 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:09:49 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:09:49 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:49 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f00e3c5f7f070612aa7a46b3ee9cbdcb9753262ce0c4c5edd2f846a988b39b7`  
		Last Modified: Fri, 04 Dec 2026 01:10:04 GMT  
		Size: 73.7 MB (73720480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0ed55ec5c65b905f507e69731c1fb1ed2c1b3c267aeab48b1e4f8dfb95ecf6df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2968127 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8905c675ac96bd35a6151307aedf2ab76efa4179a42bf54c467dbcf261103d13`

```dockerfile
```

-	Layers:
	-	`sha256:42767a738dd5af816488b8e31de358804c583fe1239bc1f6b46ce3ec452442a4`  
		Last Modified: Fri, 04 Dec 2026 01:10:03 GMT  
		Size: 3.0 MB (2959190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c432c9b7d3f5fd3f2c93c135a1ae9523e6d13c069ab61b30a4658158c4507957`  
		Last Modified: Fri, 04 Dec 2026 01:10:02 GMT  
		Size: 8.9 KB (8937 bytes)  
		MIME: application/vnd.in-toto+json
