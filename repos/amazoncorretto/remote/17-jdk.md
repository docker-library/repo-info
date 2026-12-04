## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:d661b982e29455a7ee14945d59d89d9a07c379613a0decf9c83a6898bee3eb25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8563c1d3c4187187e20b1c4da13f3582e6c0ee8a0b437e52d10622476a6c43e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.0 MB (211995120 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7335597bcd522db825f5e3511c32580f27ae20c8b767644e095158418ee8b1b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:51 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:51 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:51 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:51 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:51 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec94656fbb879d397a971d6e4477b76cb368fdb2f205c428a9415faf02fd4a3`  
		Last Modified: Fri, 04 Dec 2026 01:11:12 GMT  
		Size: 157.4 MB (157429286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:810710e7c3398a2941ba23b963f7a80f64be2610dd7898875d367af60e38a3eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5340217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eae4a9a522497b2692f5eac28d575abcb7a00c1cf3d36f43f4116b1b9e23cdba`

```dockerfile
```

-	Layers:
	-	`sha256:0e8453d29435c2e29758b74c1d722a84e867ec8a70794b526f3cea8bc020f915`  
		Last Modified: Fri, 04 Dec 2026 01:11:09 GMT  
		Size: 5.3 MB (5329501 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d6e09eacfd8a9000055d99e29bf60900218ec8529988f7ec4971b19fd87cc3b`  
		Last Modified: Fri, 04 Dec 2026 01:11:09 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:ef373f31507c2062e5f629878d6cf81dfecac22dfbb30e5079e15bd201b888a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.7 MB (209740477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a3633c2d318cb7c22def4dc49da77597d8eec4574f4c521cf38e3a080205ca6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:10:29 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 01:10:29 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 01:10:29 GMT
ARG package_version=1
# Fri, 04 Dec 2026 01:10:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:10:29 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:10:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a332c5901977885339d91912ec61fac9adcaacf1ff7ba055a3fa78f03333767`  
		Last Modified: Fri, 04 Dec 2026 01:10:51 GMT  
		Size: 156.3 MB (156291108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c105844f8830b48289981d007134e04471f279caba3f0e45f0198c8e9eb65d27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5339312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61cc78d5f37325c8e1e2b679d95e4ad5c3436df7ebf99bcd8ec3d9cb1916ed83`

```dockerfile
```

-	Layers:
	-	`sha256:da014f4019becf0c8a125d9c140cff512739f0650ca6254d40d6f4cd5a03ca47`  
		Last Modified: Fri, 04 Dec 2026 01:10:47 GMT  
		Size: 5.3 MB (5328468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45fea7e15918170ec50e8650a07c058ae39add05603b2d61b461c0175583de25`  
		Last Modified: Fri, 04 Dec 2026 01:10:47 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
