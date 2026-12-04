## `amazoncorretto:11-al2027-headful`

```console
$ docker pull amazoncorretto@sha256:3601dbbfb671d85b0f81cccfe9fad154617433c95d47c0fd22a5164d521efa81
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:11-al2027-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:cb56048cc84c73f6000252ca77fc436c416d0609f49b042ad52351377edec47e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.8 MB (122822525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49b0c99939d6d7a2a026f04a3e701ee0823d1331050a9a9a03e356fac3d30c67`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:43 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:43 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:43 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:43 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0af23d3fd60060f2b1c9da405697e9e5e0e627394f921c4f93d03240cf1d0fe4`  
		Last Modified: Fri, 04 Dec 2026 03:09:59 GMT  
		Size: 77.2 MB (77178178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:99902ad4ac8c62f96150d08a7f5f9b140eed6af9930bc1455a2c3ef1e242ee74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:970ab07995dbfe73273df151715ce9f05137308445aed8c856a701d4b4bdfa5f`

```dockerfile
```

-	Layers:
	-	`sha256:59d61d323311e37af49f500dc961871a83c001d4826c5a61375d7eeac77b2447`  
		Last Modified: Fri, 04 Dec 2026 03:09:57 GMT  
		Size: 3.2 MB (3165047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3c51e272981433a9f990f2d70c0dec7197e8506a1b5178a0fc7346e84b4f329`  
		Last Modified: Fri, 04 Dec 2026 03:09:57 GMT  
		Size: 9.0 KB (8984 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:11-al2027-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:481df2fd482ab51cd53296521e5a70a2f8a68f3befebd28922003ccf4063ae0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.5 MB (118517516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2fa35ee79bb5eb4048acf464fdd041665e18f3ea2429ef3d5d5623547dd2bc4`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:47 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:47 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:47 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2027.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2027.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:47 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:47 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a544661dfe9c2b06362593860fc54a8faf760680f68a9b67ccd0780cfc219e4d`  
		Last Modified: Fri, 04 Dec 2026 03:10:03 GMT  
		Size: 75.9 MB (75871309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:11-al2027-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:7caab3c3f53ab0eafd4be8cc2c842a28760f95439c931ca7a888cedaa095a566
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3174268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1cc6991f470bca3b4884fc287b3589631b20aa7cb4176bf35c11e8491a69f26e`

```dockerfile
```

-	Layers:
	-	`sha256:041fee7494653a6529255e1c7d8a5337603436bc7b93f739ed06b6cacf7f6c6a`  
		Last Modified: Fri, 04 Dec 2026 03:10:01 GMT  
		Size: 3.2 MB (3165203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51c8d3ab6bac720f9f6862770543f6407808256f36f5b96bbe94b7a4c2f7d128`  
		Last Modified: Fri, 04 Dec 2026 03:10:00 GMT  
		Size: 9.1 KB (9065 bytes)  
		MIME: application/vnd.in-toto+json
