## `amazoncorretto:25-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:8dfed5372254de7f34c3d16602172119845cf67c34e4fccba620feb223c8c9dc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:dfcb68cad0db2a2441edd53bc1bcfe4430d073139b03ad0cd24d9a739cc95fb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.5 MB (148526683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7c48a578a75d9ae5a2f50b2fa15558eb815a7e21fa6bc64cb9e0c52c03f4331`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:05:04 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:05:04 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:24:01 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:24:01 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:24:01 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:24:01 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:24:01 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:24:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:9888c9cbdd96cc6ce836d99dd5b116d61a59b19b9461c38d27c9aae862c6f804`  
		Last Modified: Sat, 26 Dec 2026 23:05:15 GMT  
		Size: 45.8 MB (45758768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca79beae3f93671fc78482181300aa56dc09cab970cba34d2436c65f019b87b1`  
		Last Modified: Sat, 26 Dec 2026 23:24:45 GMT  
		Size: 102.8 MB (102767915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:875a989529781aacafb6cbcdbc5b1bdfe88b0f09a0107574a96efac821fe60a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2985178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b042a7cae151184cf6190ad8ac4d2e8685162d859836f77d9591b5e94c7f4918`

```dockerfile
```

-	Layers:
	-	`sha256:3407ad430ec4868bf9d05f409b25fa3f2c73ce1e4d89b4a08da2dfd30b5c2c83`  
		Last Modified: Sat, 26 Dec 2026 23:24:42 GMT  
		Size: 3.0 MB (2976226 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa5926f8d26864ada504f5723d5a9dfc0d0870db5f521c356aaf38f4b40155bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:42 GMT  
		Size: 9.0 KB (8952 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:d3a3fc562283bf8790aca188ec2cdc52090a792dafeef0aa5c36cd3ffdd6ae47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **143.8 MB (143819356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30dfb18aaa817f71595f7ead0d7702460a92fcdb268f38d5b246a24100ea5056`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:31:00 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:31:00 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:31:00 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:31:00 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:31:00 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:31:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:f7f2a8e07b6405bd2c2f71ae4672bc0e3b3838cb1f1f3b330eca4d53568d7acd`  
		Last Modified: Sat, 26 Dec 2026 23:07:23 GMT  
		Size: 42.7 MB (42749530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c25f3882d66b5caf516c9d20773330f3e0556c16d7686d630491015c5170269`  
		Last Modified: Sat, 26 Dec 2026 23:31:45 GMT  
		Size: 101.1 MB (101069826 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:0893707412efdb5f3cdb3cac734d8de2a9dfad993abe25201fb252a23206e188
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2984594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7229b667afb5d7caafb70e38d856f0dfc864707f47486578d10496c3c8f9c9d2`

```dockerfile
```

-	Layers:
	-	`sha256:31e550ec0130fe752c2c28146929a6c558eedf4460c1a70ec4aa196fcaacd463`  
		Last Modified: Sat, 26 Dec 2026 23:31:43 GMT  
		Size: 3.0 MB (2975561 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db9d552a0019a4d47f80d9c904eaebd4d7753395524489e3a98c02b28f0cf8f1`  
		Last Modified: Sat, 26 Dec 2026 23:31:42 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
