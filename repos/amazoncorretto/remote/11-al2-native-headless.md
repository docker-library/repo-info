## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:0ba722b06a11edc028cd5e905bdfb4ccf91f8d27ecb43b7df28ff73a50d312d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:12afee96680e77dff533497bb8c519294725f21d75d38f2169cbca7a0a876f99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.3 MB (217342529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b495ae94d534bc8d1dc054ec60b4486de89fdd0000f529672a64b231226a6457`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:05 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:10:05 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:10:05 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:05 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:685638135b66aeadba892f229b8a830b453181765a2904f556c1c6193351f58d`  
		Last Modified: Fri, 04 Dec 2026 03:10:24 GMT  
		Size: 154.4 MB (154411918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:597642fda3b5992c4e722a5e78f076b43bf721597d53861718a29a9eb42afe14
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5692787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:156e45dba6b9d01b4ce76fe0b57bb3c0848bb73028d9581ef0825955f9cf44bc`

```dockerfile
```

-	Layers:
	-	`sha256:7aef97474c5c5381d76135136b9b8a229d26ec18df4364f47fbb541e88411f09`  
		Last Modified: Fri, 04 Dec 2026 03:10:21 GMT  
		Size: 5.7 MB (5683436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b07baac64a2c0229d69da0a5b0335b139ec6291f2662b1f5ab2df70404ef903`  
		Last Modified: Fri, 04 Dec 2026 03:10:21 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:3ca86f236ee7e13630ebb6d98417c2f411eb04886e18b79cf6b4c0d31168d72d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.4 MB (211442254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea9bb6ffccaf0157c4b3353ae85e2c397346ac2cd649c6568807ec30626f70fa`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:58 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:58 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:58 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:09:58 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d957beb76d75d6aea6e164d7c3bb4727a7fe554f89ff5513126b8b80ab1b5d36`  
		Last Modified: Fri, 04 Dec 2026 03:10:19 GMT  
		Size: 146.7 MB (146665601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:eb0e00054dd4187bae1b9ff09aea8c55035ac84a000d3b2e039d8bd1ed9696b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5511333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec0ab3c89160aa7d96d8735ea3c8cd6635ca4cdbc4dd6d8021c88e911de925ac`

```dockerfile
```

-	Layers:
	-	`sha256:a7445c6269b7d68e2f40f4f02fcbd676feb4006a77306f6b2f23a77b6028c34a`  
		Last Modified: Fri, 04 Dec 2026 03:10:16 GMT  
		Size: 5.5 MB (5501904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe4b42a771090c7ad73eb4104a7b13257048bce814af60befc296d5ab089e6bb`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 9.4 KB (9429 bytes)  
		MIME: application/vnd.in-toto+json
