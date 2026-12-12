## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:8e83df677e5eb01aec13264dda48e69c674b1b4e25094f600352c216687be657
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:bab466807788e746e6d97a207f6c27705d559abe8a20360ee061d815d55e276f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.4 MB (154412961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b928b50a271eaa2132a6001674faa5bd6ba4cf2d13c433186a7607dbef8319c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:09 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:09 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:09 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:09 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d035b518a1b54cfd1e5382f934dfab2ff45d9dbbd44a667066c2c9699002dd7`  
		Last Modified: Sat, 12 Dec 2026 00:10:28 GMT  
		Size: 91.5 MB (91473292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:84e06aeff3c1973af5d5acb5afd1fa339913ab1163ef288260bf6ba0c6f85bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5876259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d93120f4a0e90580f68f29a21e5a5d90716298c4bc210127e3e40c417133b49`

```dockerfile
```

-	Layers:
	-	`sha256:41839edb8da2b7d4d185584723f60838675a7b893d4eb388acbe734a0fed39b4`  
		Last Modified: Sat, 12 Dec 2026 00:10:26 GMT  
		Size: 5.9 MB (5866780 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abbb0bcc6b751030e07d9ac4a2f06127f52ea5e8a806c7b91182a6422b09196c`  
		Last Modified: Sat, 12 Dec 2026 00:10:26 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c180f47d21fe53db3914ecec39eb0790db9bf7146679147b44985ad01c0084a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146908464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:521251c4e3dafc8286f3051fa4d28a842a0e462c5c9b19f5596cd5f129ff64ac`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:54 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:54 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:54 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:54 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59924d5c970939b615bc2bdb1c93d634403bd17a3557899cd476cfc7407135c2`  
		Last Modified: Sat, 12 Dec 2026 00:11:11 GMT  
		Size: 82.1 MB (82109003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fd98b3d939913537d39a7d97a79ab44e35306fee8a40087913d8634149af3d56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5668081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64de07fe4d197bdd81904a2a4ffce0d2b6f66a8174dec0c512230a6f5064cc6b`

```dockerfile
```

-	Layers:
	-	`sha256:d0b7d1a0a22d5235fa996ab6bd52f58d9f18a1caa1fbf7266c2e7608829eba0e`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 5.7 MB (5658522 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6bff3eedba1192231e4c6fc5b3fa8cb45864b29001a5cd2b72a2e316e7419b78`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 9.6 KB (9559 bytes)  
		MIME: application/vnd.in-toto+json
