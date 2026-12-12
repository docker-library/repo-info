## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:c7b8ddf6fea82fcb2a1c92e5d95dd856b5d73da9d0abb1fb10861667ba150422
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cca1df61ea8868d53afcc52e66998fe46cde0592188e5f20b0b2a3d04cc8e4e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.5 MB (217469125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03115ca23fdcc144e2978f88f4b17873756229027e4b7d91b30d73f6e388a034`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:21 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:21 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:21 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:09:21 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a48c84ca9aff04829099527d180c53c280a782ffa70b249f64b82c151eeeb17e`  
		Last Modified: Sat, 12 Dec 2026 00:09:41 GMT  
		Size: 154.5 MB (154529456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:99937f0ddcb1f03a20e96d7d080598d73b28a765ef6baf53fba64a8747c902fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5692788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9aa26b4d79349de9c0decbf03107eed2bd65c7eb4e10d3602820bb95825ca991`

```dockerfile
```

-	Layers:
	-	`sha256:fdc2194adbe0249e156b50a8d548ac23d6c5d6678497bdc5d4f89aa8b3dd47e4`  
		Last Modified: Sat, 12 Dec 2026 00:09:38 GMT  
		Size: 5.7 MB (5683438 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f46fe162b7ee647f0e98762f2044fd6a81d2355d13dc85cc80da4c0266a68e9`  
		Last Modified: Sat, 12 Dec 2026 00:09:38 GMT  
		Size: 9.3 KB (9350 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:41636703b66006c9f0e00cbd32cc0e4fb53f112cd0acd621df9e6b1fcc06ac3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.5 MB (211489388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acac8d1ff6f9d39dd893c41fd9a88a7f80191fdae855a3d98632f72eb0262f57`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:14 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:10:14 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:10:14 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:14 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3671d1a06b51d34d7f286d8abd914c51a33e91152512713d40acf7160f254f76`  
		Last Modified: Sat, 12 Dec 2026 00:10:34 GMT  
		Size: 146.7 MB (146689927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c270d18dff168b76adb04dac602a8ac3f7c2783a6704083f483946f14342a02e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5511335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5334abf199e5d082ea563e629a9ffc6197202a38a9ee8a59abe2e5f99582a11`

```dockerfile
```

-	Layers:
	-	`sha256:593ad07bb10be79df3c452b46331c82684a91b08065722bd7e9035aa90b4bf0f`  
		Last Modified: Sat, 12 Dec 2026 00:10:31 GMT  
		Size: 5.5 MB (5501904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c150e99aadd2ae57a10988c4077cdf181dbfca9da407d0c15c6443dd22abb6f`  
		Last Modified: Sat, 12 Dec 2026 00:10:30 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
