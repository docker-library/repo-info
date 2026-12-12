## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:e7fbeba05a71a4515af22b3234ec2ee1feaf979e29939f4d4a3fd2eef9a7ec6b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:ca6972084a3934ce52afb53751f4c3244481195457edb814893d516790c28a5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122942085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cf8313586b5172f9b98f2e1ae72073ce732930f0a7a0cee3ed8045c445f0bec`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:03 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:03 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:03 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:09:03 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:09:03 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:03 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:41147aa73d2ec65b5ac6804dd8ae13a67e5061d169ce9c9a81e9ab0571232597`  
		Last Modified: Fri, 11 Dec 2026 23:59:15 GMT  
		Size: 45.8 MB (45764865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57ca548aabe2a84b8e5b2bb863e5386e8ada82e079e137c3f0fc747177b006c8`  
		Last Modified: Sat, 12 Dec 2026 00:09:18 GMT  
		Size: 77.2 MB (77177220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b97530425a8f9564378b127188ff7ebc4800e0a5f6ca5e464757d18e911d2457
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72ed041cb0456805c670b2ff244b2fa15fd7221a8ab3e851b2b43ac549bcd6f6`

```dockerfile
```

-	Layers:
	-	`sha256:d17089247a4a3108d4aa5dcde249322037b41429b336659cd2760be6fc713b87`  
		Last Modified: Sat, 12 Dec 2026 00:09:16 GMT  
		Size: 3.2 MB (3165675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0684a9e956cb092fc38e3ae75cf34d658d88b6b972d56336ea96012daef30d1a`  
		Last Modified: Sat, 12 Dec 2026 00:09:16 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:7261b034c3ada72125ec88862aad225af87f6aea5ad7c1627476781c5ebfe926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.6 MB (118616524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85b54ff336fcd8e2440fda1a20143a67ba0470f47f809cfea3abec4bd324cd25`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:55 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:55 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:01 GMT
ARG version=11.0.33.1.1-1
# Sat, 12 Dec 2026 00:10:01 GMT
ARG resource_version=11.0.33.1.1
# Sat, 12 Dec 2026 00:10:01 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:01 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:0ce5b4efd64fb212fe2ca9758b7cb51af51652334e6583f6d207409193195b9c`  
		Last Modified: Sat, 12 Dec 2026 00:00:12 GMT  
		Size: 42.7 MB (42746504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e51548981ac313bd7fe5e68464234c114bac97e0f394f1205e3fb581ef0270b2`  
		Last Modified: Sat, 12 Dec 2026 00:10:17 GMT  
		Size: 75.9 MB (75870020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:bd3a68b9c1fed2b800291df398d69f8ec22569fc9599c0f47e9facaec38bf8eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e63e61a3d2ee183636aec9ea4605d43dc37b9b7ed1914dfbf871d4bef221170`

```dockerfile
```

-	Layers:
	-	`sha256:cb331b63398e75cd963358691926972e31899eea262d6b2c8c215e2e77c70213`  
		Last Modified: Sat, 12 Dec 2026 00:10:15 GMT  
		Size: 3.2 MB (3165831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7e3c177662bb083ad0518cc56b87bba5292f7908f7e74708113bcbb638edef5`  
		Last Modified: Sat, 12 Dec 2026 00:10:15 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
