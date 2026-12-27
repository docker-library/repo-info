## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:e34329ab8905bf81ce8e4b7c605944be20c2ff02a3db4087ba35c4fa529ba7b8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:48eef278348ffbb55401beeacc6730af12a38df46d8212e4beb04ce746cf86ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150655763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbf61daead817deaaf2fb745617fe0300761ed985cf9bcdc127fc4575faf314c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:39 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:39 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:22:39 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0e5dd1a6352af01161441f5c4af258186aa4bf8cdf7409b2359c4eac1729e41`  
		Last Modified: Sat, 26 Dec 2026 23:23:19 GMT  
		Size: 87.7 MB (87707729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5319e2d96d17d564a41b41a9926510cf494c492a89a8156a07c8b9e02a4c5286
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5726561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2d1f23e8d25d16e8d160fa13f37be6f2a1a56e721fc648545dd571d4c29095e`

```dockerfile
```

-	Layers:
	-	`sha256:849f43c0ba5e8b0f60216658fb0869936c6eb58b282e110f8c8122f0736989fd`  
		Last Modified: Sat, 26 Dec 2026 23:23:17 GMT  
		Size: 5.7 MB (5717209 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86857b2cd03e83dd1d919c1bdf84df67253248a2005ecf813f388307c832abd4`  
		Last Modified: Sat, 26 Dec 2026 23:23:16 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:84947f5b008e2da1b60424f7995045bf7b8aaabcc6ead5e456623538f270c001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.7 MB (144712576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5991db231c94384d649de425fef18c84eac30ddb013234f2b5f3a39a7ecb6be`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:10 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:29:10 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:29:10 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:29:10 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc68ebc107f42845482720b8d1ccca4e7db52f02b9448796952f0b7f253e0530`  
		Last Modified: Sat, 26 Dec 2026 23:29:53 GMT  
		Size: 79.9 MB (79928658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0476be3732678311440d5ec85dbb89309fd2f0e8f19f34bc6c0283b52f251b0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5498066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdba75c05502c7a45b794b016902a340ec18ce618663cf60584d873ffa38b1f8`

```dockerfile
```

-	Layers:
	-	`sha256:d028e426339cdba3d5433fc5b16f45e355e451cd8e01867dab0c332bb56f4a9d`  
		Last Modified: Sat, 26 Dec 2026 23:29:52 GMT  
		Size: 5.5 MB (5488634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3da7eb809ff6c057c897bf175ec34ad2b391254ee52aa9ca9bd475d583457c0`  
		Last Modified: Sat, 26 Dec 2026 23:29:51 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
