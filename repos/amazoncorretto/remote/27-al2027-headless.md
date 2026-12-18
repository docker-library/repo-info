## `amazoncorretto:27-al2027-headless`

```console
$ docker pull amazoncorretto@sha256:db3e3df33be4c914c5e6bf6938d8eedfca9286765d026c5617b1e0db4ce77bc0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:27-al2027-headless` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:8a64a56b6afbb3a7307381fb5231e19ffdd2a073c1139fbb47607e511b10629e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **149.7 MB (149741997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3e764032a65538e051e2b8c37258addb5d9ec81cf86b83f3b31bb85dfb555f0`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:43 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:43 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:06 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:06 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:06 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:06 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:06 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:68919e20c69c94f869c1fda3630cd21758dec14176dd344ef1d5a67fd50b8627`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 45.8 MB (45760057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c59496fdd85580c962db9a5a2bfdbb565ff6285be026f22e3c38e515a7361733`  
		Last Modified: Thu, 17 Dec 2026 22:14:49 GMT  
		Size: 104.0 MB (103981940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:571e3612223c13ba2aa7d8ad5e3505c22f95bad5dae4d77728abefe1edb072dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2981125 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f227e5ce924fe9b760e64421699654cc0d99b146e2e4a33d109d53c71dae75`

```dockerfile
```

-	Layers:
	-	`sha256:622dde9ef765fdecf5e107ab07aa0d2e51057f916ce4b85ee4029906a1b7f06f`  
		Last Modified: Thu, 17 Dec 2026 22:14:46 GMT  
		Size: 3.0 MB (2972172 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42bc881ff38e8e5c3d5e8bc8368ace8da5b3de6b6654f99b8ebea67bea1767db`  
		Last Modified: Thu, 17 Dec 2026 22:14:46 GMT  
		Size: 9.0 KB (8953 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:27-al2027-headless` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:0d2a3887000e6af2484b3a5ce1cbd6f1b8768ee8a51d3827ae0889b785c3f70c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.1 MB (145060496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6697c65b02d2e2b936981dc66ac19bb797c401b3cf8958d58fb08f68bb4673d1`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:42 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:42 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:14:17 GMT
ARG version=27.0.1.1.4-1
# Thu, 17 Dec 2026 22:14:17 GMT
ARG resource_version=27.0.1.1.4
# Thu, 17 Dec 2026 22:14:17 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:14:17 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2027     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETTO_TEMP=$(mktemp -d)     && pushd ${CORRETTO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2027.${package_version}.${ARCH}.rpm")     && for rpm in "${RPM_LIST[@]}"; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETTO_TEMP}/${rpm}" | grep -F "${CORRETTO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETTO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETTO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:14:17 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:14:17 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
```

-	Layers:
	-	`sha256:b7a18cb321c0448e205c261cc482fc72438008c533492a02da52c4be08f13418`  
		Last Modified: Thu, 17 Dec 2026 21:27:54 GMT  
		Size: 42.8 MB (42750477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f3c4c90d485c77c8cf4fd75521410ebb21ee67f50a054fa42e1f91230c5ef06`  
		Last Modified: Thu, 17 Dec 2026 22:15:03 GMT  
		Size: 102.3 MB (102310019 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:27-al2027-headless` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:fa282bdbe46ec12e4994f0726d0268a429f532bfbd54e2d838bc0953c05a1ac3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2980536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c45255ed4b79ea045d25675db1f1e7ceafb4c7ecb276dabe1f3a569c50f57776`

```dockerfile
```

-	Layers:
	-	`sha256:28211e0f02ba54bd4d0fc4fceee3fb36131be64d3e38290d1dbf2fb14bb9e7fe`  
		Last Modified: Thu, 17 Dec 2026 22:15:01 GMT  
		Size: 3.0 MB (2971503 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b197ede55884e8d179df93a78682640bff1aea2af58d72f73c38479f347c2e84`  
		Last Modified: Thu, 17 Dec 2026 22:15:00 GMT  
		Size: 9.0 KB (9033 bytes)  
		MIME: application/vnd.in-toto+json
