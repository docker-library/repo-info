## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:e1e2b9d93c509db328abd4407fd513067fdb712cee25f556f05febee93845102
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:187cca43927f05b2959b469a0f8ad10f6dbed3d6a7ea62e8f78bb591e7267fe2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224619737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e779d3656b79cce2d32414e3939d0a42ce71a1d2fdb4922087083c49fd776916`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:19 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:19 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:15 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:10:15 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:10:15 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:15 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:9635ea14a93a986ae3c1b5b2c2c404831c514c38e922d68416fe60b1b621e097`  
		Last Modified: Sat, 28 Nov 2026 04:08:45 GMT  
		Size: 62.9 MB (62930611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:135ad2c89624df5080b14c6b48af15050d12a63066c3fff45e22b2962f8e6ab6`  
		Last Modified: Fri, 04 Dec 2026 03:10:36 GMT  
		Size: 161.7 MB (161689126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e12703d8dde503c7f2c5b8cd36d9098a2d7e8371ac508c82608e7139a225f055
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6004671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d28e6c7971e733b58c7f3b7e49c134b3941016ddce6e8a7a9e2d4edf7decc057`

```dockerfile
```

-	Layers:
	-	`sha256:40505f63a0c90b0463ecf3ce0894231e18947dd97ab8d2c6777942fa9137026c`  
		Last Modified: Fri, 04 Dec 2026 03:10:33 GMT  
		Size: 6.0 MB (5995223 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c9d64fa03dc78ef49231b1bef7bb23fac24412a37a06c74e3b0faa3d1a57fd4`  
		Last Modified: Fri, 04 Dec 2026 03:10:32 GMT  
		Size: 9.4 KB (9448 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:b9569462ec5ae7eee2ec53b45a9b15083cb204114060313e969fd9511d4bb0ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.5 MB (216536586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:add511a5e84dc20241c397ccea6ea620869638e9497d3a4df592335e31000781`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:56 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:08 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:10:08 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:10:08 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Fri, 04 Dec 2026 03:10:08 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:8d99ecbcfc6472a3b5e9cdcab8126f8a660877f2faee88c255605409eb6ef084`  
		Last Modified: Fri, 04 Dec 2026 00:56:10 GMT  
		Size: 64.8 MB (64776653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f18438c427576c15d8f6ad182e995d0e81ed3ffd9b9f50d8ef523132419763e`  
		Last Modified: Fri, 04 Dec 2026 03:10:28 GMT  
		Size: 151.8 MB (151759933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ec1a99005a9fa31a6afe28c3fa2abf1a8dd75d38359b93821c50242f6f8f0d52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5797465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da1a71e6d49eb42f37f5ba3dd521547d9601b176d0f132d1ddb8efb160004568`

```dockerfile
```

-	Layers:
	-	`sha256:2423090cfa12a874fa96c23a4cf4eecb9374160c1e00f69335e4ea5c830eece6`  
		Last Modified: Fri, 04 Dec 2026 03:10:25 GMT  
		Size: 5.8 MB (5787937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8e16d1573ec72f1a2b1ffa1b6a6084bf0887f95e70f58948e88f27377974f84`  
		Last Modified: Fri, 04 Dec 2026 03:10:25 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
