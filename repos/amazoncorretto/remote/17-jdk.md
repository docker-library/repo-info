## `amazoncorretto:17-jdk`

```console
$ docker pull amazoncorretto@sha256:63909ab3207e3069b87acbdde86854b19f0ced86bdd71a2c08ea9aacd0b9279f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:d3d624f3f1d38b4044a424397bd7216354426d626ef31312bbc017d86dba67f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **212.1 MB (212078330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1b66c3ef3f7f23b30cd4eef3051239aa54acd431d509cf4fc064c154ff64f5f`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:33 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:33 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:33 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:33 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:33 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:33 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed27fbbad9e79284561195f9d13912b719c35788be6dc7215f0b9bf8a676131`  
		Last Modified: Thu, 17 Dec 2026 22:12:16 GMT  
		Size: 157.4 MB (157430146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:947ce8c3114d86fcc48de6bc336e43bbadaa755851813d9c0abc9b812c2fee92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ad3958a30bb7f7a61c41753be5d0e9a6b1ad2e1cd66eda4bc776273cec32291`

```dockerfile
```

-	Layers:
	-	`sha256:25190a4ba0a50bbf4c48ef0bade5b91668868e627e55ef07506de42691e4be49`  
		Last Modified: Thu, 17 Dec 2026 22:12:13 GMT  
		Size: 5.4 MB (5377259 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3c1260a04e33499140519803fb23e76bc22706d84e1393ed84c926a6f493147`  
		Last Modified: Thu, 17 Dec 2026 22:12:13 GMT  
		Size: 10.7 KB (10716 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c96a89158d371dc0fcca6e363e870e6d9b73438bcb4592099a379b4c27abcd5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.8 MB (209803983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e2031a71699e45872d387bcf46bfc20c1392efe78946143ac5dd063b8b12733`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:11:39 GMT
ARG version=17.0.21.1.2-1
# Thu, 17 Dec 2026 22:11:39 GMT
ARG resource_version=17.0.21.1.2
# Thu, 17 Dec 2026 22:11:39 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:11:39 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:11:39 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:11:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11c8c0fbd782ba75f77c9cfc8a234c50763d218ea8390a1f7bb23700a1e9429d`  
		Last Modified: Thu, 17 Dec 2026 22:12:24 GMT  
		Size: 156.3 MB (156292810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0e4a01041eb90a89e5e6decdea00b8e5e107d04240b2fb9210e054ef0c853298
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5387070 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e5261669550267a2cc8668f57d92e42a973f6bbcf63846fbabc139b50431c83`

```dockerfile
```

-	Layers:
	-	`sha256:336a37fd82440043a716c143571f84c8cd86e0cd70343bae0138d26306fd126a`  
		Last Modified: Thu, 17 Dec 2026 22:12:21 GMT  
		Size: 5.4 MB (5376226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe2acd25f2fb8c08e2e8a303b7dfde524e07d0b17513df396997f9a420b0ec55`  
		Last Modified: Thu, 17 Dec 2026 22:12:21 GMT  
		Size: 10.8 KB (10844 bytes)  
		MIME: application/vnd.in-toto+json
