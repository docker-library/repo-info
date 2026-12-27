## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:7f41c09081fcf582b8de6de875c86aa9b1a6222f602937deb99a94190b065331
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cb432270499a331b8798045ccc4079646ff2e5de1a148c9be9f1d2416856e9b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.2 MB (144161067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7541b9823f6b94eda79b373698447545a841545cd90b8c15c70cc4ad99b586ab`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68a229af4599ae2264580a0e3c9cd78bd20824c5cecc260a76d3c2d20b2ee0ad`  
		Last Modified: Sat, 26 Dec 2026 23:24:00 GMT  
		Size: 89.5 MB (89512914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:885874f37a0713669cef40f171f2621f52c0c90b0c75da642597168b475c4714
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b667fe083ffda5f1f23037aeb4574123ebc05ce49a30b2b76f9cc736aeced131`

```dockerfile
```

-	Layers:
	-	`sha256:3755fc3d3218c30dcd8dab77280dd0cf71c28086b48013c2df41d3dcd9dda8c6`  
		Last Modified: Sat, 26 Dec 2026 23:23:57 GMT  
		Size: 5.2 MB (5242888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9211f414cf0a3cf6d36afbcb8ae158dba7c9bd8e71de3c07e9fd9fd80d9a78ae`  
		Last Modified: Sat, 26 Dec 2026 23:23:57 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:68ada9f30a0d2c1b70cac551725c0077596e03cfd53e94bd354f6c05caa9e486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142154833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d2aedf5a791c54ec94e209c09417999a98a2b55b087fddc23831f8da49e134a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:06 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:06 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:06 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:06 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:06 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adcf2aa29995dae9d30a7cfadf0e58743669937c99ce03c314a37edf18f3fab9`  
		Last Modified: Sat, 26 Dec 2026 23:31:02 GMT  
		Size: 88.6 MB (88643207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6dcb12dd6242065df3fc3b159e35db449f47c49fff0937abfaca7ea10d02e019
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251045 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5514294eef6a912109e94b07ea70fc83eec4bc32f0b95b4503356435502672c`

```dockerfile
```

-	Layers:
	-	`sha256:661fa4a398100d53d0b86ad9a12d46e63b75e3271d3c65e413a41b718d4c2ec8`  
		Last Modified: Sat, 26 Dec 2026 23:31:00 GMT  
		Size: 5.2 MB (5241691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbb9a4e236cc8dbce7be78fa37d9df5d0f9bace718f94aeaffdf7d91e4469df0`  
		Last Modified: Sat, 26 Dec 2026 23:31:00 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
