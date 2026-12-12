## `amazoncorretto:8u514-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:342d1c32f03378c8efa797644d29694866682a8f01a7f2ca83f0649b3d977b53
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cdb5f0bf182fa665bf31ecc0a2186e2d5758aa909aed2428d1dbac20174d0710
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.1 MB (138130543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82af25c1dd719c1732a681cc98a3df8ece8a46590e6d5200326f6786d1b9de39`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:48 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:48 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:08:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c09c364b5b3f0dc79f036e0594227fd2153a8dbfaaf93c137e102f80057aa581`  
		Last Modified: Sat, 12 Dec 2026 00:09:06 GMT  
		Size: 75.2 MB (75190874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:867b0d3493cd2bf5909057a00fdab4a83e683bef4c2e92659779817d2e5ef560
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.3 MB (6333272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6dafc15ebb71bb2656956c6e475931481ee3d8a27b7dcdd4b8d6084baa3e9a5b`

```dockerfile
```

-	Layers:
	-	`sha256:50d4e1478205b3cb5384c2a7f2ab2b29837df050bf456f5d2860d124ec2a968f`  
		Last Modified: Sat, 12 Dec 2026 00:09:04 GMT  
		Size: 6.3 MB (6323435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:493ea3bb9dc02df8db2ac17f26a03fea5b076ce7f44c5e5290ee3952304d031c`  
		Last Modified: Sat, 12 Dec 2026 00:09:03 GMT  
		Size: 9.8 KB (9837 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d827ea42cfab5bb8d48bd7da80617a4afab31649024cccf798b113c9690f33da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.8 MB (132804918 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7f5a943de369abf6f493a0de7d30fc9398215221ea5497b378f7ebd4fb085df`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:34 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 );     done     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} -name "*src.zip" -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:09:34 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efc891f02f84eb35b26961f9df2843ed5c9c31fd0aa0c92d1d5fccc82bdbbd63`  
		Last Modified: Sat, 12 Dec 2026 00:09:50 GMT  
		Size: 68.0 MB (68005457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a10dcefa231666e0c3d62decdb8fa9882d0979fdee3e7ed6e97a3fe6a8ab7372
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6135854 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a878a7dcd22e238914874a94e4671f583f2630bc878602eaf688d03322d47693`

```dockerfile
```

-	Layers:
	-	`sha256:dc45376fb9a6c2f0e1fdf5461387cc0aee0374386ecce732f805f5ebdc1f55bc`  
		Last Modified: Sat, 12 Dec 2026 00:09:48 GMT  
		Size: 6.1 MB (6125937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4818873d8cd6bd2662cceb82f8aa13802bc652553ba8c08a453c6f275285d988`  
		Last Modified: Sat, 12 Dec 2026 00:09:48 GMT  
		Size: 9.9 KB (9917 bytes)  
		MIME: application/vnd.in-toto+json
