## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:cb4638d29bcc8833b5a452abb53d3293ce7c8be5847f3c0fc776a2dbceadf99e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:57ee3a47c612bffe16137b2108eb8f88b6456ad128218fce2b5f774545b83118
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123475910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d1b881255867bc61c5cd6b45d698e67a410c8e99133151fb84607de152bce78`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:11 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:10:11 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:10:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:298c0f3546647eb43c26d7615b0219debdc91a8cd10c88f604d8bea57db370d4`  
		Last Modified: Thu, 17 Dec 2026 22:10:54 GMT  
		Size: 60.5 MB (60540796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8502827124c4c6c06f161cbcf7ca352fb2013e8851aac9af5f809b4860fd2b0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5936710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8764a4a2da5fe48b996eabcf4e8fcf6e3dfa944f5c5733079185b42ef3c97b14`

```dockerfile
```

-	Layers:
	-	`sha256:492fd30766a3c836221f9dee2815e4f72e5b0f18e11e0013756ab9f134136b80`  
		Last Modified: Thu, 17 Dec 2026 22:10:53 GMT  
		Size: 5.9 MB (5926910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a58572de58a495c481e724002462ce356dfa475ec6ab89476ff1c20b12a57360`  
		Last Modified: Thu, 17 Dec 2026 22:10:52 GMT  
		Size: 9.8 KB (9800 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3fa0830101348b433e7fba0474aef379761f7e9bbcecf49ca98c0ece08c839f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118069056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d985d0d91634480b72fda982f937c612031bc8dcc4ab23debd8e83bc08793ef`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:48 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:48 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:09:48 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afde751a7c84bc310437c60841aa9b58423a44bb83de18ffc4a2b4074f4b7172`  
		Last Modified: Thu, 17 Dec 2026 22:10:29 GMT  
		Size: 53.3 MB (53274472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:31cd18e6cc77bee6defecea47fbd6bbc32c2ba6b882e47d5185fec00aa8b74ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5722608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16ec5f71f17c31ab1b6de7cc408fcacaa9d894d4028a33be847d9563ff0ffc1a`

```dockerfile
```

-	Layers:
	-	`sha256:75c041f974051b4a83010ba1418fd612c6a95a6e4999127d06a99f365deb111a`  
		Last Modified: Thu, 17 Dec 2026 22:10:27 GMT  
		Size: 5.7 MB (5712728 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cc28ef151f5749112ee1f0d120299b4ec3bb07504bf9092a66057332b6c88e31`  
		Last Modified: Thu, 17 Dec 2026 22:10:27 GMT  
		Size: 9.9 KB (9880 bytes)  
		MIME: application/vnd.in-toto+json
