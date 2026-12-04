## `amazoncorretto:17-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:f553524c5f9a91f35d00e0194e9def8ce6a75ddcaccc95cf66751361b5fb9b81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e668eb5643a2c03c50cb9e4e866c9990e92f25a57556cfad109947bc64f9ea1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.1 MB (127110604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e55efad2e50613d0e6b09065819025fa7e867ff0aa84c8ab1c86ae3952b05849`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:12 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:12 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:12 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:12 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:12 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b30e59b1ae1f0832c2c43cfec9edb79220852bba2f0583ca6911b535f864b503`  
		Last Modified: Fri, 04 Dec 2026 03:10:28 GMT  
		Size: 81.5 MB (81466257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:ae0820f1a90d9d1f081ee20978db094db27cbd0e30988ccfff5f665b1078174a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6490f5a1d0a1517d495e11fb4f0d3df7475a638bb65fe1000b37d4314ea8b73d`

```dockerfile
```

-	Layers:
	-	`sha256:9a08f5d0652f56face38dbbd34857de8419dc482e7795e481ccac6d37c76b030`  
		Last Modified: Fri, 04 Dec 2026 03:10:26 GMT  
		Size: 2.9 MB (2945929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2066bb1f27e89bf6a099f9562227110cdac5c45ce7ce83b35428b3f774860975`  
		Last Modified: Fri, 04 Dec 2026 03:10:26 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:e2a9b175e1277601cbc4c8d925b27ca8c3fe2840e8e94ed2cb91f506a0e3267a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (123041752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a6483d40464da4237f61ab59df3537c9ecd7bb1b976ea4f22c80fe2e106290f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:10:22 GMT
ARG version=17.0.21.1.2-1
# Fri, 04 Dec 2026 03:10:22 GMT
ARG resource_version=17.0.21.1.2
# Fri, 04 Dec 2026 03:10:22 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:10:22 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:10:22 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:10:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d518740db14731553a6b3cea3b7c05a45fa77b290a840706682631a8633986d`  
		Last Modified: Fri, 04 Dec 2026 03:10:37 GMT  
		Size: 80.4 MB (80395545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:b07b5638872fea3c754b64a5107a8c8d0a5a9fa6d91f3741a186df637daf2bd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2954289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68d63c73277444ca0aff281a124ad5da7b42b7e9ff75b30166b501805760487a`

```dockerfile
```

-	Layers:
	-	`sha256:9c59f10d5312892bca1b761f2b64af57b063984c951d1f82e74effb22d457ee5`  
		Last Modified: Fri, 04 Dec 2026 03:10:36 GMT  
		Size: 2.9 MB (2945253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f079eaf84e4b4d90bd0bafdf91ce847cd5a3c4b3810f81f455c21f65788be9c7`  
		Last Modified: Fri, 04 Dec 2026 03:10:35 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
