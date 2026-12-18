## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:050118cdf8f9a2f8aec311da4232e948fbf0af88ea41d1dc02190a77aa7495cc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:55fb46cd9339f731997c572fda5f44640c4a4cf9a85a6f793bd56123a2c3700c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150630000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:549d8fed1c995167a41d1477bd27a1a7689099a85c21ef054a2ae730060cd61a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:45 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:45 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:45 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:45 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1e2ac3879d266fe77af9aa6af99d05d238b8c49825fdbf6466b173fa6d9f855`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 87.7 MB (87694886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f056bf92eba42d524bca7aacebbcf9e46ba7a7bdeebacfd66d524602803a1bbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5726560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4bb88d3a69eb91f02b03bd4fe4deb05f968657f74508f736769b79a0c5b1ed6`

```dockerfile
```

-	Layers:
	-	`sha256:ddf05e7e1101407c9334b25bc8628c836620aa757c4a7c108ec2a79d71527bc8`  
		Last Modified: Thu, 17 Dec 2026 22:12:22 GMT  
		Size: 5.7 MB (5717209 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41a5a79e71cab142ac45397419f76f901b8d15a5c287625f65e1db8353ff9ca6`  
		Last Modified: Thu, 17 Dec 2026 22:12:21 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:33370ebe9d267839a077cd9b9c5d43f5412ec3209566d6d52e9ab4e931219f80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.7 MB (144736950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21ecb2f3f4febbe0c8512f30ebd6b95e11bb08974b07b362dd126cbe2a679a5c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:42 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:42 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:42 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d58feae1be4542ea83c0ba80936c0b5f3f23d7764742ef72ea91c4e3fd119b72`  
		Last Modified: Thu, 17 Dec 2026 22:12:28 GMT  
		Size: 79.9 MB (79942366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:aef4a98a763d61d27e69f3c4f65ea82d11414db69337fe0f0657705bfcdc59bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5498066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b92aae256ba1f4a5909b1da6cce6c5f04aefac8a4caed09a8bdf8ffb37c8d17`

```dockerfile
```

-	Layers:
	-	`sha256:03c61530c80c40bf265c22ba751337f371102c1863ea56bf49537c1c273aa310`  
		Last Modified: Thu, 17 Dec 2026 22:12:26 GMT  
		Size: 5.5 MB (5488634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11cd540363ed6674d454a262037732210fcfebc48b2e8b2569859ea4bad2fb2f`  
		Last Modified: Thu, 17 Dec 2026 22:12:26 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
