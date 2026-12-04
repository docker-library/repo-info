## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:5f3361e8b5ebfc98725bb5c3e453850c679b4f28c10140cd8a004585c1a60aaa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fc56ab2dbf3fd47ab9590f376576e4bf90e01a330d0da020d93b67c43dbb4e5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.0 MB (228988952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b637ea45c23bcbbfc74d1d6bf50cad3666809514292b02209d8a3701362dab0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:05 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:11:05 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:11:05 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:11:05 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:502096e1514a5c3c8f5dae8bda04a08b125a2d28005599ec14ce1839b7041cb2`  
		Last Modified: Fri, 04 Dec 2026 03:11:27 GMT  
		Size: 166.1 MB (166058341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2749333f10bda74342cd4845a18b9c789497049c930032b9ff9de49b3c7b138e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5982726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4911c0c3f6a150d789e02e8ff073ab9844836c1c403377407f73f949640d718`

```dockerfile
```

-	Layers:
	-	`sha256:f21f00aec185a0d730d08737f04370fbbe3dce8ecb1503a8971a01517126ee34`  
		Last Modified: Fri, 04 Dec 2026 03:11:24 GMT  
		Size: 6.0 MB (5972778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:464106c583d930407bbfe593602dd568ff8a22ace7629f6187a4c07ba812f7a9`  
		Last Modified: Fri, 04 Dec 2026 03:11:23 GMT  
		Size: 9.9 KB (9948 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e3eba1ab147e9784ffe50e6f1ec0791e887eb390d198e0e5cecb26f33cf54323
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.3 MB (221349486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2b85367880d178504b3bc47b9933d7a18f0c1ee694aacb670c93449140f56fa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:53 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:53 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38710414600178e5f72687745d99f918bfa21b53f77c2a7276c09a9821d37af0`  
		Last Modified: Fri, 04 Dec 2026 03:11:15 GMT  
		Size: 156.6 MB (156572833 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b38c0cded8c86144d9bc280a4f06341b25d1ecb69da08a3c0de45c16f5a6cf37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5774678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a45f3c85e7200fa6287468995e6d89648d84f55b9c641aa9fa3e4d7815133109`

```dockerfile
```

-	Layers:
	-	`sha256:1825ac0c4ac71ee3c977ad542d58c0af15fb85b54af9e5436b0188b648efc41e`  
		Last Modified: Fri, 04 Dec 2026 03:11:12 GMT  
		Size: 5.8 MB (5764649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7c4b3e15af594a39e8be4d72b010bae2117fff3e22e088d4fac55d7d7961fab`  
		Last Modified: Fri, 04 Dec 2026 03:11:11 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
