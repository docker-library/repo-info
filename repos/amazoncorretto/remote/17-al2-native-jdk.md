## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:aa30ca3166bcd7e1daf5610a71de5aba15b63e620385ccacbd4ee87e6a71ed22
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ce919d41a22cfeef4e8fbc41c8e63b515b00c05c65642efdfb7b9d58a5b8c437
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.0 MB (228988791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d58baaaddb71a0fb9ce33ca8fe140399a050bfa718c6f95d343ac17e663ea48`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:27 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:11:27 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:11:27 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:11:27 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:27 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6f61439adfc35dae00434cccaec7badae239ab0075bb6acffc832f1d63e9984`  
		Last Modified: Fri, 04 Dec 2026 01:11:48 GMT  
		Size: 166.1 MB (166058180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0c91152cbb63896a2e00c0b64c264ec6d469d3ee014bcae743381a729c0936af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5982727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b75a4e0ac4485e044cb769d6a15cbad86cc156a9fa4877dcf60c7cb50ce65ec`

```dockerfile
```

-	Layers:
	-	`sha256:d0062143a943a3c62614c13f1a14c195f1a76e60009d168bf7f5dbdd1c4bd0e1`  
		Last Modified: Fri, 04 Dec 2026 01:11:45 GMT  
		Size: 6.0 MB (5972778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c4193d94df1eac68d5cce84cedaeba09d49f3f8fefbcfc15bd28c21ccdd16c3`  
		Last Modified: Fri, 04 Dec 2026 01:11:44 GMT  
		Size: 9.9 KB (9949 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d4ba4ad61f2b3f6508655f5f504865a50cd4d185fcb2d27f78d5d802f8fdcff9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.3 MB (221349276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:531bbf3bc2f8c60f249b49a746cb2a156d01c1e3ad164836570266870b6afdce`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:01 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:11:01 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:11:01 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:11:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d193ab4e64e82a9949c54da3545bdb0ef4dd2e8946e4f7c41f3e17f128a233`  
		Last Modified: Fri, 04 Dec 2026 01:11:23 GMT  
		Size: 156.6 MB (156572623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e72d6b8b260fe326f8bfc79eddefc665704ab9e3028b461454c967f3658c7a1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5774678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfc43983d3c1841fe95158fdb8c1878640b676c2d36cc891e3bd54b621f9a516`

```dockerfile
```

-	Layers:
	-	`sha256:94f5f9fbd254bfbdb8b19eb9bff01dc6fb4f2f498d4a16b72cf6e0bcf93aadea`  
		Last Modified: Fri, 04 Dec 2026 01:11:19 GMT  
		Size: 5.8 MB (5764649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1f8645ecfa23e5ac36f0a1190e3ccd4d8ec8233eba211c80517804ff4b4fc88`  
		Last Modified: Fri, 04 Dec 2026 01:11:19 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
