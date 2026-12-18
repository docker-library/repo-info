## `amazoncorretto:25-jdk`

```console
$ docker pull amazoncorretto@sha256:83f7ed2ed55120ab949ab43830485527d0597e5e2c3d76b280a2bd432d12d18e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-jdk` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:84b86f379f8e04caf7b1ddc5326411f5eac161dbcdd2b547de7023902be7f5a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **244.3 MB (244296098 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0343c8e2ce6a094254a9db8b3b10abc358e2672376455cb7669ee8abb956202d`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2688c3771fc6b08c1e97089280057fe8a436768591bc1ec6ef9feab52d0eb6`  
		Last Modified: Thu, 17 Dec 2026 22:13:58 GMT  
		Size: 189.6 MB (189647914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8c86671f73492f5365208daa057efd2c8ee69048fe31ed9c4aa3f9600c4d33fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:438f23b55c113897ed3c9f21226eddb126e55a40bbf915845d88c31c380052bb`

```dockerfile
```

-	Layers:
	-	`sha256:c46cb0b91a8714feb636c06f9603e7c2f1fc270c61909a42a406ce4c2b483113`  
		Last Modified: Thu, 17 Dec 2026 22:13:54 GMT  
		Size: 5.4 MB (5391236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c52073df16cedb0dfb38948a1dc2c0adb7b8cee61cba73c779fa635a59d3e95f`  
		Last Modified: Thu, 17 Dec 2026 22:13:54 GMT  
		Size: 10.7 KB (10706 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-jdk` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:ef92b1b66bf871fdd47d8c6349169f58c8409264e5db648aa438493f7734ebfa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **241.0 MB (241045442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ee9d7ec180b469e1c79ce991a7d65e56b78ee45c99b7d6a71c0dd371e9790ad`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9829c9bc6e17631d3ec6f0f7387d56ec403771aea7706ef31a3950fa064e42d4`  
		Last Modified: Thu, 17 Dec 2026 22:14:02 GMT  
		Size: 187.5 MB (187534269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-jdk` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:8a93dc3f09bef39f962546ceef2aaa579b9124e0e7f9b03eb99cbb5853fa8272
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4722799f672d619493e4752c5c6cd7ef08abf09e07151078ceedf698df2252c2`

```dockerfile
```

-	Layers:
	-	`sha256:54395255f839a6c9555adcb87ab091701a5cfc3135c8ef3a2b570932d88b6ed9`  
		Last Modified: Thu, 17 Dec 2026 22:13:59 GMT  
		Size: 5.4 MB (5390217 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3af1b4120b52a86ae3de589dee23f9bc13cdf44faa223b9e953dcd2d362ff721`  
		Last Modified: Thu, 17 Dec 2026 22:13:59 GMT  
		Size: 10.8 KB (10834 bytes)  
		MIME: application/vnd.in-toto+json
