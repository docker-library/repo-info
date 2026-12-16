## `amazoncorretto:17-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:1a419643cbe6f4debd36e65a5df875005deba6ba235478c8c230c877bff563bd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:26df09f839869c8ace036acfcea68e3e3834ed37af903e3db8822b2ce25ed1d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.7 MB (150717359 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:204055bb248e03a33d7d4d9e959ffb1f0f10c3095c1abb4bfba68c7434ae197d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:55 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:55 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:21:51 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:21:51 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:21:51 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:21:51 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:21:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e97b7e5ccb95f8712db18646b7359f8feedf50cb468b638349d96cc0e5b306d`  
		Last Modified: Wed, 16 Dec 2026 03:22:44 GMT  
		Size: 87.8 MB (87777690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1c1e10f26a87fc86ab4872b3119b3c1f14697c5cd3ae855eedfdfc1905af38c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5726561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:938f1701ac599b4bb45af73d3e60a345af40fb8992c411f639fb5aaca20136a4`

```dockerfile
```

-	Layers:
	-	`sha256:cda90dfd7604d96abf7f7dafa6704a65d5f004eef83f1805e088dd332a884d1a`  
		Last Modified: Wed, 16 Dec 2026 03:22:42 GMT  
		Size: 5.7 MB (5717209 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eba7e1b077416987be550b98e7e050500ec3106e2cd59eace27f68a974c7f22f`  
		Last Modified: Wed, 16 Dec 2026 03:22:42 GMT  
		Size: 9.4 KB (9352 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:142b8945017d5f2cd977b53bee165152fe839f1e77c6a397ef968e9750252f5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.8 MB (144764695 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:681278a4d37bebf18824b6f9d718a2bafe2d9502188a124fc06ab0e947b05639`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:40 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:40 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:51:37 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:51:37 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:51:37 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 16 Dec 2026 03:51:37 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:51:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd6b50f6239b1d0eb542cc2deacdb1bae7f12c669e0cd7be8ea171583fcc5fd3`  
		Last Modified: Wed, 16 Dec 2026 03:52:23 GMT  
		Size: 80.0 MB (79965234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0d961b2189eec33f0fb9044887d5c1115e8f33f69b2501ec143635757a33d03f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5498064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b06c7b1887b3878f644c38906a8730f8f8ccd49048ac5e5edc6e8d77ec60a29c`

```dockerfile
```

-	Layers:
	-	`sha256:81830843328df13ca300126389e0216a06efb5b4cf9940bbb49114873dc5eec0`  
		Last Modified: Wed, 16 Dec 2026 03:52:22 GMT  
		Size: 5.5 MB (5488632 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:117f6814668eb49e37bddec991acea3d9082382043f578344c140e931eacaf3c`  
		Last Modified: Wed, 16 Dec 2026 03:52:21 GMT  
		Size: 9.4 KB (9432 bytes)  
		MIME: application/vnd.in-toto+json
