## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:2ef00e0427a90f2752c0de6cf3dbe41672913b8abf8f9811230006063636fa65
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:80c5fe5fb145f26994dc9891928d7fd4d7303278712b7bcbfa6a5e727c832ec6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131439157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8edc05b65596802ac6a93ef342adfaf290fada6fdad490311efdff9313cdc649`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:42 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:42 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:42 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:42 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a050bc2f302db11d91824cf4582998b1b0120a3043618c7932704f3ce1eef5eb`  
		Last Modified: Thu, 17 Dec 2026 22:11:20 GMT  
		Size: 76.8 MB (76790973 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:aad272425e0300f6aba2e1ce27e6a74a58370cc80b331c4e5c1553435736811f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44989737fd1c0f5c709ca8721aa766550b405cbf9b8651e1798e227a56e95eba`

```dockerfile
```

-	Layers:
	-	`sha256:b49a351d24592cced57a4224f3d21b53fba7dd81f213f9748a395c8fc6a9383b`  
		Last Modified: Thu, 17 Dec 2026 22:11:18 GMT  
		Size: 5.3 MB (5281543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc9a0ab981568666b0183613dbca3b5a58ed324a6731486012f4c2031b886012`  
		Last Modified: Thu, 17 Dec 2026 22:11:18 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:fa8a49ac3fc6155adc6f444faf6cbd42cc548884784f8d3565eb1c0ee9e057c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129581136 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7998d2ef0d95a69f1bd8555a265afb6d8702d649a50e27b608e5997de8182798`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:10:00 GMT
ARG version=11.0.33.1.1-1
# Thu, 17 Dec 2026 22:10:00 GMT
ARG resource_version=11.0.33.1.1
# Thu, 17 Dec 2026 22:10:00 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:10:00 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:10:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c147342489256c12cb0e5cfd84155a2b7fedd961fd926a0b5d924f2e682af98c`  
		Last Modified: Thu, 17 Dec 2026 22:11:00 GMT  
		Size: 76.1 MB (76069963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0875ee897878d346a4ca21b87a401b5c52ac274f396e1ac474708d0147fd1f0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d19ba52222346dd0758c7f9b9726691e39d148e659adbff18836ed9def1466d4`

```dockerfile
```

-	Layers:
	-	`sha256:551a382fa7303e5ec613c0652880e7c7520b91f0b85631bee13d55f738d5f4bf`  
		Last Modified: Thu, 17 Dec 2026 22:10:58 GMT  
		Size: 5.3 MB (5281176 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:013d4e4f661d205fba47cf72837817104f7ce1ca58d118537f1ef44b655e86ce`  
		Last Modified: Thu, 17 Dec 2026 22:10:58 GMT  
		Size: 9.4 KB (9377 bytes)  
		MIME: application/vnd.in-toto+json
