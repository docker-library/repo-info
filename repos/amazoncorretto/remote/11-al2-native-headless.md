## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:dea3d3858fe1b3353a6aa3d799099ce34782bab85330b7021857c8d1e0152949
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:f339f1535d4d5fa9afe40a6de77a096393d61b262dbdcd7d582c288b745bac55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.3 MB (217342551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d33e8874d8c04700a3f06a20746a35ba093d28da2629b5e5dffc443c0e7d03e6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:34 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:34 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:34 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c38d100b09ec50bdfff643a82b448d9d52dc5de1855d37cbbb494f658f50ab89`  
		Last Modified: Fri, 04 Dec 2026 01:10:53 GMT  
		Size: 154.4 MB (154411940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2e3a35a0491f3fc436f72c2b82532b7c880089062901533e6c20d1668eb960df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5692787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77f5590c5a005bef428c2539b2c8c0d1c9b1f9fbcdbecd3f0be6b81fdada9062`

```dockerfile
```

-	Layers:
	-	`sha256:73dac90db770b9db6fdb1a76961cb2c5222e4bb9e4251dc93114aca1a7cac949`  
		Last Modified: Fri, 04 Dec 2026 01:10:50 GMT  
		Size: 5.7 MB (5683436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a229401a0d6a1109ab08c8b044074f932dabb8de559f5851f57281a80b2cf29b`  
		Last Modified: Fri, 04 Dec 2026 01:10:50 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:52eec840f9c087e8196cfedb49d5c1a7767ab6751140beb572a5c79009727c7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.4 MB (211442124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43a4644ae6b9febfc98a37bbc87b29b5d59b08aec1a750a93be62536ddab30d4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:10 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 01:10:10 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 01:10:10 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1655f23c83b2d6e476e96f3cad4fd45dd625782de9036376530669a1985296e2`  
		Last Modified: Fri, 04 Dec 2026 01:10:31 GMT  
		Size: 146.7 MB (146665471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:671d1986a8ab3657151a8ba65d3e462eb53c919c6b0e3ce26357716b06fdd656
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5511335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e2a3763a0315cea1d5ae6333d58b89cec92858b56bec174fe2bff0f282b4d13`

```dockerfile
```

-	Layers:
	-	`sha256:261a34ecd4fc555a48f57f4b40fc1084e99f7a5ca97bbf4f6397d7da5348ebad`  
		Last Modified: Fri, 04 Dec 2026 01:10:28 GMT  
		Size: 5.5 MB (5501904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:38906bf9ecf8da15c00868b9541c503a576a803f0720dd2dbe59861ad284ace9`  
		Last Modified: Fri, 04 Dec 2026 01:10:28 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
