## `amazoncorretto:21-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:17376c08beb86346ff14865873ea08284311e57b535d31ca50f0b00efd7dc01a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:4de1ba02476e42afe5fba3f14fcc43b0e7578f7323fdbd583f74748e4a373a7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.9 MB (144891604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bdd13eb1a238fbb674812c4466ec639ed1ff288908df04753e539a1036a634e`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:47 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:47 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:47 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:47 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:47 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:801c586e55b24ad0a045845cf2e50eebcbdcb354de7fc220a709da887c71d3d2`  
		Last Modified: Thu, 17 Dec 2026 22:13:32 GMT  
		Size: 90.2 MB (90243420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:2b530d8a614c324e9e72c0a06b29a54f2eb2469009de2587ac10a809a60662ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5279500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2035b27b19196598c0f14755ef8694bc5ba6fcc3ad7c47278f9f8e544ad2d959`

```dockerfile
```

-	Layers:
	-	`sha256:c69af577f83ecd0fa1efdf5122cbc18c314da29148174a389343daff5597133d`  
		Last Modified: Thu, 17 Dec 2026 22:13:30 GMT  
		Size: 5.3 MB (5270069 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb80a15efa115999bbcf5cbb567e2250eb33ef07703aa8faa787b214791be62e`  
		Last Modified: Thu, 17 Dec 2026 22:13:30 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:a753130f09d8b2151371bf02b58651046b405e3104e29a5bc073e743b302181a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **142.9 MB (142890836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69d00537392f4cefaecab760257c581598e83f8b6276238317cfb1e40e36dbd6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:51 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:51 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:51 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:51 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:51 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf60c9cdd0e9bf7d15592c4e399adbe0463e4546f2509c0fae930d210b8e1838`  
		Last Modified: Thu, 17 Dec 2026 22:13:33 GMT  
		Size: 89.4 MB (89379663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:a5beff2faa002793fe07fb30ee01dbb19e9f333dc3c340f923697e9c35098f2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5278397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e46bd4e82f2f748361878e36a5b85cd5ef2153f28efe57f413c3d802d619d9d3`

```dockerfile
```

-	Layers:
	-	`sha256:7a52465585ef4c02dc1a050c38eef1c5f0310a544bc9bfd6f975cefe0d280f26`  
		Last Modified: Thu, 17 Dec 2026 22:13:31 GMT  
		Size: 5.3 MB (5268875 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be548dab2317a2e440eed2985e111b40270ad45f3e009cc95de1f536f347e129`  
		Last Modified: Thu, 17 Dec 2026 22:13:30 GMT  
		Size: 9.5 KB (9522 bytes)  
		MIME: application/vnd.in-toto+json
