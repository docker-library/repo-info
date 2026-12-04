## `amazoncorretto:21-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:6b66328416393c30ed2f36a617774ff6349aceae98e1eedfd2964291f0fe8982
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:21-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:9af0342fd52866f00282869c3ead6e386d3a8f8ab76235d6fd14ed7d7c29bfad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.1 MB (134081668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818a643c8becc6773a61e162283fb711c9afbc0b74081d41499c4209e513edc7`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:09:27 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:09:27 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:00 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:00 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:00 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:00 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:00 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:fdb1b12f8078ed9939591638b163ba2fdb1f5d1c77762db8860bad1a7437f827`  
		Last Modified: Fri, 04 Dec 2026 00:57:41 GMT  
		Size: 45.6 MB (45644347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e2d46f848504560c6b113e8f63cebd79209fb4f8e5eb2dfbcccf0964e57cf21`  
		Last Modified: Fri, 04 Dec 2026 03:11:17 GMT  
		Size: 88.4 MB (88437321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:07018cf85d973e3f6a907aab4431b829f1811e4441014422386fef5ba9e43772
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2956511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfed1896464b91dc9501c973698f11fea4a8c4a7e60b91440ea14b8ca168a2f`

```dockerfile
```

-	Layers:
	-	`sha256:4632a317feb1c9daf3557a8dcf601e29936a72ff1ea2f6613bc919d0b3161561`  
		Last Modified: Fri, 04 Dec 2026 03:11:15 GMT  
		Size: 2.9 MB (2947555 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d7c12a0b913b617bd1b6d3283d6725ec3c0fa0b3aa3157ef80f3bc6c80193e39`  
		Last Modified: Fri, 04 Dec 2026 03:11:15 GMT  
		Size: 9.0 KB (8956 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:21-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:2f94a6d44d1bb7db2fde8101d4a9a181f5d487fc496e733be319d78ac1d4111c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.6 MB (129641703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c6b5281f741d2287aead11869da7c57fe707e3e49132faf2b545951fcb1fe88`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:35 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:35 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:10 GMT
ARG version=21.0.13.1.2-1
# Fri, 04 Dec 2026 03:11:10 GMT
ARG resource_version=21.0.13.1.2
# Fri, 04 Dec 2026 03:11:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:10 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
```

-	Layers:
	-	`sha256:ae1f018631d7f9c5082c271eb7946940295a17e8376b9397e8ce63d11cce8c45`  
		Last Modified: Fri, 04 Dec 2026 00:56:31 GMT  
		Size: 42.6 MB (42646207 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10b12858a1e10af66dde73e30e89f6592637b9841669538fdc1b49f788020537`  
		Last Modified: Fri, 04 Dec 2026 03:11:28 GMT  
		Size: 87.0 MB (86995496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:21-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c99e1db79fad7bea15f684d813a80f9b20cac018a8ed142325a1c965aa569e55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2955917 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:034672d02a4d1f28fbe775da301dad232d2750921271a120695f6d3352783e35`

```dockerfile
```

-	Layers:
	-	`sha256:c12b812cd40b038f88cf6a4a91b80a99f1a606c759e5edcf6bd485e8a764977a`  
		Last Modified: Fri, 04 Dec 2026 03:11:26 GMT  
		Size: 2.9 MB (2946881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a330ba6260ee537498369eb0c2d4ac312eaae8f0c955536eccdd330bd14031a3`  
		Last Modified: Fri, 04 Dec 2026 03:11:26 GMT  
		Size: 9.0 KB (9036 bytes)  
		MIME: application/vnd.in-toto+json
