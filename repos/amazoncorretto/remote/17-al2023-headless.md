## `amazoncorretto:17-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:fa0e7aa657619204ab214438f5cafaf960ad2c7f6f076c9cb03fb0626d1db638
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9861552e4fd9d241ce70f7100a7d3029a27dadd17e49ef4b3541bd3fdc243922
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.3 MB (137251659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d9c62e8ae99e1b30df3a439b31e2d283de330de090196e4b849981a46abe295`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:11 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:11 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:11 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:22:11 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:22:11 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6daf5ffd791019acae85c10f204fd9534d57018743a5f8ac2c7d5da54e2c530a`  
		Last Modified: Sat, 26 Dec 2026 23:22:49 GMT  
		Size: 82.6 MB (82603506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f4aac7e4f1f58d154635e7ccb6770f98e733a099a42b693f370abe93a368218c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5250524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa13fbe84aa4012b034ff1b93bdcfac03bcc06a5b0ae9dc36a5fae0beac85016`

```dockerfile
```

-	Layers:
	-	`sha256:9801570bb4d89f2cfb20bedb3a87f41dbf60e51a1ef27dc7235d8cea92406f56`  
		Last Modified: Sat, 26 Dec 2026 23:22:47 GMT  
		Size: 5.2 MB (5241262 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7e2d971e57cc7cfb7202ba7d25c6763cc8cbb4d219da5ec6b6fc2897a792b10`  
		Last Modified: Sat, 26 Dec 2026 23:22:47 GMT  
		Size: 9.3 KB (9262 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:307d6adfbcf0a326e7f6d37a8b5198c880f5d1efc2febf3459b85e8472542975
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **135.6 MB (135562676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03ea3f397f67d916ad6fcf11bb33a7a699f69d6f6c65e1ae0ba216648b06519f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:02 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:29:02 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:29:02 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:29:02 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:29:02 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afd510d9ad45d86e80759c733b80197b4cff07b891d54e9b3c2a193dd44efd93`  
		Last Modified: Sat, 26 Dec 2026 23:29:46 GMT  
		Size: 82.1 MB (82051050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d5f125619f142bb9fd2a6d7ea9eb36112f2d73d1984cda848a0aee775ea75f96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5249417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9764de3544bcb72cb9aa2a7e1180298abd29e4b51bd90ee1cf16f1978b7264f0`

```dockerfile
```

-	Layers:
	-	`sha256:e91c7ab761383320a8d8f7948203eb7df80027f4c5a43f505d28262e1f0c5248`  
		Last Modified: Sat, 26 Dec 2026 23:29:44 GMT  
		Size: 5.2 MB (5240063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32e63e2cd23f03b7388934de7484710ac9206459f27a4740127176a17d5c8b43`  
		Last Modified: Sat, 26 Dec 2026 23:29:44 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
