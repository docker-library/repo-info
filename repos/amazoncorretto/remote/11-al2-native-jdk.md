## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:a88155af59bac274842e9b01b8162b294a40d7cd868a7da211849d0983c32d0c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:41a13ceafe93c3eae8e6b5c016ce0f0a2c5d243eec7877e6b34edf43d25ce2ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224625815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e4565e03951d0928d79c7f051730c1015771f09a626066cf0a318053235aeac`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:25 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:11:25 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:11:25 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:25 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ba4def2a61b87670b548b4fdb952ecb1610a067ebebb6840b0c5d4b6f2e9c95`  
		Last Modified: Thu, 17 Dec 2026 22:12:06 GMT  
		Size: 161.7 MB (161690701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:96f6ea9fbe310f9f860cce6f2f53545a7c64017b050166b60afe1e20421f0c59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6109374 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecc0c0f76dd7dffb7b8e3351d1dab72d609336f5dad89482f6c27ca05e7e444d`

```dockerfile
```

-	Layers:
	-	`sha256:35e3c134a87beeadf0f04d9630ed0b74f4f3258b22e25324e2a7d1b3257101b1`  
		Last Modified: Thu, 17 Dec 2026 22:12:03 GMT  
		Size: 6.1 MB (6099927 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c50f436c84ff1e4e394c92f433fafcd62320420e614fe0f7d4c8d4d6c50816c2`  
		Last Modified: Thu, 17 Dec 2026 22:12:02 GMT  
		Size: 9.4 KB (9447 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:817418796e929d9a017d80bcc06011e72f09b8b7c054978b8e542a46e43121f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.6 MB (216581606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74ed5ae99ca4ac6fe04005b76052939bf68aa202ff2dbf7b82743d67b08d6235`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:02 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:11:02 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:11:02 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:02 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45b4ca0a6a01e247ded5c5ffd547d2431bd1f75950f176a7418a9f6f171f4ace`  
		Last Modified: Thu, 17 Dec 2026 22:11:48 GMT  
		Size: 151.8 MB (151787022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b4270b6024b68a2816e3d4ae7202ec6d3fa60d6ade228d1b1b1b6125f4870883
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5840659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e34572dfb3548d98100b84223d8c6d876e406e56dc44beea564822de683381b`

```dockerfile
```

-	Layers:
	-	`sha256:63b87eab9ce414875c0275b05ac74bd9a897ace6f3506c91dd6382b402fae191`  
		Last Modified: Thu, 17 Dec 2026 22:11:44 GMT  
		Size: 5.8 MB (5831131 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd3349f08a59c7b192cb733421b07df79caf5197bcdf91f03c521b2d199230eb`  
		Last Modified: Thu, 17 Dec 2026 22:11:44 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
