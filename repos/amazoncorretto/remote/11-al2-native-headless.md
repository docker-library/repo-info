## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:138c6a2fe8f4e3c84f0920b122595711c943fb6bd7012ce9775645e17b0c1ba2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cd01cf5b5df10ed91c82c94b82e7eea6983cc613f2b6d8b1be0507f2927ef527
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.4 MB (217355614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:593edba05de077bd562b84f65a09b040ef9430688947083b078a420e1e0226cd`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:00 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:11:00 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:11:00 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:11:00 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1648a076766b81c633baad03202b8392afa4319a1a64a9b8d8b719647faaa09`  
		Last Modified: Thu, 17 Dec 2026 22:11:45 GMT  
		Size: 154.4 MB (154420500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f0eb13a3c390bd703ea1d907da6a4715eb4c7137cc61dcdff34ce8b72267e928
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5757797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:773366193c3f102d2c84ce98a6a1b3f11d3cc1be68f1189ebbc24fa28388bd0a`

```dockerfile
```

-	Layers:
	-	`sha256:6109903c694e5d7cc04c1b81c40830cd6bd1c1820c670643de13f8404a19ce0c`  
		Last Modified: Thu, 17 Dec 2026 22:11:42 GMT  
		Size: 5.7 MB (5748446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d917f310b9dfe159f490cf52ed9b1040fd1d46de47174cade2ebf9817025e9f0`  
		Last Modified: Thu, 17 Dec 2026 22:11:42 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:fcb7630b444a5fb736d3a35507c29459102c059fd77ad6c7770d0f37439e7076
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.5 MB (211455716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79eb84c45d4080af4ba56772946ef6164c68211a94f8aec053a19afaa7edcadb`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:52 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:52 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:52 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:10:52 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8efc8e1d752536dbe00f2fac4ab99271bd1c3901847f51a3d3469e718d87fb9e`  
		Last Modified: Thu, 17 Dec 2026 22:11:40 GMT  
		Size: 146.7 MB (146661132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:32b7b7a63e6a32a5b16dc01b9ad532d8236251c251b6fff68cd9e0b7b2014d55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5548892 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f18822a089af03ed5ed5d3973f1c26bfb93a1a7df36f9703cea5ad06c9c5c117`

```dockerfile
```

-	Layers:
	-	`sha256:743c83366f8834932d89d5c955ff7e6a47930b2dd102bd032a2f5650e38f0511`  
		Last Modified: Thu, 17 Dec 2026 22:11:38 GMT  
		Size: 5.5 MB (5539462 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9156600e201dae967b0aebdfb57266f48511c77a75f6aabe2531ef65c62348a`  
		Last Modified: Thu, 17 Dec 2026 22:11:37 GMT  
		Size: 9.4 KB (9430 bytes)  
		MIME: application/vnd.in-toto+json
