## `amazoncorretto:11-al2-native-headless`

```console
$ docker pull amazoncorretto@sha256:f3a7cab1c0644d6918eb168bd460e546d81b4f8925a48ab35c406f1fec3f4d10
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ef074c4cf77e253de870dbea36ea0474af95dc644a3710901d190bc21e605383
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **217.4 MB (217385725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:396744179f670e5ed007d7b0fabafaceafa8701fbd9811361eda98d0691fe49a`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:43 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:43 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:21:43 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:607aaf13f057fd91cdf9c0800078dd2abad74b1a287edef6b72f9cd4ab86744f`  
		Last Modified: Sat, 26 Dec 2026 23:22:26 GMT  
		Size: 154.4 MB (154437691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:204d9e94dab3f8a5b8445b1c510dc6b5f9fe6ef4c431b116e3f6a30539e2845b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5757797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4f3d5d90f722ea6c047145f6ab7de4f92609454e441b15e93647ecd6ba1f976`

```dockerfile
```

-	Layers:
	-	`sha256:aeab63294a051b624bea6cd67e60b473c5ac2b6169777e42a14f19ce10233e9f`  
		Last Modified: Sat, 26 Dec 2026 23:22:23 GMT  
		Size: 5.7 MB (5748446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fcd32199d35a3f4294f11bf8d3b43f6f4107b80eda3f86fb17d42e3c9cbc86c`  
		Last Modified: Sat, 26 Dec 2026 23:22:23 GMT  
		Size: 9.4 KB (9351 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4f271ffea39ef04ecbf262d11cd87cab6858d3db18712efee4aed2439be0c360
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **211.5 MB (211457933 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e636883cba1c8ebd57bb7d9f83cecf6f0c32b354d518b42f1107c128c4c89b81`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:05 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:28:05 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:28:05 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:28:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3d54b3871cb6cc4b92a4209ac5cbcd0c223f7bbbd967a7e469cd45fb4daf224`  
		Last Modified: Sat, 26 Dec 2026 23:28:50 GMT  
		Size: 146.7 MB (146674015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:d0bb8c777377528d0c43412c436c96013e404e2b673830263bd592c1ce3b1165
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5548893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f76fa045185b465544dcaeb112d5234f7158e664b0406380c9c16396ac665bc1`

```dockerfile
```

-	Layers:
	-	`sha256:091bb5d05cbbfbc041abf710b70272988f24a349e7e5e1486fcef02f56628c7e`  
		Last Modified: Sat, 26 Dec 2026 23:28:47 GMT  
		Size: 5.5 MB (5539462 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ca4772cc0da41ca2a0f63ce3666077ead2f08a54ca71a74049b68becb40fbe0`  
		Last Modified: Sat, 26 Dec 2026 23:28:46 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json
