## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:2e72007abb088625856e91887634bcc758e63dd36f8ddb795e7750d8a608be6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:5ff0688d0e218f70a99e64c20037db62e5e443979f8bb25dc84a39eedf6d76ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138129249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1654e547ba58bdc46f07a39bdc7feb39266bc710635ef16e994946dd07c08d28`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:44 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:44 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:09:44 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97abd1fe4bfe274a7b80c7498833ac375a7266ab50647b05dee437828d8375cc`  
		Last Modified: Wed, 09 Dec 2026 22:09:59 GMT  
		Size: 75.2 MB (75190695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4a616d382d48153a9a211bf7e9bac6c340ec6a80b146bab40f95e1872c10f3cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6333272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da624ad18458cb271a42aa7421162357f722f743cdd50d4d7d9b47cd11ffe9b9`

```dockerfile
```

-	Layers:
	-	`sha256:0691ea721d8faab3b49d2dda2ce45e186c55d9135a7af523c2646d39e3a794a5`  
		Last Modified: Wed, 09 Dec 2026 22:09:57 GMT  
		Size: 6.3 MB (6323435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a96823f842daf50cef5a8d205c9cc8e145f9d3fde8a7277543ed03dbd4e897e6`  
		Last Modified: Wed, 09 Dec 2026 22:09:56 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:aa96ba22689af0b76344105cff25b0b69ef258b0e62b3af61f45c6d0dd8df6fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.8 MB (132778752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a0f8c3c6a7ce9da455f35a7545e0b85022ce1bfbd5026e97ae26b961ea39a11`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:48 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:48 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:09:48 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:246d8eacd841108eca99c7b9ff8fa10b3a641ddcdef759f3ab990c57e6dcf03c`  
		Last Modified: Wed, 09 Dec 2026 22:10:04 GMT  
		Size: 68.0 MB (67991272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:da0d1f5f4c755cd05c3e3d510423bc0b71e04ccc894efce3f380044417d594b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6135853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02a6aea7816e05e9775a73b4a4633e28ef380ae7e4e4ca8c216108187f1721dc`

```dockerfile
```

-	Layers:
	-	`sha256:539c35ad50c14a19ffd1f60a8be5749e7c50caf57b6f97fc4aacc2d944624ceb`  
		Last Modified: Wed, 09 Dec 2026 22:10:03 GMT  
		Size: 6.1 MB (6125937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1477c43772e81cbccec91e63ba3fd24fc9b04df8350e66781b9490e03e0d3cec`  
		Last Modified: Wed, 09 Dec 2026 22:10:02 GMT  
		Size: 9.9 KB (9916 bytes)  
		MIME: application/vnd.in-toto+json
