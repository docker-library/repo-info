## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:2fbe82f617eb73c701640f378aa143ede2f514e080977454cb2a2ef18f37d2f0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0c2c60ac25caf539463dc82c3367c07d6953f03785f9fc9e50054b608b493a21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.1 MB (229059976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b9d01e8e5b505519094add19a6ca04be4d28ddb81a6d4dfd09cd0deb03b5f87`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:17 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:17 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:17 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:17 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23da8ba300db8248ccef6a565557398b7d7f83ffa97a63f7029ac782081dd8a7`  
		Last Modified: Sat, 12 Dec 2026 00:10:39 GMT  
		Size: 166.1 MB (166120307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:dfbd9f6b8360b16b233f20cf3a2fe9a7d96c0f1a3b8f80934916a69934920239
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5982729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2697f20184d61a801969ac18a53c0ae2418233c7b3bd690d837cb824fc22af66`

```dockerfile
```

-	Layers:
	-	`sha256:d786d4b186c4576a709d46da24d7ca1a5bf833f264f522981cd08e2471258a5a`  
		Last Modified: Sat, 12 Dec 2026 00:10:36 GMT  
		Size: 6.0 MB (5972780 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54e84e6d9b409eb4fb5e51f33c3b7767d7f454140191f900d9b691cdabe7039c`  
		Last Modified: Sat, 12 Dec 2026 00:10:35 GMT  
		Size: 9.9 KB (9949 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dbd92c7493e5404c9a2a90cee8b87d3f3da83a614fe676d884705d4f0f64969f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.4 MB (221385086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa1dfd5fda29b783b8d6c4dbb54b47e667ea3731e7198c9ad3f88120dd0df89d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:02 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:11:02 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:11:02 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:11:02 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81f330af1cff4b90aa5e86131bddb3d029b3967527ba826600014202b1088a4e`  
		Last Modified: Sat, 12 Dec 2026 00:11:23 GMT  
		Size: 156.6 MB (156585625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f2b15a1163ab1f824a1c323e9229052126d5b6b033af1cd6275bfcd494dea83f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5774678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d464d9854d0d1ac70ff888e656a0935f611c82b1863b3efafdece167de85655`

```dockerfile
```

-	Layers:
	-	`sha256:6760cea1a481936fddd7d989d4ee84235b883e20c24b27dd6c4d8ef136362ed6`  
		Last Modified: Sat, 12 Dec 2026 00:11:20 GMT  
		Size: 5.8 MB (5764649 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a12facd8373f6fa2ff77ee07333b0a85cb5986768f35d05df3204814dba6c391`  
		Last Modified: Sat, 12 Dec 2026 00:11:20 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
