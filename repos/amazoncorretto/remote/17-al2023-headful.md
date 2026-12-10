## `amazoncorretto:17-al2023-headful`

```console
$ docker pull amazoncorretto@sha256:1f97305063cda6e6e0c8a8c586765843f43b5afafe14c4a82afc4b7e39a13e08
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:17-al2023-headful` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:b15eaedcc040a536656086513f2bf6f3a30b6593e141a0c9470a95fe893bc85c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.0 MB (137971169 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de23e7c62c4c6aa34a4a6ab4f8e6e91881d42fa4bbe7c843db39af71b2d8e531`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:04 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:11:04 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:11:04 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:04 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:04 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb4dbb16657ad1af6e8080a2dc29520e45eb0077d8498d429b7c70ce3b93735`  
		Last Modified: Wed, 09 Dec 2026 22:11:21 GMT  
		Size: 83.3 MB (83347625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:02d0406c933d7621a63d6f97c03d2ca79c5093a9a167207f28a0e4ffecca24fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5232074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cf9d8d02be693a5c4caa1345a00bebfbe7aa60f7d4acf814023cdaba186255`

```dockerfile
```

-	Layers:
	-	`sha256:0a022216588736b2210876ad1ea7756d56a2e2849dc1f4f4265118fb04abda68`  
		Last Modified: Wed, 09 Dec 2026 22:11:19 GMT  
		Size: 5.2 MB (5222643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b2e20055f606613e280a388ff93b709f676846c329c09219e21ea36ddfdcd81`  
		Last Modified: Wed, 09 Dec 2026 22:11:19 GMT  
		Size: 9.4 KB (9431 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:17-al2023-headful` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:74f108f7b2543d79bf19db8710050989bb9283bab57dee368d5aed340e8568f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136277606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c81ee4b0b5dd0f02777962f3fd5cf5101cf761f073366afd12a20590452a6755`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:55 GMT
ARG version=17.0.21.1.2-1
# Wed, 09 Dec 2026 22:10:55 GMT
ARG resource_version=17.0.21.1.2
# Wed, 09 Dec 2026 22:10:55 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:10:55 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:55 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbf04c28d3dd252f862dd83b441dceeb74f8cb35ba185781323770e7726dec56`  
		Last Modified: Wed, 09 Dec 2026 22:11:14 GMT  
		Size: 82.8 MB (82791319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:17-al2023-headful` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:c8886dd871b2d06e1b7f23819be28ce033b20f5d30a90206bd53cae2568c1256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5230970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48e6a0f19153d9ee799aeeca5452f702410063595d252fd0c6013376e854bb79`

```dockerfile
```

-	Layers:
	-	`sha256:d6bf229cf5c7078a9ad678eb194895713ca3c844f439ab426dbe759af7404f46`  
		Last Modified: Wed, 09 Dec 2026 22:11:12 GMT  
		Size: 5.2 MB (5221447 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d806b859d3fd2236966fadc10c840f2c33098ac336831279ac6bfb8ab23066db`  
		Last Modified: Wed, 09 Dec 2026 22:11:11 GMT  
		Size: 9.5 KB (9523 bytes)  
		MIME: application/vnd.in-toto+json
