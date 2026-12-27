## `amazoncorretto:17-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:c677301017f4b808ef6aa7ab6fdf41891cd66d664678fb3c550bc3a9076735da
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:fed6b9898fc246de4b7714c4d790bae19a51609bd0a05b114f74afba4efbc69a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **229.0 MB (228981334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d40a298ac8f1c7848b78ccbbf076ab5367317a2e2df6510cf00f4d03adedfa48`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:00 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:23:00 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:23:00 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:23:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51d2bb2247593a180cbd9e5fbfcdf6b96a05855cba19c767f03544e704dbdf8f`  
		Last Modified: Sat, 26 Dec 2026 23:23:45 GMT  
		Size: 166.0 MB (166033300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0f8f4936286e0aed119353149fb95cf0f7afba33de2f36d3d83fa257698da091
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6089289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06f3d5011cfa2530916f2b2fc7e074b42e4175efaa0fdbf81d644bb339510f44`

```dockerfile
```

-	Layers:
	-	`sha256:73ff00f2364541803e1865648d159f238ca6cbd03429e03c9bd0ea99d0cc0c99`  
		Last Modified: Sat, 26 Dec 2026 23:23:42 GMT  
		Size: 6.1 MB (6079340 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f8b530988be5d4ea290788b2e8faf2a3bac9bae3c650e3d3eb1e4a8eb6180a8`  
		Last Modified: Sat, 26 Dec 2026 23:23:41 GMT  
		Size: 9.9 KB (9949 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a95c9708a6baf293d8d5304eab2c3ab49611622ef2495edfe61cbdfd040c4ae2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **221.4 MB (221371580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1cff44d4a63c38ac4f777f5fa102bc81e3b26d3b0191bd12642ecaf33560728`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:24 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:29:24 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:29:24 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && if [[ ${rpm} != *jmods* ]]; then       yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );       fi;       done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:29:24 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451e679233ce3876a93b36520fa10986a5b86522d9daae29b88a9ced583f319b`  
		Last Modified: Sat, 26 Dec 2026 23:30:11 GMT  
		Size: 156.6 MB (156587662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d5f053a9173cc7a000ff2792c21a7d57d9d539173df1a808f0e584aa75396511
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5819730 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9000580c6530c5fbaf560e71254627d40ce5db7026919b213f638fe0fbf7435c`

```dockerfile
```

-	Layers:
	-	`sha256:46806edc44eb22400cb80f185d101e73de72d03669ec73ae58884b4dd4aeb829`  
		Last Modified: Sat, 26 Dec 2026 23:30:08 GMT  
		Size: 5.8 MB (5809701 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f35d2992dcabf23043ef601c14a04914a102cef82666d2e197aac9b8963de902`  
		Last Modified: Sat, 26 Dec 2026 23:30:07 GMT  
		Size: 10.0 KB (10029 bytes)  
		MIME: application/vnd.in-toto+json
