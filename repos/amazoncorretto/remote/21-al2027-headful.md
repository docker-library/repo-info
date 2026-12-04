## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:c48074d2a393eb59bc86e6ae1261455213f64e53db821419d98901ec01e5f128
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:67f4f606c84798043ea5147cdbb3f6e248d9d3374cf08b26f65e0e2197cbb266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136286803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbb49b43caf9809f93667befc18b0a08f557b2c46fb3b0aa3d0a7ba6637f5c90`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:57:29 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:57:29 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:29 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:29 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:29 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:29 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:29 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b54f205f5f7ee3b3d34aa02e8c5c5980fbe2f565c8edbd6c8356c8b313e2ce4e`  
		Last Modified: Fri, 04 Dec 2026 01:11:45 GMT  
		Size: 90.6 MB (90642456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3f33863f6b873737e683f2da6203fc3cea70631043f305d95da674773c503727
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc00f32d4beb231477057df0a8a2c4b21c46b29d39df020e9f643e8a9d498c5b`

```dockerfile
```

-	Layers:
	-	`sha256:a9a3b6475d61d9e13ca8dea3e4e02621348aafc0d631f4fc3e3ad9017670ee8a`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 3.2 MB (3153569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:839d41f4eaf6783f64b47949985b9c39d0defda91f11620082582e710cec2e80`  
		Last Modified: Fri, 04 Dec 2026 01:11:43 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f7c717548f471d6a2a55d6166afdc2d14616a62e5b81809e1d9b9fb05b9eec47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.8 MB (131816096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fbf4bda76b75f814a57e818136c5fe7b49efb610df054bb40fe9c291ac72008`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:10 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 01:11:10 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 01:11:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:10 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fde2363a1739218ffa4e33baf82410839b3556eac5cfd8324605de41c3b88f0e`  
		Last Modified: Fri, 04 Dec 2026 01:11:28 GMT  
		Size: 89.2 MB (89169889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:37014881faf9a1867c54e66b302f02548e1061c2fdafa538707bb2b7d3b5debc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162105 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c625eb3cbbd30286e145b994f8f42c4e935fe7bd6a3d1fcea4a2d5f2f0afddb`

```dockerfile
```

-	Layers:
	-	`sha256:26bad3c43db6b58de5c648a9c750bfa3ac537ec19a324b1facc1b0ca82bc4e93`  
		Last Modified: Fri, 04 Dec 2026 01:11:26 GMT  
		Size: 3.2 MB (3152898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:532776deefecf2cf25b71173c76ce346dd1b34d641f426ade45ab3522b786d06`  
		Last Modified: Fri, 04 Dec 2026 01:11:26 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
