## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:001a9195e9a317b3b5e6391d4bb8047abf889435dfbc308345e986f025ba00c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0c37a7fe94898adcf17c278bd56c63fe26681c76107b3336caefcf4770e98cbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154325547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e21a588c2b71a723a1bbd6888146d5b27d9a225bf7fc8809b175d456fb1b4dea`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:21 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:21 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:21 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:21 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:21 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b162b70936429e5fca7625af6a5c02464aa852883bd425637f65754865eca123`  
		Last Modified: Wed, 09 Dec 2026 22:11:38 GMT  
		Size: 91.4 MB (91386993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1f8eac31addc8387309b138c282dd5ec4c1db7d04a91fee16550f5ca0bccc642
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5876257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:226452e886f5a94b78ba0dc0531cafb00c6b8ebe8cb01204dcd0c140553908a9`

```dockerfile
```

-	Layers:
	-	`sha256:db64dadc7e4b2d7ea33c8ba75a75eb9be8d34db5c4260137e67342eba5687f76`  
		Last Modified: Wed, 09 Dec 2026 22:11:36 GMT  
		Size: 5.9 MB (5866778 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b2d7494af64d086b85fc5da226da50d006e184bc2760cfdd085f997517d4c62`  
		Last Modified: Wed, 09 Dec 2026 22:11:36 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5647e96efe04623c90e42ee9d75658c52e0888d64a2afd921e9f4b3caabbc128
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146880639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48f5e0c61ab065fc18491a91eb1be910bc226dfa46d0832df1d7c3499091fce3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:08 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:08 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:08 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:08 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e32fa8a848cd0ccc55b49202eae71c11dcb9a1d88698ed0ca95d0d73853003c`  
		Last Modified: Wed, 09 Dec 2026 22:11:26 GMT  
		Size: 82.1 MB (82093159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1923eed0d4cdda1881e238b7a361ba1ce408ed7c29e4ca3294911a10e4aea0c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5668081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d129ff9c6b738826e8ac17853caeb20bf35921eecaa3d6c4ff096b650871f5b`

```dockerfile
```

-	Layers:
	-	`sha256:8122b7e0bf93f59b7b323fbedf099a1c483a16888a6643cc39e8ee6bbabbe2b1`  
		Last Modified: Wed, 09 Dec 2026 22:11:24 GMT  
		Size: 5.7 MB (5658522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7a607aad5d39bc24845d8dc26bb3cac12e992214c3545ddc9875e1f8610ebfb`  
		Last Modified: Wed, 09 Dec 2026 22:11:24 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
