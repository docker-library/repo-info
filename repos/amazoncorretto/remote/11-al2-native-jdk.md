## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:9486e87acb487de914d2f01746caf34452a5ee9b197c7c118713a0242f77df5d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:068b58a4729ef12c1bc961da125cf3211d4e103a0ec8fbc646711b40813b0174
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.7 MB (224736965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87a519b02734403d09d21f2267a70663b31a0371e643311298ce624b27b1a6e8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:25 GMT
ARG version=11.0.33.1.1-1
# Wed, 16 Dec 2026 03:20:25 GMT
ARG resource_version=11.0.33.1.1
# Wed, 16 Dec 2026 03:20:25 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:20:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f98dff498a8b31e5311fd08e2e43f4544d9f9efff324aa2f976c98c7acc9928`  
		Last Modified: Wed, 16 Dec 2026 03:21:05 GMT  
		Size: 161.8 MB (161797296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c887391bf50e638cc8df504d03318ad21500b35bff7c19b69c4473220dfe3378
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6109375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:430cdcf9d7bd34228290c9d9493249a816adb9caa6b26112250241c7b7245507`

```dockerfile
```

-	Layers:
	-	`sha256:3ae784997eb37df288f8c9ed19b9071d1ad852dde23839605915df9941dad7c8`  
		Last Modified: Wed, 16 Dec 2026 03:21:02 GMT  
		Size: 6.1 MB (6099927 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f633918288bb1c36d458ccb4d6f9e98be9a212388e3a46a9b62baa58404ba692`  
		Last Modified: Wed, 16 Dec 2026 03:21:02 GMT  
		Size: 9.4 KB (9448 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:01e075046805d7a60aa7b39c51181e056c014b59b9f8c841161a533a6ced7dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.6 MB (216594486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:374340af24d120d5bbba851babc8111351cdc68adc2cd89cfeab780aec34789d`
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
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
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
	-	`sha256:a98b55f4db203169172b85b11b6d8d26b9a2d355d818d7814d60aacd45a5e719`  
		Last Modified: Wed, 16 Dec 2026 03:51:42 GMT  
		Size: 151.8 MB (151795025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:973261220b44d5c7bce0ff19fbeae26d4492bdc48c3a1a8ea3588b80aa44da46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5840655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2af1a8b41adba4af81c09cc6e06fab49b56072602f05598281c2a4ae784a7a29`

```dockerfile
```

-	Layers:
	-	`sha256:bcffb87ab43867b1217625633dcef93b7ad609d08b402c842843ff441b536cc8`  
		Last Modified: Wed, 16 Dec 2026 03:51:39 GMT  
		Size: 5.8 MB (5831129 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2999849617c631eb347b19a2517bb27b9d7c8505d3acd254eb33fc396c2fa73d`  
		Last Modified: Wed, 16 Dec 2026 03:51:39 GMT  
		Size: 9.5 KB (9526 bytes)  
		MIME: application/vnd.in-toto+json
