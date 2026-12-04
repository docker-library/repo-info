## `amazoncorretto:17-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:b628b3c7941fb085522d40971ee8cf8c8c5dec29f4d8f37bae8034aef699fc95
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:04690f37ca4c3df820f773b2a8855e1630d4e7acca850d59e9c3da6e91a16a0e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.3 MB (129318663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63b2ca7c8bf6304b297ecb544ec45c3205361714baa0aaf0e1046f78ee0f9e00`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:30 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:30 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:30 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:30 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:30 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24921fbd833a31d30f01b712521f0e5ff9dc899c79a852928831d6998eb78b81`  
		Last Modified: Fri, 04 Dec 2026 03:10:48 GMT  
		Size: 83.7 MB (83674316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b4dc15ae5aa2aa551da3cc99f361003a2f39dd20d1f02c1f25156d577cbada97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3161070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d96e97087f83a3405e9601449a5dc0ba40e8fb44cc3aace7ec85008423f8be36`

```dockerfile
```

-	Layers:
	-	`sha256:7db188b8fc4fe36d788ff1b2588ae2af37d8283cf6bf3f4e2a9f1fc871b291bc`  
		Last Modified: Fri, 04 Dec 2026 03:10:45 GMT  
		Size: 3.2 MB (3151943 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b2ddcfacf0ebe8de378816f805d040f232d42498c211b7798e141231ee1052f`  
		Last Modified: Fri, 04 Dec 2026 03:10:45 GMT  
		Size: 9.1 KB (9127 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:880c91aa91510424fbab41690b208049314118e3b15fc73eab995dc14069490f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125215446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5b3921047ea4433fdb54cc31e47aed1dff23fa5991d02bb11d4ab970d5633c3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:25 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:25 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:25 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:25 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28c64cdb4d0ddbe9b6dae090abdfdc4f034810f397d19a6bf785d82b8d037cde`  
		Last Modified: Fri, 04 Dec 2026 03:10:42 GMT  
		Size: 82.6 MB (82569239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8b0349a7fc801e660935aa5a269f91a8dbbdc9b24a96337ef186cfa923cd71d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3160477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0a9109de4041bb223aa63201d6befff8d6480bacda9caf5465c3bf0d90c1401`

```dockerfile
```

-	Layers:
	-	`sha256:360192af232a8bb797ea3fffa1d07a294a363f3957e238886a8415c6cb48df7c`  
		Last Modified: Fri, 04 Dec 2026 03:10:40 GMT  
		Size: 3.2 MB (3151270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db078812b99103c8331ecb5b893ab790ab97834dd435f9062ed35414482bbbe1`  
		Last Modified: Fri, 04 Dec 2026 03:10:40 GMT  
		Size: 9.2 KB (9207 bytes)  
		MIME: application/vnd.in-toto+json
