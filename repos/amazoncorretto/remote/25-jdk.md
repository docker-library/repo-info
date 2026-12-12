## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:48056ca83c62b9b209dd854d76ed0f588753b1faa5304771e3c50c8c974a1eb7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a63dc70f13a34fb06b083223f4576b1f69ee7f0275d1a2344f6d51cb10f612b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.3 MB (244271433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4f10327af6237dd168c7310d3f23a9789a8e6309ddba97a87303018cb48834a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:45 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:45 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:45 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:45 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:45 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e2190527a800f224ce40c35b24493ebd1835596a4ad0782b2a532e975d47c`  
		Last Modified: Sat, 12 Dec 2026 00:11:10 GMT  
		Size: 189.6 MB (189647542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d63a298851d6677c6cd9cf13597a74f7e69166f313276da992fabf615fc0a895
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5354276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17d45e9664b8fcaaa01efcee85fcad4e2ab3bf18aeeb63ea6902b39797cb101b`

```dockerfile
```

-	Layers:
	-	`sha256:2b79920bfe6612cb0fb602502c082f7e412576c12a1988d5d4972a89944dff75`  
		Last Modified: Sat, 12 Dec 2026 00:11:06 GMT  
		Size: 5.3 MB (5343570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c11b78b51c01ac6f9ea16af01c0bb46db7b5e5a149390fddf1772502c98d6dd`  
		Last Modified: Sat, 12 Dec 2026 00:11:06 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:cd8cb39d9e8fa7983808091265bc3ca3971bf6e4a13688d233429a036fb6c609
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241023004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66f9ddd227a6398457d861c90c2a23eed776d468f558dd57c8afc087a4943362`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:48 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:48 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d83a2a6e0f6f04ccabc121e0b24ed79f1a2dc33a134bb91cc3a856a698ee9ba`  
		Last Modified: Sat, 12 Dec 2026 00:12:17 GMT  
		Size: 187.5 MB (187535210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f8dce89e8843f116c7156f33a6a4dc6ff261fe1e9afaba0bfc5582248c238fc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5353385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3dd5555cdabef0f28d8d3161619ce28b875ed250ef7e9661c9e3329a87de1d6`

```dockerfile
```

-	Layers:
	-	`sha256:9aa37fc754ae356f4354399190df49a82e07c23ba8941994bf24be9adfcdfaf1`  
		Last Modified: Sat, 12 Dec 2026 00:12:10 GMT  
		Size: 5.3 MB (5342551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:732dece617ab9a3744998b73fb251e250fe66367f31e5a09c54212d6656f9882`  
		Last Modified: Sat, 12 Dec 2026 00:12:09 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
