## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:b386acdb8f92e16e96d5164e260a538dc04a628388d0cf247fb8217cf77562a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d7be248f60c38a283e8518efa810559fcc5add8438aa4c6d3d21ddbb9f1f43b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123499416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a34a0658ab291331c6473cc33e0fa3ad18283a66bdff2053e9b7d5becbea33e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:35 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:35 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:02 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:10:02 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:10:02 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:ecf91b0be43d6bd6d958e24213c93ebc0fc98ba09354e3ee626d63e54c87355f`  
		Last Modified: Wed, 09 Dec 2026 21:49:50 GMT  
		Size: 62.9 MB (62938554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42d97051c936e602a3285b8087a5ead902117a8de380e3a1408e354280006a0e`  
		Last Modified: Wed, 09 Dec 2026 22:10:17 GMT  
		Size: 60.6 MB (60560862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2b2f7f47b0af5879e876e451c50b2f205613634744da95496821e377d3be4cf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5869718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3038a93c2c56e34dbaaaea091b3a8ec788b8703aeef58ad1d58ab92e3c4d327`

```dockerfile
```

-	Layers:
	-	`sha256:dc8d8a30fab8b12c7742cc0c713d6078346d39249d0699b56d43b319bee6bdfb`  
		Last Modified: Wed, 09 Dec 2026 22:10:16 GMT  
		Size: 5.9 MB (5859918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ac6ff8148dce9e0029fe0b81b004a72384a7303d37efe429241a2e7614ccef2`  
		Last Modified: Wed, 09 Dec 2026 22:10:15 GMT  
		Size: 9.8 KB (9800 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:9a0d0deae04366c2a9e06b8e681ec3818a7f6afa7852319b0865e4c7ad29ffe2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.0 MB (118047518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a81098d596c74350e023a2c9925200f387ef4bad40688c4bd34d0848e6cf27c3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:48:58 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:48:58 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:40 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:40 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Wed, 09 Dec 2026 22:09:40 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:2ea6709f5769a1d57e3d80144bb72df83f2039e2e236c1870e6ae78a3b0b948a`  
		Last Modified: Wed, 09 Dec 2026 21:49:14 GMT  
		Size: 64.8 MB (64787480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f10e591a8dce946834304ba769191b9ff500b0b29323f774db4fcf30bbc7fb7`  
		Last Modified: Wed, 09 Dec 2026 22:09:55 GMT  
		Size: 53.3 MB (53260038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ba88acbaf97bda1b96aadc4f98f477aadbf94c1f9954053afc2e09a8f2d7f2c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5671767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f4b497a65ecf06e1919b61ea80ccd88eb338022362ce259637f9667f0bae7fe`

```dockerfile
```

-	Layers:
	-	`sha256:5a257c00c882d924026346ce7e7acf00fd706ca619b579cc71788b6d01305b68`  
		Last Modified: Wed, 09 Dec 2026 22:09:54 GMT  
		Size: 5.7 MB (5661887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad703b0d348518c11927fd1767f5af112c6667a3e6fad8165c7a77003a0bfa6e`  
		Last Modified: Wed, 09 Dec 2026 22:09:53 GMT  
		Size: 9.9 KB (9880 bytes)  
		MIME: application/vnd.in-toto+json
