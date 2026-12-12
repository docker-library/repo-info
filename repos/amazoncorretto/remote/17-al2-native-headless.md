## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:71f8cf2f6333e63e3b76acf6885e4ff2d5d0affe54d5ef81e743654e879b2f16
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:430a2b4e0a393b2935db281233f9bb8d610109bceb95eda354347433b5330d21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150717586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1d384e3e06ff119db1feeb632633d1e01061760dc06acc274534e1cdadda3b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:48 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:48 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:09:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:685621a0f7f4a396298e8a3f93ec091450d25208577f3697b911eeb7ec02d2a6`  
		Last Modified: Sat, 12 Dec 2026 00:10:06 GMT  
		Size: 87.8 MB (87777917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e098a0d26f2f3ffcc6ad14972c590fdd9a10b6b8702dc98d85de475d7a396a88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5642070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f127ce17145ecfbb836dfd4a00ab8afb066b825f9d16fe3a60169e66914cb5f9`

```dockerfile
```

-	Layers:
	-	`sha256:b498b0ca7b9f8ddc3b9a496217347bb2e0ca3dbdefe630387b8adc743cb53ced`  
		Last Modified: Sat, 12 Dec 2026 00:10:04 GMT  
		Size: 5.6 MB (5632719 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f52a2a312edea2384d3a20667748b1cb4775be4cf2c45ee30c2621a1fe264df5`  
		Last Modified: Sat, 12 Dec 2026 00:10:04 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b3f141ce1cc1e582551ceb96bd31d442784bb9c06ace8e273ccd491d3d295f70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144764541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ae64b39e1006c2f8e8a487fe123bdb2716c5f7738d44b26f8e1677fbbcb78db`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:48 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:48 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65846c835da779a299c531b228c588b6aff556245d413c94d6f3d068c2c61dcf`  
		Last Modified: Sat, 12 Dec 2026 00:11:06 GMT  
		Size: 80.0 MB (79965080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:cf7f17ff71927a6da2e01f5689eae965960d394f177e60b5f08dc5233d48698f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5458426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e076cba74be6ec492aff629e801568b17bd820d5d29b00ce1d8bc7561304723`

```dockerfile
```

-	Layers:
	-	`sha256:e9ac86ae413c8648c1f2e8a628225ccafc4363723aff33f1822a1e884a6c0bbb`  
		Last Modified: Sat, 12 Dec 2026 00:11:04 GMT  
		Size: 5.4 MB (5448994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94c9a25fb7998e15ed98c5ec5572e2872009709cf47566997f48e45cf8ed028c`  
		Last Modified: Sat, 12 Dec 2026 00:11:03 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
