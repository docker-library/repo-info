## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:d8a7df806e3735325acf2932fbba9532c887077128f7ad9a64ee8aaae4d9ff50
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ce20192e0fc8ac9b6a03e0940ef0471e408a1371fb5754442a49688768cec5f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.8 MB (172775627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f49accba4fdf54a921a6a8fae22d346d638d5e22eee2bdaab8c8936095e516d9`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029bd032c02202957edcf6c89a92ca5d24f99268af7bece3ff36bf89556b8bc6`  
		Last Modified: Thu, 17 Dec 2026 22:10:13 GMT  
		Size: 118.1 MB (118127443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:9a5736cc4a26f50e2c92871ed67353cb727da371ffed07d368687e4cf41ed417
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e3f7e5c2d11da3c474723aa2ecd8da4aeccbe5c63bdf5f006e824264ebec43f`

```dockerfile
```

-	Layers:
	-	`sha256:c20dd75bf43dc0c003e93a591f5c95beeff11bf2c6fd23f707bca78177c69635`  
		Last Modified: Thu, 17 Dec 2026 22:10:10 GMT  
		Size: 5.8 MB (5771338 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46ae45f888c57d78c575e50304292e4af9f4ddd64c02db0fe0dfa930237378ee`  
		Last Modified: Thu, 17 Dec 2026 22:10:10 GMT  
		Size: 10.9 KB (10901 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:82c99004277b73072c41893e3de8a1f11c8f9643fc31aa6d5d36a08e0e11a7a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171524251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3284fa971c8cb63d88930d0e9da86163d7e007733278c8d04d96f2a4df56d3c`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12cd0427cd6602c6eeac1054e0b41469f9abc9fc79651b093a36d3361b4dd71d`  
		Last Modified: Thu, 17 Dec 2026 22:10:14 GMT  
		Size: 118.0 MB (118013078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2816d06829e1aadb22d50896da45fc20e368f103f64c1bd73c7a69b527995dce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5782681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9df36f9d7b1badfb47f004af06eefbcd0c98b2dfb57390b1906754a5fcafc6ad`

```dockerfile
```

-	Layers:
	-	`sha256:3e73d680de17c22ab454f16a1bce8529b570cdd5993365681130002fada88ca4`  
		Last Modified: Thu, 17 Dec 2026 22:10:12 GMT  
		Size: 5.8 MB (5771640 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85d53b3c2d62ab3e33b28313dbd79b9fb23f8b2a23216d62ec649d8d4a471bd0`  
		Last Modified: Thu, 17 Dec 2026 22:10:12 GMT  
		Size: 11.0 KB (11041 bytes)  
		MIME: application/vnd.in-toto+json
