## `amazoncorretto:11-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:8eb41f483a89b551796ab1f67bc36b51f9482be9cf4fef042fad24db50ca5f49
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:425a5fe9adf232134d583609a7f31c9877972973684aefee968f973955fb8789
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.4 MB (131439526 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3e8f996f7201b86ca265d4255ff8705fcbc4d6e282e642502e415d9645d4a4d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:34 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:21:34 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:21:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:34 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa06b5ac5e8f7c2716795289e190622e57808adc8bebe6d152eeba82de497674`  
		Last Modified: Sat, 26 Dec 2026 23:22:14 GMT  
		Size: 76.8 MB (76791373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:36540b5f03978071a08a6d771beeb1d45248647bd6d1f80716f312122403ae37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e69942d4b8a2af03d216d5ac3030f0a2c533d37e55a78d70a6f015c4bf70f59`

```dockerfile
```

-	Layers:
	-	`sha256:bac65d067a1dab6407e7e0e63ac448f0f7535def6ac41a13349aa9ab79a2e113`  
		Last Modified: Sat, 26 Dec 2026 23:22:12 GMT  
		Size: 5.3 MB (5281543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1740f66833ffa18599ffeb97951c619728474386c0661e29da77eca3b096af45`  
		Last Modified: Sat, 26 Dec 2026 23:22:12 GMT  
		Size: 9.3 KB (9285 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:baaa173fdef408260d3408ba64368dfe397107be5022c9a870e309c7fa9becd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129579989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8584ddc3533ab256e80c5052fad8c29d92138f9e93fb375aeb77dc9815bac25f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:07 GMT
ARG version=11.0.33.1.1-1
# Sat, 26 Dec 2026 23:28:07 GMT
ARG resource_version=11.0.33.1.1
# Sat, 26 Dec 2026 23:28:07 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:07 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a2049f32ec575b0171fc96a802fcc058833fba52c5eb3d35fb15782dcd0ce6c`  
		Last Modified: Sat, 26 Dec 2026 23:28:47 GMT  
		Size: 76.1 MB (76068363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5386062543f032b486aa48b2e2a2ac1d394c07660cbc95e3ff5118284c4caa0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5290552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bc8e861fa79932b2e5ecdc8a2e8eec0e5a6ee5d7b82ebcf305f106c7a8faae3`

```dockerfile
```

-	Layers:
	-	`sha256:df69e46e69a4d0467e214d5e1961b449616077064accc50d7c8fcee3be4bdc6d`  
		Last Modified: Sat, 26 Dec 2026 23:28:45 GMT  
		Size: 5.3 MB (5281176 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8adbc416840662617b60218ec45c1dfe72349bba389465f76bc2359f27e73bf0`  
		Last Modified: Sat, 26 Dec 2026 23:28:44 GMT  
		Size: 9.4 KB (9376 bytes)  
		MIME: application/vnd.in-toto+json
