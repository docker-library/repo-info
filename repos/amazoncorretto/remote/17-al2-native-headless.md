## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:cdc14af598192e54cd3970192bfabd153497da9502f4761c050e60bea2b594df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:072ebf71cada36bc5001d72b2f48b123b2065e05a05c6c9b6fd8d5ac981e4ccc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150622828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddf936dafe57608f2b9c9fad948f1f4f446656440b2a1708698b3c551a97b164`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:48 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:48 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:48 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36389675bab33a18b0f2e21b076dd990ff68be1ee927f93375c611bce9274d32`  
		Last Modified: Fri, 04 Dec 2026 03:11:05 GMT  
		Size: 87.7 MB (87692217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0bbda60ecd4be2720e2e77ba6bcd14d66c4f0db3377638a85c24cab54b955247
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5642069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3832887f54f4e8276fe60cb89c4f3a21c7e58548e63bbf9bfb4027a5b35a1fed`

```dockerfile
```

-	Layers:
	-	`sha256:a3ce49202e8a1f31a58da8d708de9614e411786cddd7ebab513a401f1abf8e02`  
		Last Modified: Fri, 04 Dec 2026 03:11:03 GMT  
		Size: 5.6 MB (5632717 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf52e63544ffccad5ef0e27662395457b195229c4f3cb9ff9c3aa62a43acd021`  
		Last Modified: Fri, 04 Dec 2026 03:11:03 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d93010d0370e32ed41e07ff86fc2e07e89483503d5cc5b29d771b7d9bd8f130e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.7 MB (144711618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c11c2536c5891d8298b542f83f2d0f28a6df1fad0bb01cfd3007f4bc213dcf5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:38 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:38 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:38 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:38 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:682c1fc74f49c8e768db7dd94946d4f784947faa9ab6dff75d59970154d00aca`  
		Last Modified: Fri, 04 Dec 2026 03:10:56 GMT  
		Size: 79.9 MB (79934965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f810dcea82beeb71552c91eca41f523d5a611f5a2280fdae0bdce2006fad358d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5458426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8624cb73181d664e7ae04ae3cbb5c80ff60d2a69422ab8bb307526be2553688a`

```dockerfile
```

-	Layers:
	-	`sha256:f3d9d21e6620b1401ad6ee921df51ab4e415c282b78ed720f3b912433ed10d7d`  
		Last Modified: Fri, 04 Dec 2026 03:10:54 GMT  
		Size: 5.4 MB (5448994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:202828e248d60b03e0eae4778f2e054422dd43aa4395a4d6e8f0bc8a5939a7dc`  
		Last Modified: Fri, 04 Dec 2026 03:10:54 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
