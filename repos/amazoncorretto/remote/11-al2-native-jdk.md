## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:8413152d59129049e6e271467af1e99f518075f4b7ed2ef88c9800a23f519102
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8becdea4f4b70fb834cc34c059b77d1b7379374608655c38ef49938da81dfff7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224619903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c355e9f4131d27a5045c01cda1b11ccb04ae1bcad6c9a71a9d88870d26d7877a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:38 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:38 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:38 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:38 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f817c55615590858b3bb4e66ea9cdd1fa954b4c23d86995097040698bad161`  
		Last Modified: Fri, 04 Dec 2026 01:11:13 GMT  
		Size: 161.7 MB (161689292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b1edbd2e2877ed2099e6a4e021c2d252a7c09b765ec95b70311d28942a3f4304
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6004671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6115bc464a66baa61cd69a945e68cdfbbc81ddd41de25e30970b9e6846a0901`

```dockerfile
```

-	Layers:
	-	`sha256:d8252613114adc7302cb4391ba97e56ae35524dc6db328ddd3780406ebea1df5`  
		Last Modified: Fri, 04 Dec 2026 01:11:01 GMT  
		Size: 6.0 MB (5995223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cce1c55e8ee36986a3b6a5988a5a3cc8f1bd47c50d21cd384650b1cbf65ff0d3`  
		Last Modified: Fri, 04 Dec 2026 01:10:57 GMT  
		Size: 9.4 KB (9448 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:bff2ac9f706e51b044c6e5d467ef7edc83f822055c8f694b20c1132064e8d20b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.5 MB (216537122 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6fede5cdad5934da2908afe8ec0b179d827c391d5016f205576d670810fea47`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:13 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:13 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:13 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:13 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e7d85184a10900eef2e136d61a6e8470a2f922ddfc86f3f7a1aebde1ebaadcf`  
		Last Modified: Fri, 04 Dec 2026 01:10:34 GMT  
		Size: 151.8 MB (151760469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:151a3a57fe5062d62ca47554843c8f4e2ec6d2c464c1a7cf46ee448aff6aa255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5797465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f00c43e8dd62aac7fb87f2862289593de528d33cfd10d1180a697da5645f6a2`

```dockerfile
```

-	Layers:
	-	`sha256:bdb16a98318caad99b9952d08c43a6a08e3e1bcd22ee558c76bc7e994793b02d`  
		Last Modified: Fri, 04 Dec 2026 01:10:31 GMT  
		Size: 5.8 MB (5787937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8eecfb538d20940b45ec728821fa3197d1faac6c459c16f35d23a37bd218099`  
		Last Modified: Fri, 04 Dec 2026 01:10:30 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
