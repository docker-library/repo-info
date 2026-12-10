## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:9772f2e9b55f1033ec60e5c0d2be39617cdb2842b6a51e049a279e4ae467c6fa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:031dfa48a23c8f8b79f1c850caacd51bcd8b84b0d604e324b652c474f00c80fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.1 MB (212052386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92f56ee4763f06f23e4ad1fe24ae8d562d14720e2aa52ff72d53f5593639511c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:07 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:07 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:07 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:07 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:07 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f88f13b57c70d1adf503ecb78896d5b1fbb1b555d69c7212c2251e6dd09f690`  
		Last Modified: Wed, 09 Dec 2026 22:11:28 GMT  
		Size: 157.4 MB (157428842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1a3c4615affdf65ea25192e0a07ab47ab10f7b678a9c9120ed83d9101f54b84d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5340302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b82969f3cdc47cec877e25be3c70de5f94f4b6db06a108518ddaf7d933651b5f`

```dockerfile
```

-	Layers:
	-	`sha256:a5996ffce09342cd6022e524e73ca69eb594df1a5d5fcd4a8ce2fba258820418`  
		Last Modified: Wed, 09 Dec 2026 22:11:25 GMT  
		Size: 5.3 MB (5329587 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f5425dd670a0df1133540d2d9027e96bfb83b446f67c50c70a8358e0e5d7104e`  
		Last Modified: Wed, 09 Dec 2026 22:11:25 GMT  
		Size: 10.7 KB (10715 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2e5a54a3664c2e50438208f831e85e858820fa157699ee6c7a65b08c6b6b3255
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.8 MB (209778705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc2413c8ceff4931a88edc5b9f0560a70b60f54bcbb243445fdf95cf05b6b7f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:48 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:48 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:48 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:48 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:48 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da674e4f1c06f823453d968bb3d1246c3c398d50d674f38dcae2ffa766584c90`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 156.3 MB (156292418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:89dfc6f46eb75f744d0e3f05caaa220896a91f150b04974c9611c469fa7a1991
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5339398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d7c614652e303429137fcdd9b688ec7212a7e3fecbbafa45054ef8835996b95`

```dockerfile
```

-	Layers:
	-	`sha256:f68646ff412b15b581ede439cdafef86b6b682b8624c2d5c140628a4f385aaf6`  
		Last Modified: Wed, 09 Dec 2026 22:11:08 GMT  
		Size: 5.3 MB (5328554 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:318cf78c695c792362f5ac4649ce596b6c7caaf9947c95e93199b772105919b2`  
		Last Modified: Wed, 09 Dec 2026 22:11:07 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
