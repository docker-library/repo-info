## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:3daa064914a7f8aa18c6ab4a998f9413ab6c15c601157ab9bb46841c79f1517f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d3282e632dce9690fffea216fa4492796a01ef2ccb6d0ca979a3dc855c43d7ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148531230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87754ece1bc0f3373d6394b2a4eeb4b8d944a789b4cda34a2fd7ec7ddbd08f6d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:53 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:53 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ac529994f9f5f50f3bedd7ac32b1cecf0b55d8a471dd4a2e081709ecd47423b`  
		Last Modified: Sat, 12 Dec 2026 00:11:11 GMT  
		Size: 102.8 MB (102766365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9f780e2ee77a92710772b344da02109d443cf8e370dae8e476b7a8f02e8df464
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2967077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:289c2a47669ef15e455223c46a8168e120dc95a327a475d985ee9188f2c7eefa`

```dockerfile
```

-	Layers:
	-	`sha256:8d138556157cc06912a69b484e03f7f998eaf151c3d0f911f196b9c7ef3bb213`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 3.0 MB (2958124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61fd8e966f07b75f7618a7616b24bfbc41bc5d2fb5334be235efba059b762063`  
		Last Modified: Sat, 12 Dec 2026 00:11:09 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a557cb8570f3c13bfb9db40d24fb1c9c99c7a0bf5e472bd6cc93e95715ac946d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143810841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e5a89813673b6e94f32573472eda87488ed84b769970d9dad4ec063f5245132`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:52 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:52 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:52 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:52 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:52 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1af121417c0171d04cce2c42cc60106b0ff668249d6c42b25ec22d9d17c8b96c`  
		Last Modified: Sat, 12 Dec 2026 00:12:12 GMT  
		Size: 101.1 MB (101064337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:93ed9e1400f903ac5b0bfed968d7cff493c750d9f37d95e51747dc07945489ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2966492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2065321686c4cb0e3b8cc00527d1f8d13ba2527cfb65fb3613f4ce423b674c1`

```dockerfile
```

-	Layers:
	-	`sha256:59da70e186562cc0af795147fe104d73a3ea567e9bb617deff94fe19b187db3a`  
		Last Modified: Sat, 12 Dec 2026 00:12:09 GMT  
		Size: 3.0 MB (2957459 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8a0bcae124f8e43e0df898f9f495abc5ca838ca300fbcf3210df75935a5d605e`  
		Last Modified: Sat, 12 Dec 2026 00:12:09 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
