## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:32e9a8c2625fa3d08f70db6ba966c63e2d1576672a59cc1802155c9b4397a9e1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fcdab993ec33830d918d945b4df872e4c9fdfdffd8eaa3a65c60af8f44b8cb5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.0 MB (228997286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9c6301801cb6007172fe552870ea4a1cf574679505db072f967637d4d36cf31`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:35 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:35 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:35 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50ea73088e06dd173362d10b01b707cdc489f136b72dc37308765228f75d7f03`  
		Last Modified: Wed, 09 Dec 2026 22:11:58 GMT  
		Size: 166.1 MB (166058732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:6d7bc80d4622ccf743896d340e84e1f313203259ad53f0beb51bf493c08403c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5982726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0964b0f367cb204bf67bfdee286128b7dfcaffb27a6bc19a6cfe0518024eba72`

```dockerfile
```

-	Layers:
	-	`sha256:2cc183d5d347f7f7f49fa8b7536b9e51f4888eb74fb3f39a5a981a5b6304862f`  
		Last Modified: Wed, 09 Dec 2026 22:11:54 GMT  
		Size: 6.0 MB (5972778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e38c21d0a3d829c8835ea661e0d91dbd854372b8fb129eddab1bb88836378b5`  
		Last Modified: Wed, 09 Dec 2026 22:11:54 GMT  
		Size: 9.9 KB (9948 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e7616fe605e2905e421033f8acb04a70dfeb27fe84d55b7f41ab4f15a750b3d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.4 MB (221355961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:888d26c11d801694bfee8e61ffa888fba75d317375222c8bf1ef2f99ea2fba19`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:13 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:13 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:13 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:13 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed03ab0409cf3d6462774dc050929773690104801305e9627ece69f4bcbcfbc5`  
		Last Modified: Wed, 09 Dec 2026 22:11:35 GMT  
		Size: 156.6 MB (156568481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2c38b7ec996c857477529fc0edd93407b64889fee979185bd86403caf5370387
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5774678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2e84893ee7c32777505b03d38d304fa7727e6b19aa5eecd450d7904fc4144af`

```dockerfile
```

-	Layers:
	-	`sha256:3d0a6988231b838d3b6c449ac0f6a2e8106035c9f76814efef64bcd36846787e`  
		Last Modified: Wed, 09 Dec 2026 22:11:32 GMT  
		Size: 5.8 MB (5764649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e7de5679897001c07d1bd3d17f726e906f953d27fdc16484a06ee1d5bb67014b`  
		Last Modified: Wed, 09 Dec 2026 22:11:32 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
