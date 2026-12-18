## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:72542bf306b38436108bda2231792d655561d2b8f146da848ecbf66f92f9eddb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:faa836536e095d0ad23cc00cf0edd87790de7df2a2b469f9647bf24c71d97261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.0 MB (228969203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa92ac72ab7c20f213c6f18481acb44b7d6c5e242daa7d7c4aaa3e9e6a8ba5df`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:05 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:05 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:19 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:12:19 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:12:19 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:12:19 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:7cd24d2c62dd0359663b300a6b4afbfcdcd6d077bb9cc1b4c3641c305dd806e1`  
		Last Modified: Thu, 17 Dec 2026 21:28:19 GMT  
		Size: 62.9 MB (62935114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0874d3b80a0f08b50e8057d562daa22d7436fe99ed7d8a22daae63bb333c3a49`  
		Last Modified: Thu, 17 Dec 2026 22:13:08 GMT  
		Size: 166.0 MB (166034089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e6f15e4471b1a4b44f17a2044816e887aded714bf4b6646619de12a1879d4041
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6089289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc4afe553f74e76b95c075a39fd8e0309b240c8f070f9405b53fb0160e463fc5`

```dockerfile
```

-	Layers:
	-	`sha256:a706ec71f838678ce2200f68eb0262268c4f342187fc106b1ffde05451a7ced8`  
		Last Modified: Thu, 17 Dec 2026 22:13:03 GMT  
		Size: 6.1 MB (6079340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e1675d0525e5f8971ad9579e76fd1798d146c3752d3b95ef09cd57835df35ed5`  
		Last Modified: Thu, 17 Dec 2026 22:13:03 GMT  
		Size: 9.9 KB (9949 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:8c12be7b53ea2610bebf3b885638926d90c239f31092216fe7f7a2369d4fcce8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.4 MB (221391231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7417d21bdd04090224760553bdcb1a93f403bb33240ebaa867f15d92b418f255`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:28:16 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:28:16 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:09 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:12:09 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:12:09 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Thu, 17 Dec 2026 22:12:09 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:27ebd922e123dc79effe978003dca9348faf4fea95b78af8c98cd791c25cb894`  
		Last Modified: Thu, 17 Dec 2026 21:28:31 GMT  
		Size: 64.8 MB (64794584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9a71f0296c47cd8d154079cead129cacf202d26892bc6dcb41b16f9a4f0dae`  
		Last Modified: Thu, 17 Dec 2026 22:12:56 GMT  
		Size: 156.6 MB (156596647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b184eaf9a6c23744941b007b3bfd3906cddf389db565348a12182d02461dde45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5819730 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4684e672e48db402d06cad15c254d6d2b225863c1b79c3a68e3a786a00598636`

```dockerfile
```

-	Layers:
	-	`sha256:82edea216c4cbcba75350941abb56fd13013f813ef02d3bdd7df0e8bd400c099`  
		Last Modified: Thu, 17 Dec 2026 22:12:53 GMT  
		Size: 5.8 MB (5809701 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b6a47f24d33e3a156e59f853f7c5f750b2648ad2a67c4dc389739a326de3f779`  
		Last Modified: Thu, 17 Dec 2026 22:12:53 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
