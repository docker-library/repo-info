## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:d361cd19cf5b314e099d832e4ae734f8ef3608f3a880975585dfbb5e7f7ab02f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8e751d77945595ace9587667ba7f18c98c875e5f5916008cf18f02ea91af1277
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.7 MB (172693887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c94e9a35e0e35b6a6307eb29f851aaf639f9f77abd99198b4b399ad466d3174`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:56:17 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:56:17 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:50 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:50 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:50 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80e06b264c33dc5e96d4fc3be52f2b1850284df34324e9b1e1db513d4a5bf1bc`  
		Last Modified: Fri, 04 Dec 2026 01:10:09 GMT  
		Size: 118.1 MB (118128053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:54833628dc10d10ae2ea1e6c46b496ade6e2d7ea47a9aa7481474cf18724b7f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65ba466c399314200e1815f59e68aeaaf58b4be8e9bcd75d7acd57d872909aa8`

```dockerfile
```

-	Layers:
	-	`sha256:651b07eb1d14f61e17955014507ba441e11cfccd93a8bb7a9daceb707bca54df`  
		Last Modified: Fri, 04 Dec 2026 01:10:07 GMT  
		Size: 5.7 MB (5706234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29550b298078d8a15b0ee4eed402cac8916b454a9a69890e07fec9c3ed8a8324`  
		Last Modified: Fri, 04 Dec 2026 01:10:06 GMT  
		Size: 10.9 KB (10901 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c6fe2337abc28dce3ce73ce850128612404310589675de4d28381a5a51515bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171464130 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a93a925d0d93791116ec95d680d39080be520f666fc084599b2a6622c11608e4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 00:55:28 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 00:55:28 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 01:09:14 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 01:09:14 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 01:09:14 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:09:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3688a1ecefdf75ef2774eb3e799040667eb55c16cd60c63d179859ddbce2110`  
		Last Modified: Fri, 04 Dec 2026 01:09:33 GMT  
		Size: 118.0 MB (118014761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:4bf3c7943d2e28b818ff004e2c9d885cff1247a72dd74ce4252d865dfd7a0445
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370e28b67f75ed7fdd25342fec821808a73a1d532279aa8dd15d52d7c8585321`

```dockerfile
```

-	Layers:
	-	`sha256:cdd068918fb26521d690eba217f613aa7f8502ebf56e73813b0eff7aff18ac51`  
		Last Modified: Fri, 04 Dec 2026 01:09:31 GMT  
		Size: 5.7 MB (5706536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4b3019ec91bdc60e27770d8d1ce4ffe923e70bab33b5455adc3a331a055fa36`  
		Last Modified: Fri, 04 Dec 2026 01:09:30 GMT  
		Size: 11.0 KB (11040 bytes)  
		MIME: application/vnd.in-toto+json
