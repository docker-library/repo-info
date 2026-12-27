## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:b024d66b6b9b4bb2d058a62d5630740db12d96147a97ad62118d184587418200
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cc2c6e0d9f031d2d2f071f045dd6db57a49c825e46a7d3258d33e4e6eabcd4cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.0 MB (137996812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0fea7b3581f9afb162c6fdd06623b6cc0fa022a6e0e36300c279084fe0410b8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:12 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:12 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:12 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:22:12 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:22:12 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a19c66ef7b84889ab7d084164f0233d46aab13cee9db91faa38dbd8a056cdf7`  
		Last Modified: Sat, 26 Dec 2026 23:22:52 GMT  
		Size: 83.3 MB (83348659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d634b9bfbac88c13b090f205041abb7d14ef412ec9f6f3ce253df6d6bded6c90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5277874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a33893d65f355da85be5f5a0df8c8c9f584d50bdaaf5648deadc845e02d9f2f0`

```dockerfile
```

-	Layers:
	-	`sha256:c04754af52e2ff06ff5a841d1dc4076368426e20e71a7c730de510ca43e8bbc2`  
		Last Modified: Sat, 26 Dec 2026 23:22:50 GMT  
		Size: 5.3 MB (5268443 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f0679943f62caedb880f52bea9f0c137429cfae707d89b0973c8d928b6a480b`  
		Last Modified: Sat, 26 Dec 2026 23:22:50 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:ba1a3f142b54786553f8e02fe216d4c36fd0691bb1af2a59b99657b676b5d2be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136303934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d60ea7ce197c05ecdd7e4550b785263e53ed0c9c65e5fbe146f887e6ebf91f0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:00 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:29:00 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:29:00 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:29:00 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:29:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:934234f4016aded4e4d0274e088b125f244de9f450d7f83e5abdcf249da61829`  
		Last Modified: Sat, 26 Dec 2026 23:29:44 GMT  
		Size: 82.8 MB (82792308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:511ed71d89e7dd5c4a76f142fd1ffd0019920306f95b56a6f04fa2e5712505ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5276770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1822f0e46c4d74ddef839aeea1cb90c545b8ccfc2e6e57b9512a814ce59a1eca`

```dockerfile
```

-	Layers:
	-	`sha256:d67bfaa9c487e5a0cff22a4e7c9646054e5929f66d63f9201cd6a9582c1aaf71`  
		Last Modified: Sat, 26 Dec 2026 23:29:42 GMT  
		Size: 5.3 MB (5267247 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53afc78bd9114e7aec076ef6d65defd1f5faf252f6d651fc04fc91052555813d`  
		Last Modified: Sat, 26 Dec 2026 23:29:41 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
