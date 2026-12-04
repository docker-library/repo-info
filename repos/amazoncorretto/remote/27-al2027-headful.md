## `amazoncorretto:27-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:45e843b87d6c235dc0deae4556d28b7282f6aa2704d950a0be4eef7c6874eb1d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:80105f59d30310f93f45a8cddb90377e2e5c67440f8f62a5f317e8cfb00dae53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **151.8 MB (151812852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e92b1b9df9ecb5f1defafbd40f466ae5443ccf32508570b458b1f564a15a94d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:10 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:10 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:10 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e639d8335202c9430a01bf52e9ec008092f2476efef297d445f9da2743c7beda`  
		Last Modified: Fri, 04 Dec 2026 03:12:27 GMT  
		Size: 106.2 MB (106168505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ad64784f99f19fdc681ab4af7eb045e2c1d8713a9f36936bf5343fdef5f6a373
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3169355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f89b804e0f2f80dab482c938c8a05a951ccf9107825e6aa50584748e55dad36a`

```dockerfile
```

-	Layers:
	-	`sha256:e8a03b9f218716815fb4900f683eda8f1b0f5d1dde98968fd1893b611352cc46`  
		Last Modified: Fri, 04 Dec 2026 03:12:25 GMT  
		Size: 3.2 MB (3160231 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e06f188a1088bba2b06b15ac3294e9f008a8425a185d5decfc8e014d34cbd81`  
		Last Modified: Fri, 04 Dec 2026 03:12:25 GMT  
		Size: 9.1 KB (9124 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9af2cbf49687cf8c37f99f00d6dc4356671dcaffde30dab041350e10b6f38e06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.1 MB (147110421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7401c93cab38913736cf52ebc76c87323b9042ddf5e8fad50ec153c95e62f5b4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:13 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:13 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:13 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:13 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:13 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf7bf036902271979c03d471c545fb336254806075b24d349cfb5e6a3a7886d7`  
		Last Modified: Fri, 04 Dec 2026 03:12:32 GMT  
		Size: 104.5 MB (104464214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a0a8fab27f76e0a2f6ef85b22549a0f7d9af3b8a4aba820271f65fb35fa08add
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3168769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa1f3fe46da535f7250ec5876a551056a6b5590c6db336b425fe8f25647b3ff1`

```dockerfile
```

-	Layers:
	-	`sha256:6a7f7ee32f14c9eb68fcbd0ea208af725866d74bb6d9902531245cdadb0b7cf0`  
		Last Modified: Fri, 04 Dec 2026 03:12:30 GMT  
		Size: 3.2 MB (3159565 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:433f33312c5ea454e1996aa8ec2d4bde3ab3ed59e8263ccc54e5daca02c0b2b0`  
		Last Modified: Fri, 04 Dec 2026 03:12:30 GMT  
		Size: 9.2 KB (9204 bytes)  
		MIME: application/vnd.in-toto+json
