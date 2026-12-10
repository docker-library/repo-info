## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:4d631e7d7392e927705491be8352ea6ffe3d8b9819fb118f966024f2074ccc87
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:a4289c4956cdf7ddbd14f81166230a0397528f3408771b29300a3605fc55091b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109363275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b1e051574abf5e5fa1c313ac184a996fb04904b2fae1dac8d864bd2b53f9248`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:41 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:41 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:41 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee8daedf332c78b8dbe4476bf7c28155b24ae9ff19359b79fdb9fc8963c7e62`  
		Last Modified: Wed, 09 Dec 2026 22:09:56 GMT  
		Size: 54.7 MB (54739731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4b993156a81715058793246830e68b07d1c5e011036095f9de12df374a6c9946
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5228149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:251b4e030250eab90a5eda9a2029d2a4bd2a988df5db0d89f6b8fc942d60d451`

```dockerfile
```

-	Layers:
	-	`sha256:56f666d803b54b37525e6bad84f0feb1e9e908c80409030d79bb0e1fbdc54336`  
		Last Modified: Wed, 09 Dec 2026 22:09:54 GMT  
		Size: 5.2 MB (5218363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655bc00ad56ca39b0b28fea248183219951c2ecf0c71945f471803bce3efa6e9`  
		Last Modified: Wed, 09 Dec 2026 22:09:54 GMT  
		Size: 9.8 KB (9786 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e50b25065d9a7482c666bf7500a694302e0f4db69e7937ca624d3b863063015c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.0 MB (107965552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c29f3add3d577bcff1bfd49b71965ea9206ba736cae30b9267e3ac2463fb572b`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:34 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65e4616e42f38e2f88e46b672d8fc90be81cefe4476276c8a63618a82fbb7c4`  
		Last Modified: Wed, 09 Dec 2026 22:09:49 GMT  
		Size: 54.5 MB (54479265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:de3ca3ea4a03c80d08b85ec07ef965b203919b29003171497107688f157c222d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5227935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53534363b1ba47c63b0f9373aae02080ac605003e9e2f8831e8c77a01889b44f`

```dockerfile
```

-	Layers:
	-	`sha256:b7ec580644f2abbbeee90ef6d82a68eaba3f4c2a82d83dfdc8ae8ef1a53a4197`  
		Last Modified: Wed, 09 Dec 2026 22:09:48 GMT  
		Size: 5.2 MB (5218056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30a621b74b26bcd7abe338a6eb794fff0e8a7c9db3b7875b26c758dbb939bd3c`  
		Last Modified: Wed, 09 Dec 2026 22:09:47 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
