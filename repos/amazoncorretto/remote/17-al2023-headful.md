## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:4d1e13ac12688fc2eba6701fd00a4b25018571f0b2e88875b89ccdf098d58b31
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:acf80b645dea54f80603bca842019330d88c0b19ecb63d596a6cb714e5f4ebda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.0 MB (137972246 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57f4b4f10543cc1bac9f805f71c8b465772b1a70ba86ca0edc58d2338e3d0a7d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:51 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:51 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:51 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:51 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:51 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e82a52237c0c6fb9bf75aff3547575351eea816d86ea600ec63b9a31171ff6e9`  
		Last Modified: Sat, 12 Dec 2026 00:10:09 GMT  
		Size: 83.3 MB (83348355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8a18a98761f45083a41c1471a3581083220b85c4dcbbaa2389ed76e4a3f8cfd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a9bc1e677cb7a86193d2a29c4115848efed54dc7d8c16a665cb15d0d1d018ea`

```dockerfile
```

-	Layers:
	-	`sha256:295c080c8143cbbf7b06019d128908ad6e607c6b988cb2b2b46f98c265904daf`  
		Last Modified: Sat, 12 Dec 2026 00:10:07 GMT  
		Size: 5.2 MB (5222643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb3b970b1b98928e2069a949f2a1cac1d19eb4c541314959de0d7513aca04591`  
		Last Modified: Sat, 12 Dec 2026 00:10:07 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1f93454527bc61509f91b0a41bc2c02f4efd4bfad9eca84972c3e19d705f80b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136279562 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6040dd5eda2388a5ebf8275664a4a8031e2dcc8fe530f318b29d904d5dc96a04`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:49 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:49 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:49 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:49 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:49 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:730eececa6f75131dd37f0cd37df409dcf3054652bfafbe05d6f33029bebe5a3`  
		Last Modified: Sat, 12 Dec 2026 00:11:08 GMT  
		Size: 82.8 MB (82791768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6da02437aacd5b826c91af787df1fd3ecc5ec76c1d2d18a8e40f0b1283c61fb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5230970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a00fe47b413de2931d972d802db069d104976c81ff907b65f49779c942ab20a`

```dockerfile
```

-	Layers:
	-	`sha256:0ffb938ba1ecbf231a6473608adc5d7bb00b314343ac0a3419ca7e8843442fff`  
		Last Modified: Sat, 12 Dec 2026 00:11:06 GMT  
		Size: 5.2 MB (5221447 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04289d7f533e32ed69e0086c8736a0091abc84d51817349ee769873f81c4c232`  
		Last Modified: Sat, 12 Dec 2026 00:11:06 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
