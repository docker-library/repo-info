## `amazoncorretto:25-al2023-headless`

```console
$ docker pull amazoncorretto@sha256:59de9f6a9d900e1563ca3996baf4c4e3cceefb4bef25df465a0f270b45ecfdf6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:67d03253dd66eef9397521605dddc96d8ff7079f9b2fe06200ca74b023ee7733
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **158.5 MB (158494516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cf75bf5117c4f583ce8c3fdf3f1207d01d64f7e05a6a93209b885afa1e5ef28`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:10 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:10 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:10 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:10 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:10 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdaea198f6ee31b066b61e1d5d1d6e5305f5dfd3f46680c4157148c3b47f42f4`  
		Last Modified: Thu, 17 Dec 2026 22:13:53 GMT  
		Size: 103.8 MB (103846332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:1efbd764c631fecace1a29ccca631dcab36f4a0f1ffd5736d6e5093519fbbac0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5262082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64df0e2e8a05f3bb775e18b4edea8e819efed1e979b01d17ff8476ad59d272b3`

```dockerfile
```

-	Layers:
	-	`sha256:b4e6258e6d80c5b8ee4f3d9334115aef84ecc74f97420fa6c0ad1b506b8f340e`  
		Last Modified: Thu, 17 Dec 2026 22:13:50 GMT  
		Size: 5.3 MB (5252829 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f037cb268d323e2a465f96e0d6c5e86000fda3c69c5b33e69ca07a36e0efb9fe`  
		Last Modified: Thu, 17 Dec 2026 22:13:50 GMT  
		Size: 9.3 KB (9253 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:4014c0300f8bf17bf052b61ec66c43398e5d4177ed54f880bb11cf6e05e0faa8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **156.3 MB (156267324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07742d01fa40f62e341b0957467057c89f148ec082bd9aa39e5be4eb24c06ac4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:25 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:25 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:25 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:25 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:25 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddeb387cdbea89fa131565f2d0fd7546c4bcc65b2ecd8dcd53a18e85d7029c41`  
		Last Modified: Thu, 17 Dec 2026 22:14:19 GMT  
		Size: 102.8 MB (102756151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:628313da26fbba4e6863827811728e199daa8270161d0667de8ab5f4056ac6e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5260988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d39fd0963c88fae814321d8dcb100f8112f23e4e76c118d90722988c26087a2`

```dockerfile
```

-	Layers:
	-	`sha256:8e3ac0d3b4808f8dbf20b2f67f45b117810f76cc195c9015f91a2e8233955e7d`  
		Last Modified: Thu, 17 Dec 2026 22:14:16 GMT  
		Size: 5.3 MB (5251641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2513176d63683c26c8297b69639950a0605576b692a820f396086019e8fcccfd`  
		Last Modified: Thu, 17 Dec 2026 22:14:16 GMT  
		Size: 9.3 KB (9347 bytes)  
		MIME: application/vnd.in-toto+json
