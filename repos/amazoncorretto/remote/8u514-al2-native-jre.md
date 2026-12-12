## `amazoncorretto:8u514-al2-native-jre`

```console
$ docker pull amazoncorretto@sha256:b6a2d41f99e520fed8baa251825e356383f8d9f053a7ca5dd61ace5733acb474
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8u514-al2-native-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:7d29f09644b209f615f0004273c780e7dc3f9accd9b792a0cd8839b3affc1a9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.5 MB (123500693 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d94e6d9eb4d772e5fc3106b1bf4178c27ead6f8bc1bb5d845e485a6554340509`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:37 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:08:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dda67438cc9d6ce8e6b5b6fa43816731ac5ccd4f4ca98781a3e7acc3813b461`  
		Last Modified: Sat, 12 Dec 2026 00:08:52 GMT  
		Size: 60.6 MB (60561024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ae39fae96957007882306f6d98dc8d88806da0cf742771065b5d3f8d4cfcff0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.9 MB (5869718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fdd18dfad33240b20c2caf53b5a480e72fe6c60a12763bdb7849c654c3f24f0`

```dockerfile
```

-	Layers:
	-	`sha256:8771bc002329d22862ee7e5eede8579c7f2354fda4b9e6579e976c90fd3c8309`  
		Last Modified: Sat, 12 Dec 2026 00:08:51 GMT  
		Size: 5.9 MB (5859918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fbdba2d49af02397485aca1b88b5fac67cdf7d14a443b83b14f4e4cd7ba0962`  
		Last Modified: Sat, 12 Dec 2026 00:08:50 GMT  
		Size: 9.8 KB (9800 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8u514-al2-native-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:95c976d2677655938c0b12a8ad831ca7854810fd4a30201274d70b5d16c6fb68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118076776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa2b58dfd170f51fb35af8992e99c551619df5fd535da39154e05f1d9c190806`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:30 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:30 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && echo $(rpm -K "${CORRETO_TEMP}/${rpm}")     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1;     done     && yum install -y $(yum deplist ${CORRETO_TEMP}/*.rpm |grep provider | grep -v log4j-cve | tr -s ' ' |cut -d ' ' -f 3 )     && yum install -y fontconfig     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:09:30 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:726859da5caf89932ba326f9cf730bcb2573ec4fc27a93febad63d085793c338`  
		Last Modified: Sat, 12 Dec 2026 00:09:45 GMT  
		Size: 53.3 MB (53277315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8u514-al2-native-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8188a04a2103de0d06cdb5c1fb6c13973e217a303746b19850e4a79a8b778a6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5671766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:465c92beea06f423f7712fec12e8b8b46ad60e3fa6f9f456ce1183f5b6706d94`

```dockerfile
```

-	Layers:
	-	`sha256:19bfff56db0e0bfaee1ad2b003bd297b3f5ffceb630d42364427ef0e3171a263`  
		Last Modified: Sat, 12 Dec 2026 00:09:43 GMT  
		Size: 5.7 MB (5661887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61d1828c2be5cd0fa8af49aec43f2a51de6168be58dc2cce402d493e1be273a0`  
		Last Modified: Sat, 12 Dec 2026 00:09:42 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
