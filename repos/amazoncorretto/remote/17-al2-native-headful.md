## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:50ffcaf5879fbb8cd0d61b253c30a92c8ef903067987de098933bcb18735cb28
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b9214390ffe81c0d6b815413019fb9634906e25fff8c5fc296f85261502b2c8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154329260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3232330adba9457ae5b2829759288ca6c8c635da5345aed89050097e4b141a01`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:00 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:11:00 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:11:00 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:11:00 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e5ad983cd57b87ce50854f7a8e823a5515b6da8238f69b81aefaae90072185`  
		Last Modified: Fri, 04 Dec 2026 03:11:19 GMT  
		Size: 91.4 MB (91398649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6759557b953181f4a0920a61faf5e2345b5c39c5a64472c192ac41a7af4c74c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5876257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7494ca0cc80eccd81fdcb4f064663a62b18787f5864eb4802dc4953487f8846c`

```dockerfile
```

-	Layers:
	-	`sha256:791dda5b4516297961beecd4dd47607e055e35048fc1ec8cb654ed57eba82a40`  
		Last Modified: Fri, 04 Dec 2026 03:11:17 GMT  
		Size: 5.9 MB (5866778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1eb83754fa62b5902ade1fe9f80375ac8d39c7122844ab446dfd5b48bbc86b43`  
		Last Modified: Fri, 04 Dec 2026 03:11:17 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:bbd8ce44e044232706161440d9372be71fb970ce51f9d79da8813006b3b65e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146877777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e78d4c84fd8b26a31dbbd3ed1d35fb68be14265cc997706a8b315db2d2614d50`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:42 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:42 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:42 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f61c4d3414fae4fd60db290346ca423060ec54f089952a569d7e99fe0181705`  
		Last Modified: Fri, 04 Dec 2026 03:10:59 GMT  
		Size: 82.1 MB (82101124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:3715de46795e29d3c95a084cf7d6e98e2b51f7bfac7a3b6e3a9715ffb988b844
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5668081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3399b92a694ffb6bdfc1bed292cde14b06663bb46288d468f34fc921f31b6692`

```dockerfile
```

-	Layers:
	-	`sha256:969b50768c79f20fb1e89712ecdab1a3b40bfcaccb02c24bffa1832350fe38ae`  
		Last Modified: Fri, 04 Dec 2026 03:10:57 GMT  
		Size: 5.7 MB (5658522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1c09cd36c12092e54882a3b6a244baf6010136e294be7a5755223503d7c07bf`  
		Last Modified: Fri, 04 Dec 2026 03:10:57 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
