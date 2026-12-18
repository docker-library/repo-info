## `amazoncorretto:21-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:51b9de15f321a9b54c5f1726db26139a244ab724a304b8c58ee0b5ca50be9611
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:966958606e0ed15c6ee09eb93fb2f2e68a7010669a6edf97d736dded0bf84f0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.2 MB (144160539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d284459171659729e59771c3c4f667bc1f7ed0d0c793346d41248cbc685d6483`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:44 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:44 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f60621a1cccec87683aca7083eb7e5b57c82235a1e835cece4de01c2cde6cca`  
		Last Modified: Thu, 17 Dec 2026 22:13:24 GMT  
		Size: 89.5 MB (89512355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:5155318bc56061f98281264eb70a7f13b0ae6cbb46007e97d3fe5e62072be4a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5252149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b06a0f065ed8df720beec2ec3826f41ed6b9671afa0349be47cf7b26b956e8a2`

```dockerfile
```

-	Layers:
	-	`sha256:7a7343b324eea3fa15a6f8b9788ff079935df569e7e18f1d6636e6b1eeb74bef`  
		Last Modified: Thu, 17 Dec 2026 22:13:23 GMT  
		Size: 5.2 MB (5242888 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8549c29cd44e2002c6ac1ff58b84f7ca7074a4df60b8ec07edbd44fb6dd52b7`  
		Last Modified: Thu, 17 Dec 2026 22:13:22 GMT  
		Size: 9.3 KB (9261 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:71f499ee6522c4d984a69cc6b4815e77f38f8cf845ce137097d9ce4ae6c34a1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.2 MB (142154818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12273c8380d2b852f8d3ee44921db8a6748614358a7901b3fbec707cdef3b735`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:45 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:45 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:45 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:45 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:45 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0478eeb6cb52ff69b15d5499279a75732292ab77183528f1def4306df56c7a23`  
		Last Modified: Thu, 17 Dec 2026 22:13:32 GMT  
		Size: 88.6 MB (88643645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a2bed65481f44075bf3914f9e0989ed90e47a3351c7d9f892fb05be6d6be9019
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5251045 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a84b971524f9d86e776750da5908c2c7a6909facfe59d023eb0e11c40e1252c`

```dockerfile
```

-	Layers:
	-	`sha256:3df38625d9ec86018ef13a3505f33ab68f25e5e826bb422da8562ea4681dc9a9`  
		Last Modified: Thu, 17 Dec 2026 22:13:30 GMT  
		Size: 5.2 MB (5241691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3c878138882fa3c0cbf354d39c1b61a728b291a50c4d5a68a8c2b3f784bb19`  
		Last Modified: Thu, 17 Dec 2026 22:13:30 GMT  
		Size: 9.4 KB (9354 bytes)  
		MIME: application/vnd.in-toto+json
