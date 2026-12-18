## `amazoncorretto:25-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:9eac6b96a6022f1d038d6141f7d04377b7f8ace313df2242aa1e930508e93a6d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:25-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:e16b07986d46577290466b091725017bac4ccbd1c858e26238eff906d4f0905c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **159.2 MB (159222711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4082c96b335b5a44a2f86948a5bd0ff60b5c6e1f011f101aa05d179f1d85a046`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:34 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:34 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:34 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:34 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:34 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94a97f35b0a9b13b250f0bd420694723fb135f7ae8a87316c28e3314277832a8`  
		Last Modified: Thu, 17 Dec 2026 22:14:17 GMT  
		Size: 104.6 MB (104574527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:eafdf1aa4edbaee49c89c75cd308e5a678ef3212e87ffa1eba34b2b49fdd1eee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5289430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a8699ab0348edcfddb37113e15af95c75d1c330b4086dec4d6ed244cd350cd2`

```dockerfile
```

-	Layers:
	-	`sha256:94ae63217464b95c0973cc8c93eacd8084697a6425e922f171e52362b32feb7c`  
		Last Modified: Thu, 17 Dec 2026 22:14:14 GMT  
		Size: 5.3 MB (5280006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae8652c2e8142553861904b1b21806bda6115f92c23f8c5e7fbd51dae0868042`  
		Last Modified: Thu, 17 Dec 2026 22:14:14 GMT  
		Size: 9.4 KB (9424 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:25-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:65009be6dd7d0992e7dc8332c6f706f6b2906e7c889a78c697825c9d96ddb193
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **157.0 MB (157014759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baa0868174bee0f301d0f2db368c788089cbdcbae84c4e8729b8acb0e36934e8`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:35 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:35 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:35 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:35 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6b9738b74c6e0c3ac2771143e3221a81fcd61ba18dabbd0968b2bb58d041c7d`  
		Last Modified: Thu, 17 Dec 2026 22:14:24 GMT  
		Size: 103.5 MB (103503586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:25-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:806c726c6aca26c324dabfcc58433a35ad522eb2e6c3003fd822b3099ea032c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5288337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3bba333d62b063301b8edc7a641779a8919431523ddeaefe54fb7f3b410ed8c`

```dockerfile
```

-	Layers:
	-	`sha256:54d71f9a64f57e8fda70ba5ba675144232259a086486e4e4b7c2bb91c351e1c1`  
		Last Modified: Thu, 17 Dec 2026 22:14:22 GMT  
		Size: 5.3 MB (5278821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6dc876e148c1d7781b59a02f2d16bf19ace553afb3232025500aaa624e62dcb`  
		Last Modified: Thu, 17 Dec 2026 22:14:21 GMT  
		Size: 9.5 KB (9516 bytes)  
		MIME: application/vnd.in-toto+json
