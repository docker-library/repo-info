## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:ab4765c5382d42131fcb91a023ad2814f18ebb29154a9a99c6ed16003a835468
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b880bbdf555ff79d8f496bfb1537453bee4cecc408ca19676fcf2a3b094bcb3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138124059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a8d56d313a0ec087a752570c33d7b93b0f3cb87c87a2e834ae391e65a179767`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:35 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:35 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:18:35 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12fc0889330c36a8ce30f6e38afc7303de04337639032f0c0e923c1615728bea`  
		Last Modified: Wed, 16 Dec 2026 03:19:23 GMT  
		Size: 75.2 MB (75184390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ef9b3e8301d4965afd50d0a1a79fffc20f00e4e338a26014cf1a8e04f650dc06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.4 MB (6412041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c4d2941b87c9c79549074cea5d43112e44d33423b57af1fc9c52138acf295d4`

```dockerfile
```

-	Layers:
	-	`sha256:5475a2df336cf3b787a413dbe45405a3d20c4d4b59baa4d57cba822e1256767a`  
		Last Modified: Wed, 16 Dec 2026 03:19:18 GMT  
		Size: 6.4 MB (6402204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:113c2000808dd921c77d88007928a0ba5a863a71b904b2ff99699ec8a5b972e7`  
		Last Modified: Wed, 16 Dec 2026 03:19:17 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:aa6a0be5a411e87e40d5484cc8a79e5c8c0de3cb8b7e70a8bf1a90e660d21355
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.8 MB (132799762 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be1079fba82f5d322fa30efe13106b58d22ed27f2b1f861a23cd2202b60efe06`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:51 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:51 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:49:51 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08d7f6d4703471600b7edd9e46e93c8bcca9fc5e447cbf696a5477812b1c2115`  
		Last Modified: Wed, 16 Dec 2026 03:50:32 GMT  
		Size: 68.0 MB (68000301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e8113447f7980384e42d954cf391531d11244a5755adaaf61d4cf605509c6001
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.2 MB (6198472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cc40a252149fa75c39fd604dcc3855e81e8f005158e875ee9982e75360b2b34`

```dockerfile
```

-	Layers:
	-	`sha256:08eac70481891d5a48fd252b91b30f9ecf19fd64aeca82bd80285e166602d9f4`  
		Last Modified: Wed, 16 Dec 2026 03:50:30 GMT  
		Size: 6.2 MB (6188555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a99905d15eb5f3a0375db755ded02bce8f8e415bbea08d6ae4e5d18ee6e0d90`  
		Last Modified: Wed, 16 Dec 2026 03:50:30 GMT  
		Size: 9.9 KB (9917 bytes)  
		MIME: application/vnd.in-toto+json
