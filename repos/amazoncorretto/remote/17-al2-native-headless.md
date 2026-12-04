## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:cfe986447bad511ba64b3eb06abdd8a9614ed6862b14a6f9913316f7bc9408a9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f1544156acc9589e2d3b6eaaf90f25f4d0e6b0ccf9c669782949f0a168a24d80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150623058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35aaa7053556a0add3a021089dae0d4c670f30654326ea8029c32bb2dc58ed7d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:14 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:11:14 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:11:14 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:11:14 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26593ce49bb744b91b85df32c492e090b1a89a1ba7726aea9ada30bfaea3b7bd`  
		Last Modified: Fri, 04 Dec 2026 01:11:32 GMT  
		Size: 87.7 MB (87692447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4d3a7301779996ffd70fb56fb89e7ae2c350c249863d19d9bc5b584fb9a01a7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5642069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4de5a402bae6ecc58775cb1fed1494aec90762d3962830bfc7eb90e73ea0f69`

```dockerfile
```

-	Layers:
	-	`sha256:d661f7b3d26768f8aa27cb9e31ab59f3af252b829a6d573f1bb897041eda3371`  
		Last Modified: Fri, 04 Dec 2026 01:11:31 GMT  
		Size: 5.6 MB (5632717 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54094641d7abcb1676a3960987915665bed6f8a3d0a2c8e7dc42bce9d0895244`  
		Last Modified: Fri, 04 Dec 2026 01:11:30 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:116551e22001189f4304af6f9db037d146317e7f7e9a7c84dd8499ef960b7e49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.7 MB (144711384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3923c3f3858f6a3d77bb508df3b3dd620bb7901654bd920d41a817cc39724e1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:51 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:51 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:51 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:51 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cd8d9038f002035f7284d1e57e2c7dfdf29b123642eb4a8bf877fe80d1ffb6c`  
		Last Modified: Fri, 04 Dec 2026 01:11:10 GMT  
		Size: 79.9 MB (79934731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:969add3880f0e3ad508f6628ff7d50725a3f904495dd29b5fda1c59ef43279a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5458426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75a4297581cef95fb02df81278685317b70a0ad20591d3f5361287200a587ba5`

```dockerfile
```

-	Layers:
	-	`sha256:b25340e1f4f6bcda82f0388792052b166fd5ee56a5979d6eb226d385c0a859d8`  
		Last Modified: Fri, 04 Dec 2026 01:11:07 GMT  
		Size: 5.4 MB (5448994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd3ea3de1c198cc74089bd5abf6c65830b9558cd86808cde70108c214c4e12f8`  
		Last Modified: Fri, 04 Dec 2026 01:11:07 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
