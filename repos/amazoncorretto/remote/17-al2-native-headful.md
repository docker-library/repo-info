## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:d0b5927e3bb25fae291aa8c4917ae62fb4aa3949f1ccfda82ee54c2cc0c5f54b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:296f64851b4ae2670f22ec2386e1da1f4aa13f09878322ca51f4c52ed799497f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154319010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78f4b6832d138c7e447d89b13e452818af9b9b0c174ef39fa21f2bb8d51a3826`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:53 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:53 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:53 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8148301c31a8f664ca15262f1d20aa6d4b91871934053af3326da7148de306a`  
		Last Modified: Thu, 17 Dec 2026 22:12:40 GMT  
		Size: 91.4 MB (91383896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b26d6bee0a6641c25831080ec08d6f4d0ec664ddc09e6f04bec199415184be2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5980964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c17fc5db6390b6b428f0ec2f068503e18205dc964bfcb4b43dcc41c322f37fd`

```dockerfile
```

-	Layers:
	-	`sha256:fa2425263a31b12d563d7b9157d96b5dc6a187bfeaf4ed6f5680469fa1218b1a`  
		Last Modified: Thu, 17 Dec 2026 22:12:38 GMT  
		Size: 6.0 MB (5971486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91828cf88dde4e2cde4faa85622ae489ebe108cab018966219adf3a70dcb1c4a`  
		Last Modified: Thu, 17 Dec 2026 22:12:38 GMT  
		Size: 9.5 KB (9478 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a32d2aa1d432be6676ff43032e024bfeae475638b337175997748804505cac45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146915773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1792b794ce872b3752c355a984e6f82945a94c890fb71a7409efad704eda84c6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:02 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:12:02 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:12:02 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:12:02 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc836c40f399a740d68e63e75ab7e8e4e2b3ad5268dddb86113a2eaaf27ca4c7`  
		Last Modified: Thu, 17 Dec 2026 22:12:46 GMT  
		Size: 82.1 MB (82121189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4448fa77b4a1a6a9224cf9f25a3aebf138d4a4665ce355087ba8be2bc513fe35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5711279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28ce565bb8100d1e87715b745aa439eb1789cd8ba5724d0f071a101fd4551405`

```dockerfile
```

-	Layers:
	-	`sha256:e4bffece2b6e8a4dd1372d6d67dc868e7b83e58dede54b05fdc8f0f69f30e4e9`  
		Last Modified: Thu, 17 Dec 2026 22:12:44 GMT  
		Size: 5.7 MB (5701720 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f528d1eef8b812732a3e3cdbb1799ffa8ce101a474983dd4356927405c22fceb`  
		Last Modified: Thu, 17 Dec 2026 22:12:43 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
