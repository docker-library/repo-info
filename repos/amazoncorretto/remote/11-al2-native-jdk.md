## `amazoncorretto:11-al2-native-jdk`

```console
$ docker pull amazoncorretto@sha256:7c8a9c6ef6d63f173c544083cbb0fa804cbd4c37ee6d136d6f7e88f6f3c77e9b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2-native-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4ce5701478a6f3a058e26f4513859f8e3b7df13df4f3da75029d084f5beb2853
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.6 MB (224642361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ace2365596d5fa1f3e8189d6d46394a587b934c8a0b390e289e3ffb788ea921f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:01 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:01 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:52 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:52 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:52 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:21:52 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:1170d2a33a13914a9df094e6364c9487a397bd2f3c6fef7c1cf821165cef863a`  
		Last Modified: Sat, 26 Dec 2026 04:11:10 GMT  
		Size: 62.9 MB (62948034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c80bf12b1605a07dfb9f56d021b8a45eab2186730ceae6f0d99718c45d9c3c8e`  
		Last Modified: Sat, 26 Dec 2026 23:22:39 GMT  
		Size: 161.7 MB (161694327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b6f205ad4d346123f0480d932482928e41ca4abe2a7f21640474b9412f89429d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6109374 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b088d8ed485cf0b37630f8b11c11d49c4c57b89143c099f50f6c579b143275b9`

```dockerfile
```

-	Layers:
	-	`sha256:6fae8e227ca1150e8bbff6591cf4e26b05da8075ecc52974cc10a6900c8078ee`  
		Last Modified: Sat, 26 Dec 2026 23:22:36 GMT  
		Size: 6.1 MB (6099927 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7692137750d9866ea32ef21b71128cfda75295c015b7dcda0afb9ae86b20578`  
		Last Modified: Sat, 26 Dec 2026 23:22:36 GMT  
		Size: 9.4 KB (9447 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2-native-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:dd3bfbe6edd1ad95374d9f0153f3f7ff6c76641e0e4f360fa6be675d4a10ef8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **216.6 MB (216553977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfde917f35865ad0cee4cb32d0d80bf57c6c4fc7a231cf4eb31154c47b336e6b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:13 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:13 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:13 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:28:13 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:28:13 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2     && echo "localpkg_gpgcheck=1" >> /etc/yum.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: rsa sha1 (md5) pgp md5 OK" || exit 1     && yum install -y $(yum deplist "${CORRETO_TEMP}/${rpm}" |grep provider | grep -vE "log4j-cve|corretto" | tr -s ' ' |cut -d ' ' -f 3 );     done     && rpm -i --nodeps ${CORRETO_TEMP}/*.rpm     && popd     && (find /usr/lib/jvm/java-11-amazon-corretto.${ARCH} -name src.zip -delete || true)     && rm -rf ${CORRETO_TEMP}     && yum clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/yum.conf # buildkit
# Sat, 26 Dec 2026 23:28:13 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:13 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:804fe96c93455d61a718f56d3412ea7440ebfd96103c6a08a5623fa27923375c`  
		Last Modified: Sat, 26 Dec 2026 23:07:28 GMT  
		Size: 64.8 MB (64783918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4dd960b70ad23c917f1358332899343167fc24cd9e633c31c590cda5a3d5504`  
		Last Modified: Sat, 26 Dec 2026 23:28:56 GMT  
		Size: 151.8 MB (151770059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2-native-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ac12bb1837f35a433d489dce3f56e992251df5210f3c3f1db4970ae3aa58afe8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5840659 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59d25507b32d0b95362ababd0bcbcccff80d5ff1f94309f9e5e97caf6b3e3232`

```dockerfile
```

-	Layers:
	-	`sha256:80af2d1a0c03dba6d3332f0a7f666fd432accf7d9f7e9949eef29c5c1c7b57dd`  
		Last Modified: Sat, 26 Dec 2026 23:28:53 GMT  
		Size: 5.8 MB (5831131 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85b7b66d8c1191830c616401ed7f091395ccb1d8e2a647e305e27c8d64a899ec`  
		Last Modified: Sat, 26 Dec 2026 23:28:53 GMT  
		Size: 9.5 KB (9528 bytes)  
		MIME: application/vnd.in-toto+json
