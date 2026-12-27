## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:56733a884c7a4a54bb2d563951b46521622fc67230d0365db4b9349d00894148
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:3926b31fb95f5590472c618c358db6a21fa572b67cb800ec44eead22a7de1ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109389100 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:757ed33cb8474bb3d8e3917559317606251a5fdcc9f8170ac1e0a03ad8fe5a2c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:25 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:25 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:25 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ba183062d5cfaee94508d6ed804df3d17ebb346a8fd560f0e66a66a67de22d`  
		Last Modified: Sat, 26 Dec 2026 23:21:03 GMT  
		Size: 54.7 MB (54740947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:cd41ff7fc84141069f0563ea85fba09a063e79e06d38982a85cecbda57386ef4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b78d8f1dfce85f30712abdae0c1d8c261e0d1ceb73c90b8f7293328a5f24989c`

```dockerfile
```

-	Layers:
	-	`sha256:d8348f76e9cf9c13c98960033271829574d817f57618a12fe9752e6cc0a3b37a`  
		Last Modified: Sat, 26 Dec 2026 23:21:02 GMT  
		Size: 5.3 MB (5271593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49f2a39492d71450ee1826268500214d66afedeb3e27aa133c3aba3d9b6dcc39`  
		Last Modified: Sat, 26 Dec 2026 23:21:01 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a8d5c36594811ed1884bc19286c8773fdd44ab715be6267145557ec000b73ecc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.0 MB (107989991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e00477feac041407aee2eb1a771fd46cf91b12389d3e868e9ed015594755f5a4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:26:59 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:26:59 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:26:59 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:26:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5f784f18e8b47e4694c2b678863350b20bfe3be2c7588ae5100e8b45d05d7a0`  
		Last Modified: Sat, 26 Dec 2026 23:27:39 GMT  
		Size: 54.5 MB (54478365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:faf862771020b158b1acddd54db3dc3c8fdc64b4c0cb7bc3ca572bcf0af7f774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ff2ba3d7d7fce4462a0db0bed50799bd6adf1b0d3dcafdde07412fb6c12421e`

```dockerfile
```

-	Layers:
	-	`sha256:d11c1dbbedfcabef97c5420d9065a8ac560e4fdfb642aa93a00352d4fa151b03`  
		Last Modified: Sat, 26 Dec 2026 23:27:37 GMT  
		Size: 5.3 MB (5271286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5039f49cd65c5b613ce149da501127448623b3cd19b93091b1b82cc6c646e27b`  
		Last Modified: Sat, 26 Dec 2026 23:27:37 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
