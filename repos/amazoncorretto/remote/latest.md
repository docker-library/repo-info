## `amazoncorretto:latest`

```console
$ docker pull amazoncorretto@sha256:9cc8b5e897fa7b0d855a8b50a75b2fed5327c9ce848542f1feb268faab2ee6e0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:latest` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ffdfd298af2cf5d6b4c179e7cd393749cf3b3a133708a866934d88c59922fd79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.8 MB (172750160 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a74074123639f99ad3dac3f59118e44d8a17fe9f587c9096876b82e7a2ceb551`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:34 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14be62229bc0c5bff74c173ec6e8d14e4cc532c154dd6c5a3e9b04d9e5b00be6`  
		Last Modified: Wed, 09 Dec 2026 22:09:53 GMT  
		Size: 118.1 MB (118126616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b4f46c2d0e4180c0ffa97303cbc6848e2730833de784c088349088f62e78a698
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717220 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e752a64a1cdecbe98b0255b99c29766495b14e2901b6dbe425531ae9f38b7af5`

```dockerfile
```

-	Layers:
	-	`sha256:49e7e7490e1fa8f9253169b8453543fb01bd393714ccdf739aca35f4c7bd3c34`  
		Last Modified: Wed, 09 Dec 2026 22:09:50 GMT  
		Size: 5.7 MB (5706320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57276fbf3c949f98ad60a547d7c3f6f3c846793718f84bc31f226744736c655f`  
		Last Modified: Wed, 09 Dec 2026 22:09:50 GMT  
		Size: 10.9 KB (10900 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:latest` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:f09c328e90f62a33c8ed83fb766982c63935143db8385722cd78ec43e9c53b6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.5 MB (171499816 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8b31d55732f4ea1f1ec7f441656a1ff774dee7fe8153bc08480d3b6c5c765ff`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:39 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:39 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:39 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2d42599afdda55ccd9544cc40ce2635dfddd529f91da6542f2e9e1ed401176`  
		Last Modified: Wed, 09 Dec 2026 22:09:58 GMT  
		Size: 118.0 MB (118013529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:latest` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:da719c9d96813682cabd2b118b2aa041bd5f49362794b0dd2e1ed66168e1d758
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5717662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f9b0a08bae845d0cdddb3e7b69ef7a93ad8ba53632dc1067fe3a6d3f7bd398f`

```dockerfile
```

-	Layers:
	-	`sha256:16101ffe5d4b62165e1a4e961640ceec3b11cbd35a13242c313feeb351430545`  
		Last Modified: Wed, 09 Dec 2026 22:09:56 GMT  
		Size: 5.7 MB (5706622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d02acd0aa50d64dff4a958ee68ba2783d4617979ba85d80cdd7faff34723062`  
		Last Modified: Wed, 09 Dec 2026 22:09:56 GMT  
		Size: 11.0 KB (11040 bytes)  
		MIME: application/vnd.in-toto+json
