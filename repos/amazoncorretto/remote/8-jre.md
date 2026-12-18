## `amazoncorretto:8-jre`

```console
$ docker pull amazoncorretto@sha256:479d38ec1c25570574c52b257c3cc58f031c37e640682a5fbce1b523ed19a529
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `amazoncorretto:8-jre` - linux; amd64

```console
$ docker pull amazoncorretto@sha256:0f71c0d0d3aec93c11b7b3b379cdbc418d7ca12d2dabf4ac350cc045ce496b89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.4 MB (109389340 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aba8fb9c9da3ede159c210961d2c86abf1d65d7ba66eff1d43763339a284c05`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:44 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:44 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3efd0c276b90ab85bbed4f4dc89f26f216212ca6c8ab9ccb39c9cc04d25ce03`  
		Last Modified: Thu, 17 Dec 2026 22:10:24 GMT  
		Size: 54.7 MB (54741156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:177b927ca680fc80bb1a288dff816af152f87bc97ca95b1e1336c053f7d92cb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe1fae4bbeb8fa72613b57cd8c19f4736170ac184c4ee1da6580ad9671547fac`

```dockerfile
```

-	Layers:
	-	`sha256:a6d5469aa35500759626e4318cf827831d275d2685f48d1a4aa77f10a47a0de9`  
		Last Modified: Thu, 17 Dec 2026 22:10:22 GMT  
		Size: 5.3 MB (5271593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16fc83c0e55f19dfae30aa624702aaff7f2b81a9bbf783ae21b10bf950d87127`  
		Last Modified: Thu, 17 Dec 2026 22:10:22 GMT  
		Size: 9.8 KB (9787 bytes)  
		MIME: application/vnd.in-toto+json

### `amazoncorretto:8-jre` - linux; arm64 variant v8

```console
$ docker pull amazoncorretto@sha256:c0c1cecd07fe7d0eff9b8b7ecccac8d169b876a5c3925af3b9495cddecf0ebaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.0 MB (107988971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eefba416af5d28c0be1429229c9b4b4e6498095b6c1169d4b1a30f97d3aa29f6`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:51 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:51 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && alternatives --install /usr/lib/jvm/java-1.8.0-amazon-corretto java-1.8.0-amazon-corretto /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH} 100     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:51 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:51 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto/jre
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:198592ceab6be0c1261e70c69a811b23ae35dd7283ff00c0dbdbc9ce5b77f255`  
		Last Modified: Thu, 17 Dec 2026 22:10:31 GMT  
		Size: 54.5 MB (54477798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `amazoncorretto:8-jre` - unknown; unknown

```console
$ docker pull amazoncorretto@sha256:e375ed0a0c34ca342db8327aca3fe85521d76ebc6a79b382e512aac6a136be7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5281165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea8d163611e9163f177fb952b97abb12c06c030148bd2881d709bb38dcb0fe41`

```dockerfile
```

-	Layers:
	-	`sha256:7058e2ce7c1002819a818f5548824023941c280cf59c65064ab3edb0eb2cf256`  
		Last Modified: Thu, 17 Dec 2026 22:10:29 GMT  
		Size: 5.3 MB (5271286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:861527ea84bea2127af8e17dcb6f1ce8176e5f97b9468041ac1bffafd6c47d49`  
		Last Modified: Thu, 17 Dec 2026 22:10:29 GMT  
		Size: 9.9 KB (9879 bytes)  
		MIME: application/vnd.in-toto+json
