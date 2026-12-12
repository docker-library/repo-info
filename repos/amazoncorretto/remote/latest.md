## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:1b36a13f8124537f7a0c2cdd84d1a7455fd337dc726bb5dac014c7035412fcbc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:427a00a6185279887fa1593c3f92813c3846623df1417c9182c4f12db8dd63c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.8 MB (172750266 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46cbe9a120fd5f0f55c881cd9085a9dcc934cea341a4fa527110ad556721efb5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:37 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:08:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bfb253f647566c423465194a50c1f5d2765b10f0f96cf991613c2dba466bf86`  
		Last Modified: Sat, 12 Dec 2026 00:08:57 GMT  
		Size: 118.1 MB (118126375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:22afd576a93bd4e4cb4bb160e2e26576be1692d5c4a911603b1529efabbedb58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93d11fb5fbbb0978971df2fcb5b7c2c5705ade64f4d282a96aa16042db7b7552`

```dockerfile
```

-	Layers:
	-	`sha256:72cfdb89e4865143444d576f2fb30f7c0ceaf040bbf4dbf72ff836a9752695db`  
		Last Modified: Sat, 12 Dec 2026 00:08:54 GMT  
		Size: 5.7 MB (5706320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e8f51d4de25ad8c3a06665abacfebd8e06db603ac95f786c81a48d26ff86bd4`  
		Last Modified: Sat, 12 Dec 2026 00:08:54 GMT  
		Size: 10.9 KB (10901 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0ce52cfab871c0f74bcb98b13793697a45905b5d7b3d698f8a272f176ed7ee9e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171500375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8651695b7a061f38a36f063d711986c4c45b0363d3dffe001c5a6af09ba96c5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:38 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:38 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:38 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7540a33880e8936b4690b1d75c481092c222e28ec597506605ac4fa0c477483`  
		Last Modified: Sat, 12 Dec 2026 00:09:57 GMT  
		Size: 118.0 MB (118012581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3bc701a8f72e00220f6baa8370ce637ed7877a5e1f2f3d07d77b886d7b757ad5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9da63d7f8c8fef6dbae2dc9b6eec36874e23d3608a3a32c58689a1082a55d745`

```dockerfile
```

-	Layers:
	-	`sha256:b4cd0e4c8a708393f8c54c33bb6bff7a5e7f75700cb8df4633e537f8adb2cba3`  
		Last Modified: Sat, 12 Dec 2026 00:09:55 GMT  
		Size: 5.7 MB (5706622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:826882b99fa6e5f7bb6bf7abc9153c127481efc82c0644fddca2cae1e69314c7`  
		Last Modified: Sat, 12 Dec 2026 00:09:55 GMT  
		Size: 11.0 KB (11040 bytes)  
		MIME: application/vnd.in-toto+json
