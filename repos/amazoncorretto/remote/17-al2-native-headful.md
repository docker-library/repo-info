## `amazoncorretto:17-al2-native-headful`

```console
$ docker pull amazoncorretto@sha256:eaa530f4f880e7169dd28d15a62168aaeba64361727bda5a20525af1c0947201
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2-native-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:861928b8fff0ff9f092a1395bf69a9a1f83ef0dacde85e72347c4c9b423ac04a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.3 MB (154344529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b482680d36914987c4479f2bf06f3d54e7d3458a6f43ce3d96eb997a6dc40811`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:22:42 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:22:42 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:22:42 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:22:42 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:22:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:248c1cf9937329360e1b4788e39f2bfec938ab41ae2efaf0debf6523810870f5`  
		Last Modified: Sat, 26 Dec 2026 23:23:22 GMT  
		Size: 91.4 MB (91396495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1826ba51d05f717b4265e4c3a7d93c1085fe94c2e76d60399357361a110cb9fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (5980965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d63ef5b867fcf52058076f5aefe8b5f2723542ea2c6734c7d8193be3684028d`

```dockerfile
```

-	Layers:
	-	`sha256:531a61dbc250b5ae923a13596e20ccada0f85db5477e237683648f5d1c4d433a`  
		Last Modified: Sat, 26 Dec 2026 23:23:20 GMT  
		Size: 6.0 MB (5971486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:299ebf36290f815a747d3d003dd90986f8aa348166585413e92a1b69b76fd50a`  
		Last Modified: Sat, 26 Dec 2026 23:23:20 GMT  
		Size: 9.5 KB (9479 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2-native-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:268349980b174797fd91dbb4a554e0693026d40b6af3db476e03a5684a54debc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **146.9 MB (146878210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c7dbff41b5c53c88413716c452b5e80bf9fe4bac3e9301a1641eed4c17cc21c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:29:13 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:29:13 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:29:13 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2.1.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2.1.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-17-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:29:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:29:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca0d3bbee3962aa60fd8421b3cf667c13847db23697eb095412f7dc4725113c`  
		Last Modified: Sat, 26 Dec 2026 23:29:57 GMT  
		Size: 82.1 MB (82094292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2-native-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:f0ed4763799edb7496af6a90fcea8e3fecf6c6eb3e1b006dc13daaf04498b62a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5711278 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:391e3f05491a6b19e6c83111ef24e9d3bd0aae830de84f36bc69f5cb6d9f7d62`

```dockerfile
```

-	Layers:
	-	`sha256:205a8dcb3c40b36f8fe8a7ff46ba68a2de040fcdb9d481b2d227ab677aa22e90`  
		Last Modified: Sat, 26 Dec 2026 23:29:55 GMT  
		Size: 5.7 MB (5701720 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7eb0a2e7db1681330f5b271c2715146e23038c3e446b4585d46bca9149b37fbf`  
		Last Modified: Sat, 26 Dec 2026 23:29:55 GMT  
		Size: 9.6 KB (9558 bytes)  
		MIME: application/vnd.in-toto+json
