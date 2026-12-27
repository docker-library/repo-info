## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:4979c73ee8081862356eb30edd29f10f363009e05ad5a75e6f3df5c953c7ba75
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ef4ffcf39e69aa24990cd87d00ae5061b5b7dff08e366ebf1ab607851451ba74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138126693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04d36dec82f8ffbaf0b3fb58c31d86bb6ad3f14b27981d54357faa3c09d2160a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:37 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:20:37 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e73a2ef443cf0d310edadcac835ec0e311478bc40d5ba80741028c20977d81cf`  
		Last Modified: Sat, 26 Dec 2026 23:21:16 GMT  
		Size: 75.2 MB (75178659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4bfc7aa902f226aa056dd6411124640b3f78803d62dd48c3de84131ed7341027
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6412043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea087ff8891958410952b0c1bb92eb6374bb325eb512fc55ed2f090aff8c11f8`

```dockerfile
```

-	Layers:
	-	`sha256:df51416ee7cc50ce4c3c35fd97c35f302c8a991c773ebcdbe5a2add6df86d890`  
		Last Modified: Sat, 26 Dec 2026 23:21:14 GMT  
		Size: 6.4 MB (6402206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d9611b0eeb76fc265240b9488e22cbcacc706badbe8171dc3177817f4c25eba`  
		Last Modified: Sat, 26 Dec 2026 23:21:13 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:222301a67fd0756c67d6c5da821f25caa066bb25f503f4e70936d9373a7c0c3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.8 MB (132756868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1ce5634e1d9c4d77118f04ab7f2db8d10b90ecfae0b52be411f71dad380d265`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:12 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:27:12 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:27:12 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2b24842dc110092f7a4d3be0bf4efab6260273eddf29b07e90e301c503fa680`  
		Last Modified: Sat, 26 Dec 2026 23:27:54 GMT  
		Size: 68.0 MB (67972950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:cec90e559eee40a7c6a110379503f4421b0543ad609271c31c19f7810a303f2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6198473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:961fd4aa477fb5e05a376d7316723b83d4c39aa3ee4c96af08d52636ac36c56f`

```dockerfile
```

-	Layers:
	-	`sha256:f437a7c37631e1c026e2724dcacd90862a9426a4009bb4e20d3b89ce4c320d95`  
		Last Modified: Sat, 26 Dec 2026 23:27:52 GMT  
		Size: 6.2 MB (6188557 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1dcd277d910758f918f5e17fdd7449d0bfba501b0c69d0e6326f76aa04e86b2`  
		Last Modified: Sat, 26 Dec 2026 23:27:51 GMT  
		Size: 9.9 KB (9916 bytes)  
		MIME: application/vnd.in-toto+json
