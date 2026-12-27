## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:f1156572a8eb6632b72e23a735da2c445f3bc2f04bd4a986af3a9cb75f262bbf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:6efd107f635cb0c1abb7d57b553920cb9432d19f87e99e986a55d0da641a149a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123501231 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f2bf163883f3f88f806e4ab1c0efef2fece81e31065d4739ff8b7bd82b87a0f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:33 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:33 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:20:33 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2091f7ab65ff7352984ca11f326d5022cbcc4812db0f891525b232ea37498e5e`  
		Last Modified: Sat, 26 Dec 2026 23:21:12 GMT  
		Size: 60.6 MB (60553197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b2e61aa54fe6ad94a33fe2385e91741348460c74e1db98322016f1b278171a82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5936710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:702254239cbce2822cc350a66cf3adefd94e4c1a42d1fee2c5e27574dfcfa2c0`

```dockerfile
```

-	Layers:
	-	`sha256:4b2b54f410b2639c2101110dd3fa0bd035017fb98456be279dfb650e33d094b4`  
		Last Modified: Sat, 26 Dec 2026 23:21:11 GMT  
		Size: 5.9 MB (5926910 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f8bb41fd284cc2a5f3c28ca63de9deb830e2633b040d202b57823f0e87c92860`  
		Last Modified: Sat, 26 Dec 2026 23:21:10 GMT  
		Size: 9.8 KB (9800 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:343288c44da9de746603184d13b82de976dcde85242b71fe9333fdd7ead73b5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.0 MB (118049250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8f612efae81a9f67fd9b686931ebc65d36e93d5dc333f86ebabe9d47bfc7398`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:00 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:27:00 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:27:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbd7b2f5e1b083ba6447b861eb8d5d0325828e08ba347ac81134baa943de5ba1`  
		Last Modified: Sat, 26 Dec 2026 23:27:39 GMT  
		Size: 53.3 MB (53265332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bea59a4e2f8cdabab465a1c2968d3ea710c44892e90e163e497381ebcf877641
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5722607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6ee2f39aa9ff0a63c21ea3bc4fa7d1c781049e3b37e46548fc744a0473e495c`

```dockerfile
```

-	Layers:
	-	`sha256:07920874def78792c42d14cc01f13aea0eda2ccaa638eaa692e8052df1a42406`  
		Last Modified: Sat, 26 Dec 2026 23:27:38 GMT  
		Size: 5.7 MB (5712728 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:233a09523fcd6e619bda47ab252e63258ac7f3174156365c829696584869e04f`  
		Last Modified: Sat, 26 Dec 2026 23:27:37 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
