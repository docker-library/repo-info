## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:928653ded06f13921d4e95d17d9073c30b9ce347ef7a9e008d06a4ee41bb8889
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5a31fd2607a81aaea87f7c5e9e9c722f287524ef8fd4b062f90eb046eaa7a625
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136388138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a45fb0674526507ecb3c23f9b90b9e8abc7f59b6dba9fa955011d12eca15be3a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:32 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:32 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:32 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:32 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:32 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bba0fd3bf2bd748ced91c2d53525e1770e4d76c03f901f825589d3d280c3341`  
		Last Modified: Sat, 26 Dec 2026 23:24:13 GMT  
		Size: 90.6 MB (90629370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2b21fe0139364df2261a86edc731de560a3c7ff351cca5e41ad9810248dd4175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3186813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:653f694fe394afabe4807d1b183cd6d78ec35798a9a1aa7e4e501a6be988c02a`

```dockerfile
```

-	Layers:
	-	`sha256:da8501a45e63595726a6c9635eb7ee5853aa032fb266acdea59afe2781962d56`  
		Last Modified: Sat, 26 Dec 2026 23:24:11 GMT  
		Size: 3.2 MB (3177686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29ce9c9722494e36284df0f51cce3d4e277642cc20d9c7b9ffdb30af25a25ed6`  
		Last Modified: Sat, 26 Dec 2026 23:24:11 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a34456b2f60ed5e596c8622237e990eee8b2a02915214ffa2e067a2a24051f0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.9 MB (131919485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aec81a39f097022ccdad623689856d405011f83a54a5f0d90d9126d2c82d75ab`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:00 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:00 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:00 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:00 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d7e62390e61f2f14b7bd17d2160fd2f4b1d1de4d57bb5650803d5308dd2845`  
		Last Modified: Sat, 26 Dec 2026 23:31:02 GMT  
		Size: 89.2 MB (89169955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:45832626418041bfca826b0a2454adb8aebb8690189eba601ba49363bf89dd71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3186222 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8601aac09439c7ed85295f230de1f9142ada186c2cc74a5cb24bd675f39650e2`

```dockerfile
```

-	Layers:
	-	`sha256:3e9d043dd970cb21bbe38ef2c829b1d9875e0c5a127cbd215742814421555820`  
		Last Modified: Sat, 26 Dec 2026 23:31:00 GMT  
		Size: 3.2 MB (3177015 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17aa41b20ca769ab1a6cf8bed4ba6e2ebbdc2bc19cb292430ee06f405c14e0b1`  
		Last Modified: Sat, 26 Dec 2026 23:31:00 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
