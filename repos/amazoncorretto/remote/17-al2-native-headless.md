## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:7b0dfd102cdddcd571598cbe74eeb1e3af1981b17c80ef43f0b6c3a1b6a6e161
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4fcc6084b0c9474900323f6fd051f76676ecdf1f75334ba3b183f3bf3c61f989
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.6 MB (150629164 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d57ed6ed9fce70752f8f812945c68ff9ce4769853a9b4cbdee4668af6c1c6081`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:12 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:12 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:12 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:12 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41be51a1c239250566288b5a3629498c70729e99cd492cb74866136c3870cc47`  
		Last Modified: Wed, 09 Dec 2026 22:11:29 GMT  
		Size: 87.7 MB (87690610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a1b4151e7ee767ae3c8e19aeacc488f584a927d259887fde51b2926115cf0155
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5642069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:974ec3de1e42dd7bc4774c95bafbc15fa2c597ad34f05d1d21027c16c3a20f7a`

```dockerfile
```

-	Layers:
	-	`sha256:83e2453dfeddaeeab266c3d22a9ce0377c042651ac1b1edc43957ae7f5a94a2a`  
		Last Modified: Wed, 09 Dec 2026 22:11:27 GMT  
		Size: 5.6 MB (5632717 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:340f63bd720e84d3ca688c966d520c1bb9d9ccabc263a702c0d674ac2704384f`  
		Last Modified: Wed, 09 Dec 2026 22:11:26 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:5c66d0b02e4481c3ecd2fa05d50f5220b372edbf268c4d717409e4cf3b731518
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.7 MB (144738181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:840dc2084e2764adf683b15f353346e06a77ffd688eac57ab0f8eb5a0935a8d4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:03 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:03 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:03 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:11:03 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c335b151bde59aa010864ce20b22983ad2c66835c1eeca75f09873965e4cd77e`  
		Last Modified: Wed, 09 Dec 2026 22:11:20 GMT  
		Size: 80.0 MB (79950701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:427eb2d3690c81551447dd8f25ca6d6b2108e2285d6b8e9c264f94ae3e758bec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5458426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e6f1a7448ad5fdfc7a38c289cfb7b93bffe844d1b049b0737aa97ee7e5438f7`

```dockerfile
```

-	Layers:
	-	`sha256:12c4865777141c44cfe08e31359f082299ddd4327438d7915775ac8703fbae3f`  
		Last Modified: Wed, 09 Dec 2026 22:11:19 GMT  
		Size: 5.4 MB (5448994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d56b5e19e4c775de2a5dfde2afd197e40e2597087ba7cdd5f909be40eaadef39`  
		Last Modified: Wed, 09 Dec 2026 22:11:18 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
