## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:dd32d1d2d3e9b816ccb00103ff854a94e4c6aadc39ac803396cdb26037035840
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:345232329f6f745f3e7b6a3caa39e23989bf7197ae86edb4221f6c481155c3cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.7 MB (224743309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3814d2e076e893283f7fe1e7a3b0498e01e6678c7d68624618fc441d01c913d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:32 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:32 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:32 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:09:32 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:4db862cedc11d7c3d5142dd16b518bfc644c518d20526846b48b2d8fa0548285`  
		Last Modified: Fri, 11 Dec 2026 23:59:19 GMT  
		Size: 62.9 MB (62939669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85642123981853c3281d169840538ce6e90999d628a6a6790ab4d55a713facbc`  
		Last Modified: Sat, 12 Dec 2026 00:09:55 GMT  
		Size: 161.8 MB (161803640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5390d78567faf524e00c408959f7763c6db01fb58f90670d5f230d5bd790e74e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.0 MB (6004672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da35a5f995b57196b9c6ce185f5bec4a1d8d1cc7b23ee27e22877fc74051e652`

```dockerfile
```

-	Layers:
	-	`sha256:457878dd8dbfd899e27fa165e19a2847634f8c4d24fc056566f582e7551aa6cc`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 6.0 MB (5995225 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10765a9fc345f4c803cd1263dfdc69b7e818596247c05717bff0c85a053944cf`  
		Last Modified: Sat, 12 Dec 2026 00:09:51 GMT  
		Size: 9.4 KB (9447 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e6c23115bc1444dff8bd51b1302df4e2bedbdc0b0513ed2036bc1c8b5219e157
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.6 MB (216593204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8dd5d559663f7435039da9ea3984d8c30a9b9877678c1677554ae34626ccbf6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:56 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:56 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:19 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:10:19 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:10:19 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 12 Dec 2026 00:10:19 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:19 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:aecbe54e7ab85323d86c9decf7f9f97cf449c12d32c8302ab027ff104173930e`  
		Last Modified: Sat, 12 Dec 2026 00:00:18 GMT  
		Size: 64.8 MB (64799461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3323ccef68774ab359f31c9ffbb58090b029dec5777f1e7674d35c32b7cbf0a`  
		Last Modified: Sat, 12 Dec 2026 00:10:40 GMT  
		Size: 151.8 MB (151793743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:052dfee11daa6ef8c8e5fb50bd468ea627eb515bdae379da24bede8cb0c472a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5797465 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec7a28390272b405753a4f40b8a1a782832dfdbd2c75208d8c87084a5799a1b1`

```dockerfile
```

-	Layers:
	-	`sha256:f0d5838efd09e8a9e0339e144c19db89cf1a9811e29116be1d0216e3ca3a5c02`  
		Last Modified: Sat, 12 Dec 2026 00:10:37 GMT  
		Size: 5.8 MB (5787937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:779b4b22d544d1f6ee4b8ee4987e276ec03c9705c83182e431bf62e5fed2a73b`  
		Last Modified: Sat, 12 Dec 2026 00:10:37 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
