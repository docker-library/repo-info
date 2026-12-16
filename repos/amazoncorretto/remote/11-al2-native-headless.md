## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:9e672f8143372e071911c9708e3eb6e17a6f9e7de1d687ddaa5ea3ac1c69ce04
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:235150f09cb651cc9d208732e23986ddc9f5c5ee973a0fab84c4c26334c5fed4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217469371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b5fe79b6021f403121b6ed6d0a2711733cae28b7d05f41e9abb45c354131076`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:00 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:20:00 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:20:00 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:20:00 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51fc2574c53690a82989f067694323a329dc9cc4303d2be5b7212bafdb40fcac`  
		Last Modified: Wed, 16 Dec 2026 03:21:03 GMT  
		Size: 154.5 MB (154529702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b61cd0b964960412dd9f19bc7549e5cf716e061fd0dbae6c06eb49c4c1468083
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5757797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60fdfcc5c123d6b38c92f642ad97cfee21edd7986038b5800f188b1fd1a9a68c`

```dockerfile
```

-	Layers:
	-	`sha256:f754b2e8e36e9991820dc6f151d20283a09c71d3619feeea7ba5e6db0a0677a7`  
		Last Modified: Wed, 16 Dec 2026 03:20:59 GMT  
		Size: 5.7 MB (5748446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21be8211fa9696f0dc57c1757f8ff9653790fd62fbfa296bf8efeefd0905b627`  
		Last Modified: Wed, 16 Dec 2026 03:20:59 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3faf8b6b5a91611c3ef464a3446e955ec0b00d20ca18e2af6e39a6510e6a7eaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.5 MB (211489339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d366b167b2cec06f31b0dce76918bdb22a87033b0d8ac002c5b4bc52ccd5c75`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:50:51 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:50:51 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:50:51 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:50:51 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:50:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e7b1d7097ec918b47478f7a147b5c2041bddee045fca9f187756a4bee817963`  
		Last Modified: Wed, 16 Dec 2026 03:51:37 GMT  
		Size: 146.7 MB (146689878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9b1bd45cd02a5d44adc589a222752d10a633e468c15b0b7e3b28ac2bfd727726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5548891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65c60ebf4127f7d67f1fabe3ee6e7c952a90799bb741d9d8fddf42bb70cb538a`

```dockerfile
```

-	Layers:
	-	`sha256:1181fcf271e1f7452cd9f6a7e9d521f925e2940fda763573a4e2fff99e0ab5d2`  
		Last Modified: Wed, 16 Dec 2026 03:51:34 GMT  
		Size: 5.5 MB (5539460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f6374c38d0021e25aef68d2d606663db0b30f153a0b4e93f6480a53581d02ac`  
		Last Modified: Wed, 16 Dec 2026 03:51:33 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
