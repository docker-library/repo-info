## `amazoncorretto:21-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:be48025d5e9f360bf4c0555d9964e06b7835f7f3959fd426e0d70a7161e78d46
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6b44100d511e4357ae5590d56b8a99d263870f7c1acf523db96035a7e54f177a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.4 MB (136395407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7b5f5dd76309e0c60f77db9a1e13bb3a02714dbd843810cdc179736a83156db`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:22 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:22 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:22 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:22 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:22 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a033bed61b560ac54e4e11c17ec5ccf139e6570e2d38dff8ec58ed953fff0c`  
		Last Modified: Sat, 12 Dec 2026 00:10:40 GMT  
		Size: 90.6 MB (90630542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:59f691c5bd1b27c1e51b02139598a49ceb3811daead08802b74bbdb9794c75bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3163324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9670a9d4990b8646677e2d632532b9cda374b77c89b62296e856a595efb4bfc3`

```dockerfile
```

-	Layers:
	-	`sha256:759d7c327c1340e8b69f4ec32b4ae110747a7e51c66772920f860a50b32f5890`  
		Last Modified: Sat, 12 Dec 2026 00:10:37 GMT  
		Size: 3.2 MB (3154197 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddff93605c24b93b23402e6bd31ca859b26b1dc47397f430a0a7ce236aba3dfc`  
		Last Modified: Sat, 12 Dec 2026 00:10:37 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:65e28be9eb0616eaa066a5cca96b40fc48cdceec5b9c06d8c6b9bd3b8175ca48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.9 MB (131914253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6476833d3bc2fb0e2769a509e90d89c1a53b5318631c725f4e2ba254eed1377`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:21 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:21 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:21 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:21 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:21 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed83a49929648df63f47529ce60e04d11fa86daf66e9f838a7b0d435e503b56d`  
		Last Modified: Sat, 12 Dec 2026 00:11:38 GMT  
		Size: 89.2 MB (89167749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ad5d89cee61c27b921f7e26ee7520b287d605d84b6a2299d4be4e9fa5f1a0e12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3162733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0688054fbad7da9120edbfcd9a1cad4cddaf9c1ba434b097e2e0f833dec03509`

```dockerfile
```

-	Layers:
	-	`sha256:ef0150774c12e2f91620ab20cbba483985b9aa5ad2e68f40ea8f8bed18338697`  
		Last Modified: Sat, 12 Dec 2026 00:11:36 GMT  
		Size: 3.2 MB (3153526 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1987dabb05640439e585612e5b5cbfcea0033aa36ed08861c202a5f15d50d9f3`  
		Last Modified: Sat, 12 Dec 2026 00:11:36 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
