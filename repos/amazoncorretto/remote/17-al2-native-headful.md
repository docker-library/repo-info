## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:0a3d4ba0aab9d4d0f55326b7fcb26efa98a2998b1669fa1750539409df351eff
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e0c3d43bc1bdc9e87e611d0034ef4260d4f18422a0af9e2ba7378fdd73be6011
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154329071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adb6669733a279866416b054f0e342c7a03745987ac9af9744b90338c63948cc`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:40 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:40 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:11:18 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:11:18 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:11:18 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:11:18 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:11:18 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c27c9b8d4a98800393493b93478bfb244d1725f5b57ece545db395d2f07df9e9`  
		Last Modified: Fri, 04 Dec 2026 01:11:36 GMT  
		Size: 91.4 MB (91398460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5df14490c7d1c567f59665c54b77b4aea9a529ed155959b2a9ac06c2394a99c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5876257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c59012d9a7e40ee8fb6afaeecf2b528bdf89b99416218fe581948bc5df05572`

```dockerfile
```

-	Layers:
	-	`sha256:269661f3ebbcb1efbf3f10420c3a22c782a006d77f22c814991437b8edb9ee7a`  
		Last Modified: Fri, 04 Dec 2026 01:11:34 GMT  
		Size: 5.9 MB (5866778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f498154ed390471fbef15709088a2b04b03e6577d8aa990f8a471608c92230a1`  
		Last Modified: Fri, 04 Dec 2026 01:11:34 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:1eb34c01e1afab5e23d2269a256c8db86a7f004f5b82af70f89c5f9a7c687de3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146877639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:948bb98919ce892e6c0fcc3c73c271240b1b357458dafb652f5346b83594a081`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:55 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:54 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:54 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:54 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 01:10:54 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0495157da89dabebea6cb502b4ad3921b2c278fee18b918efc6b3d2ee25faea8`  
		Last Modified: Fri, 04 Dec 2026 01:11:12 GMT  
		Size: 82.1 MB (82100986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:597961f99b0d8b6c8bd3f22d20cf41170460df9447f8849763ae4850397398d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5668081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:225203d9a962dc3d9a4aa1b98324c749b1d52b5d101b1650dbbd4ed22554db6f`

```dockerfile
```

-	Layers:
	-	`sha256:38efce022b956f94fe2328f285798f16774fddc481ba0426f1b8362c831e1d4e`  
		Last Modified: Fri, 04 Dec 2026 01:11:10 GMT  
		Size: 5.7 MB (5658522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ede230cc48d2ef586b3c03f45ddd9a28f9a8811a8d328544139d8280cd365bd9`  
		Last Modified: Fri, 04 Dec 2026 01:11:09 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
