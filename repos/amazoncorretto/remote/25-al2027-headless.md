## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:a671ecdf61d14d2187e7861a173fd59e876d2bf5d59c1914e258de2ca2983c52
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:c9f857c30aafcb41eb9dcc44a1b738242c622b96f6ea3f92f8244bb00627f78a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.4 MB (148412967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:874ab09e232b179b03356c1a46862300eec2d31e42bab36384cd4bf4a1c8f810`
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
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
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
	-	`sha256:52ea6008ff00f1cc6eaa852a442e13b3603545ed735b8cc470108e94d4fd6f25`  
		Last Modified: Fri, 04 Dec 2026 01:12:19 GMT  
		Size: 102.8 MB (102768620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9562c6551b5d4a08505df1db065e38ddbcfcdef4ac6d20ff6c6503811dc45de3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2966449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18eb88f7e2a276a7d075c2d2995e4e5f7e8bed2a71c35bc246d544a973e80e6c`

```dockerfile
```

-	Layers:
	-	`sha256:fdb0882b114906c16ff4342200fbfbbc5b7e0a5629daefb1e46108465cc2ac94`  
		Last Modified: Fri, 04 Dec 2026 01:12:16 GMT  
		Size: 3.0 MB (2957496 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1600fc0dc1ada22ece3afe4c25a40e0ea38acf12b2ddb308a7516e5f894184b3`  
		Last Modified: Fri, 04 Dec 2026 01:12:16 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:da6d324b49b35fa477b2976c6b6ad3b5362e7d8362a21b0ed73d1bf8a5632da6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.7 MB (143718876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08896312933d1a80d6caae3337972b13e8179db013c2015d1b0e44dedf0d568d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:20 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:20 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:42 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 01:11:42 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 01:11:42 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:11:42 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:11:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e629398e63c44e4f6172cb303d9f4a7d22a39f5b65ff96cbebb117b562d1e215`  
		Last Modified: Fri, 04 Dec 2026 01:12:01 GMT  
		Size: 101.1 MB (101072669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d7774b33d90489b2b5ec66b72d4b0c20568d5c7f34ca858da86054e14a3ecbf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2965864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4955e1611c7fc1d05cc32a034075ffb6e6d643dab024537f8140e2b8d477dbf7`

```dockerfile
```

-	Layers:
	-	`sha256:2ae250d2a761cd40fe5ddee6159a8c1c8feed412674b174d09bf9a9f38500a87`  
		Last Modified: Fri, 04 Dec 2026 01:11:58 GMT  
		Size: 3.0 MB (2956831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9ec68d70eb7428cd60a08276cd5a59cde7f57369a37dc9c35e6f451227c1745`  
		Last Modified: Fri, 04 Dec 2026 01:11:58 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
