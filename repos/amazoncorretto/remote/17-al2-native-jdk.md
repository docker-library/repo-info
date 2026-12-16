## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:ba8e177cf05b4c1346d1b89aaf00243853e9000bb1880b37b6952e26d9e22d93
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d765c4ef538337cc7cf2e168af3bd605027312ac3ad2599a9ed34e06c47cf89d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.1 MB (229081953 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36df8ab3ba164e63c2b1c69bf63443a54a7716c1bb182f57bbd0b28a49ca5e67`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:14 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:22:14 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:22:14 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:22:14 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d67da4c5b8041315c8d37d54f85ed91c51fcd72dab3be778785a4c27dd157b0d`  
		Last Modified: Wed, 16 Dec 2026 03:23:06 GMT  
		Size: 166.1 MB (166142284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8666bbf4c12edd6a82ed06e71514f135adc2968e68de5bec6da52c742e1b7725
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6089289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c18a56a541b362672447fd9451e35b5bda02ad3828b4d41b3f288ac3bae3c7e0`

```dockerfile
```

-	Layers:
	-	`sha256:63956fe686ed6c302d901e82c07b664a86ccb961c0debc49e21834728d91c3e9`  
		Last Modified: Wed, 16 Dec 2026 03:23:02 GMT  
		Size: 6.1 MB (6079340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85c1d50dbe9108e84a0e9136b59294d7def9fab6e346aaff09f22a6a341991c6`  
		Last Modified: Wed, 16 Dec 2026 03:23:02 GMT  
		Size: 9.9 KB (9949 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:28b6cf9f87cbc390782620613db15db054d092208b7d8d948b09e316d1b7e23f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.4 MB (221384939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1e60812c2cb3fdee72ec3492c8525f1bfff87bedcc0eefca42d8ea24769cab3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:04 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:52:04 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:52:04 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:52:04 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da141324a1cb6dffcadae2cd3934f6e273d59f8ab8fc4342bdd7b7a83eeed662`  
		Last Modified: Wed, 16 Dec 2026 03:52:54 GMT  
		Size: 156.6 MB (156585478 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bfbd96bacbeecf7e39d71cc9ecfb11efae1f4d78b49adefe2c33cd936650a8db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5819728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86561eabc77d06c16f0b870c3518945f2eb0202a5faa711a773c0fca9b41d374`

```dockerfile
```

-	Layers:
	-	`sha256:6f01a5282c14d385ddf53de28ca9add3c5aab87ca120135e4b5a388d77dd7c02`  
		Last Modified: Wed, 16 Dec 2026 03:52:51 GMT  
		Size: 5.8 MB (5809699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9426381a488ae34a5340a476b163551a292215702add25c1425a28ff513aa96`  
		Last Modified: Wed, 16 Dec 2026 03:52:51 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
