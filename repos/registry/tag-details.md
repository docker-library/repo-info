<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `registry`

-	[`registry:3`](#registry3)
-	[`registry:3.1`](#registry31)
-	[`registry:3.1.5`](#registry315)
-	[`registry:latest`](#registrylatest)

## `registry:3`

```console
$ docker pull registry@sha256:b16f50434f3fc0f545c4b340b166b0d80f229c027859729bff1407396d006586
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3` - linux; amd64

```console
$ docker pull registry@sha256:95c869e56b878d8b286aaac5ae39772c9ce0bb4fbfff740ab105ed4e3495f78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (17992333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab48fe8a81bdab4d77aea4e2f23a97d5aa59a7905a258dfbbd3a5a473c200138`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:02 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:03 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:03 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b053487ab34c68e71b5063df5aa85ba2152f6ac1943d74280332b39585f9bc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 244.5 KB (244484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718674accd209fa2bc572591267cfe7334119a5ee2c064f1938f5aa6d520e88f`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 13.9 MB (13873423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20d8f117df02a0ecdfeda5d923087ed8ddff5036a1091d730f7b4ec3073247ae`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d9fc9c692d4fd2ab03a17e2f25ed9d89afcd9b55bab661c669a6a4826b6efc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:9d523eb4d510d3e403168bc74f555f9384b84c5e93bfe40616b1c3d0a609d9e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.4 KB (379391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b10a3fba85970e5fe049ba5118dedf29f1515537786f54e96adaaaf8de57f4`

```dockerfile
```

-	Layers:
	-	`sha256:7c18d4b4b681f60474a7291376fc9fa57363b6bcf0554d224e4fd4aa227ca958`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 365.1 KB (365066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92cef6e08f6476234fc27c6c889dd57d4f6461f2306014be661471a4adc2753e`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v6

```console
$ docker pull registry@sha256:1888b2d96a2994ffc87daf388e63c533b89b1aa426aa9117bb09fe201847e2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16983225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e2dcf1921c82d2499b271780eda0b8207d2bb30cc68343ad6e8b3508dec1a2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:08 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:10 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:10 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:10 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a8932d91ba75aa9238fc62e79eededafcfafae03829a99cded3bfc21c5c3b81`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 245.6 KB (245575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ff2ec958b9b480ca84022f2e5109b5c6c654cfdd8ac49c9a43aec9c8bb0d24`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 13.2 MB (13157604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed65e1ca42e191f707ee8d744026d9266790bd946cf2d48c6c8cdf5ea2db3bef`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f778918a25f7c595b032c79690ac213b38f4836cd9d780aa375a41cf4f4e1ca`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:24265b362819beff297844a62d59b0d202ac44961f5bb526f547951a8c50c831
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90270522ee47ea57e40308b8cce057ecc8cb383976ef6a9831f9ec1132f23708`

```dockerfile
```

-	Layers:
	-	`sha256:36551d50e9dbfa5f89838a4b7607ccedc15eeb63d6b09ba8803d4ca626bda653`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v7

```console
$ docker pull registry@sha256:c2d2a0ef9bd5d5c1aeded8b243e004ed84770229b50646818c6ca19c02381ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.7 MB (16673416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba0938fc525ab3841dca327ea8f0b4b56d8628a3486aa99d9126d863754c40a0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:18 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:20 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:20 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:20 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22e1901e9dce8cac80cee067b1fbc26345ed5252f742953a7851d4337c71650`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 244.5 KB (244517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b472f198f83d1fb6c8481b144ae3b21eb765d66bd6154e252a287295944b55`  
		Last Modified: Tue, 22 Dec 2026 00:38:28 GMT  
		Size: 13.1 MB (13141761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a98adf0c2b5a3f42742dcbabc9ccd11ddbb6d192c0033ad9fd36c1613ab55`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c7c7bad75edd490a97c8c2d9e96f3eefa99f465f3516005e767b80974e13aa`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:68400e914f2c58a25dac3d33967bf71a077cda38fec6426a6a20ab7b06ca58a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c9362d2ce5c6546e4ab84d5bf2a776b89a17331bb58afe1b03ec9880044432`

```dockerfile
```

-	Layers:
	-	`sha256:75c40908ef56e84b8136748cf49427cdfe473823d1313afaa94b64270957a164`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 364.4 KB (364429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9033ee4685fdb01d5a9419fc1d0da6bfb5c886f9c14505991152eda8e8655ead`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:723012193e852ac69b5778b19f1717fc7070ba3d43b2a5073b0fd0e339fe285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17024205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d59bbf9a52ff4e545c927307ca5d9914cb798778f8b749a17d0a95dd88b48c70`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:05 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:05 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:05 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:05 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15826fda0e23a32d3280b93c82d6870054668c7d83d1f72eefa5aabd46733bd0`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 246.9 KB (246949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2afb61cca64364162beb3ef2f75741ad100310eeb5a4f9879b58043d6b1cc2ca`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 12.6 MB (12567433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10763c528a93044b9e3724362075792f17a67eabcda57b3390efe31e970c7ec9`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d5991064254c8533f9e82749bc35dbc30e6c43ed718ce44aeb5c93297156d4`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:46aaaf31c759499d4da76213d4507424f7d78db8e59db83105fb4838bd503222
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.9 KB (378939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:244926cec938d88ce7d19511684d8fcc0dd84ea9539ac82235cf29bad480513d`

```dockerfile
```

-	Layers:
	-	`sha256:8ec3eaad1ef736e862728de69a34be3c07089c94fe816aa25fd73f7403740e07`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 364.5 KB (364495 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:274f62d99abb6dae9040cca9d333d84c90d19114e1d582cfb983ef1d44fdfd3a`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; ppc64le

```console
$ docker pull registry@sha256:06d23c9f2f04e262a228e89b210c18e26f1ddc85de25857f117b75e45e1ea62d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16644906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15cd7f8c12e9382a52d8de65505726f23d8ea7825aa3713a9f78108a613fdbcb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:23 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:24 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:24 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d55d5b3b77de4b76cbc12506dd83b97b625ccdc325cacb965394ac1c08da31a`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 247.4 KB (247365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13be324fb1ecda4234e787d63a44d7a3ea526a334c52f62d295f8739ec3705f`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 12.6 MB (12558350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89f67557682dd1c6a0cc37af20fb80832f5753336308b10902e879fcf056601c`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18d2a0acc0351ccec54ebd51c793f40fda59d58e3e7351871898638c81db519`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:ac6eddcfafb58e0d9d9deffd42395c5c4a02fc9b74a459cb24e442c3c3d2fb02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59994b93824534bb8ce3f79f4df2fa12c1f68a00198a2238a81028981a314c20`

```dockerfile
```

-	Layers:
	-	`sha256:c9f045f17b5d8d79951a33c11d0387b9ea761c688659dc2e1480c41e33037e84`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 364.5 KB (364472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ee2318966915cd514a12b78461b25a4025275cc53d3c02b1f500211781c7ca5`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; riscv64

```console
$ docker pull registry@sha256:430c3c6af3b0673d30f5ad228736321c3476c70c7c66f1e667a5ce04f96e006a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16962828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c19fa2bde7c2b2eb18115f33842a26a81528e923f957e2d6281bf86a363a6bd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:36:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Thu, 24 Dec 2026 06:49:45 GMT
VOLUME [/var/lib/registry]
# Thu, 24 Dec 2026 06:49:45 GMT
EXPOSE map[5000/tcp:{}]
# Thu, 24 Dec 2026 06:49:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 24 Dec 2026 06:49:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13433d34889277325989f25c0684c87146cda9db6a63775776db8a9abaae77a3`  
		Last Modified: Thu, 17 Dec 2026 18:37:10 GMT  
		Size: 244.9 KB (244883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb3431ecdf2e88eeee95f71023031dd7ad54fa5e89940eb2c2b78e9077cb3844`  
		Last Modified: Thu, 24 Dec 2026 06:50:53 GMT  
		Size: 13.1 MB (13118086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a59445123d4823a0ff2bd27ac67086c2f7a4acf3f8b9e8bb385844873b7e17bb`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32addc401c9ed7d65f9d8db5d41f154ac8d86afe2b2007aa66b2d07da9c01525`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:2282f00dbf097afc2f54d32541238880c66d02d1608a4b2f9fd9e3fdfc347ee8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e890c1df951c4ab0a4b831f6df2549e9c3d46b39035f9cb02c9828891ba950`

```dockerfile
```

-	Layers:
	-	`sha256:9e0731ea0abe1e09870479a05e03336bae479ecbb9e1ad7a56cdb7364c28c66a`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 364.5 KB (364468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655b71e3b97f7a5947035b148776ca7564725b5754fb95d9ec8999d25227e0f3`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 14.4 KB (14370 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; s390x

```console
$ docker pull registry@sha256:9be6c8b463e6f6c63f2c0dcb65ebe6b6ba21fea591180d9fefb4e2afb0ced9c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17416427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb1f8ab98c1d906386b92ce2e6d8a74ff7cc4eada21373362e23e3b9fe2e1f3e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:41 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:41 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:41 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:41 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4c8a3217a010a15acb4b2a2ae24044eea6c16523319274bf86b898b78e70afb`  
		Last Modified: Tue, 22 Dec 2026 00:38:20 GMT  
		Size: 13.4 MB (13437200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b390bcf8e9e3ec98205d591b9b29170a95316e0cac52767b110d360b16e9a2d`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09aa481b3329043fad51ec5285ae505d7eb3cb04e7f91f2e2b3abd81f8a8606`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:181aeb9f134ef7cc0191b5031c962359721905a9943719399722e83d93fd6f0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb280c157a3b04edc5eeb3f0e71d57a56582c7e4c15435b14d2d33ac515d1fce`

```dockerfile
```

-	Layers:
	-	`sha256:d704c36a10509f54214467b4bc4fd16435331d7db9e0d30cd874b002abd7a868`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 365.2 KB (365189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b7aa87e611f8552ed6aacce369ccfb8954949b29212c96b6904b83749e0ebc3`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1`

```console
$ docker pull registry@sha256:b16f50434f3fc0f545c4b340b166b0d80f229c027859729bff1407396d006586
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3.1` - linux; amd64

```console
$ docker pull registry@sha256:95c869e56b878d8b286aaac5ae39772c9ce0bb4fbfff740ab105ed4e3495f78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (17992333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab48fe8a81bdab4d77aea4e2f23a97d5aa59a7905a258dfbbd3a5a473c200138`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:02 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:03 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:03 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b053487ab34c68e71b5063df5aa85ba2152f6ac1943d74280332b39585f9bc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 244.5 KB (244484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718674accd209fa2bc572591267cfe7334119a5ee2c064f1938f5aa6d520e88f`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 13.9 MB (13873423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20d8f117df02a0ecdfeda5d923087ed8ddff5036a1091d730f7b4ec3073247ae`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d9fc9c692d4fd2ab03a17e2f25ed9d89afcd9b55bab661c669a6a4826b6efc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:9d523eb4d510d3e403168bc74f555f9384b84c5e93bfe40616b1c3d0a609d9e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.4 KB (379391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b10a3fba85970e5fe049ba5118dedf29f1515537786f54e96adaaaf8de57f4`

```dockerfile
```

-	Layers:
	-	`sha256:7c18d4b4b681f60474a7291376fc9fa57363b6bcf0554d224e4fd4aa227ca958`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 365.1 KB (365066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92cef6e08f6476234fc27c6c889dd57d4f6461f2306014be661471a4adc2753e`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v6

```console
$ docker pull registry@sha256:1888b2d96a2994ffc87daf388e63c533b89b1aa426aa9117bb09fe201847e2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16983225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e2dcf1921c82d2499b271780eda0b8207d2bb30cc68343ad6e8b3508dec1a2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:08 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:10 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:10 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:10 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a8932d91ba75aa9238fc62e79eededafcfafae03829a99cded3bfc21c5c3b81`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 245.6 KB (245575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ff2ec958b9b480ca84022f2e5109b5c6c654cfdd8ac49c9a43aec9c8bb0d24`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 13.2 MB (13157604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed65e1ca42e191f707ee8d744026d9266790bd946cf2d48c6c8cdf5ea2db3bef`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f778918a25f7c595b032c79690ac213b38f4836cd9d780aa375a41cf4f4e1ca`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:24265b362819beff297844a62d59b0d202ac44961f5bb526f547951a8c50c831
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90270522ee47ea57e40308b8cce057ecc8cb383976ef6a9831f9ec1132f23708`

```dockerfile
```

-	Layers:
	-	`sha256:36551d50e9dbfa5f89838a4b7607ccedc15eeb63d6b09ba8803d4ca626bda653`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v7

```console
$ docker pull registry@sha256:c2d2a0ef9bd5d5c1aeded8b243e004ed84770229b50646818c6ca19c02381ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.7 MB (16673416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba0938fc525ab3841dca327ea8f0b4b56d8628a3486aa99d9126d863754c40a0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:18 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:20 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:20 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:20 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22e1901e9dce8cac80cee067b1fbc26345ed5252f742953a7851d4337c71650`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 244.5 KB (244517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b472f198f83d1fb6c8481b144ae3b21eb765d66bd6154e252a287295944b55`  
		Last Modified: Tue, 22 Dec 2026 00:38:28 GMT  
		Size: 13.1 MB (13141761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a98adf0c2b5a3f42742dcbabc9ccd11ddbb6d192c0033ad9fd36c1613ab55`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c7c7bad75edd490a97c8c2d9e96f3eefa99f465f3516005e767b80974e13aa`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:68400e914f2c58a25dac3d33967bf71a077cda38fec6426a6a20ab7b06ca58a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c9362d2ce5c6546e4ab84d5bf2a776b89a17331bb58afe1b03ec9880044432`

```dockerfile
```

-	Layers:
	-	`sha256:75c40908ef56e84b8136748cf49427cdfe473823d1313afaa94b64270957a164`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 364.4 KB (364429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9033ee4685fdb01d5a9419fc1d0da6bfb5c886f9c14505991152eda8e8655ead`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:723012193e852ac69b5778b19f1717fc7070ba3d43b2a5073b0fd0e339fe285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17024205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d59bbf9a52ff4e545c927307ca5d9914cb798778f8b749a17d0a95dd88b48c70`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:05 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:05 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:05 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:05 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15826fda0e23a32d3280b93c82d6870054668c7d83d1f72eefa5aabd46733bd0`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 246.9 KB (246949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2afb61cca64364162beb3ef2f75741ad100310eeb5a4f9879b58043d6b1cc2ca`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 12.6 MB (12567433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10763c528a93044b9e3724362075792f17a67eabcda57b3390efe31e970c7ec9`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d5991064254c8533f9e82749bc35dbc30e6c43ed718ce44aeb5c93297156d4`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:46aaaf31c759499d4da76213d4507424f7d78db8e59db83105fb4838bd503222
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.9 KB (378939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:244926cec938d88ce7d19511684d8fcc0dd84ea9539ac82235cf29bad480513d`

```dockerfile
```

-	Layers:
	-	`sha256:8ec3eaad1ef736e862728de69a34be3c07089c94fe816aa25fd73f7403740e07`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 364.5 KB (364495 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:274f62d99abb6dae9040cca9d333d84c90d19114e1d582cfb983ef1d44fdfd3a`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; ppc64le

```console
$ docker pull registry@sha256:06d23c9f2f04e262a228e89b210c18e26f1ddc85de25857f117b75e45e1ea62d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16644906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15cd7f8c12e9382a52d8de65505726f23d8ea7825aa3713a9f78108a613fdbcb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:23 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:24 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:24 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d55d5b3b77de4b76cbc12506dd83b97b625ccdc325cacb965394ac1c08da31a`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 247.4 KB (247365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13be324fb1ecda4234e787d63a44d7a3ea526a334c52f62d295f8739ec3705f`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 12.6 MB (12558350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89f67557682dd1c6a0cc37af20fb80832f5753336308b10902e879fcf056601c`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18d2a0acc0351ccec54ebd51c793f40fda59d58e3e7351871898638c81db519`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:ac6eddcfafb58e0d9d9deffd42395c5c4a02fc9b74a459cb24e442c3c3d2fb02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59994b93824534bb8ce3f79f4df2fa12c1f68a00198a2238a81028981a314c20`

```dockerfile
```

-	Layers:
	-	`sha256:c9f045f17b5d8d79951a33c11d0387b9ea761c688659dc2e1480c41e33037e84`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 364.5 KB (364472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ee2318966915cd514a12b78461b25a4025275cc53d3c02b1f500211781c7ca5`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; riscv64

```console
$ docker pull registry@sha256:430c3c6af3b0673d30f5ad228736321c3476c70c7c66f1e667a5ce04f96e006a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16962828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c19fa2bde7c2b2eb18115f33842a26a81528e923f957e2d6281bf86a363a6bd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:36:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Thu, 24 Dec 2026 06:49:45 GMT
VOLUME [/var/lib/registry]
# Thu, 24 Dec 2026 06:49:45 GMT
EXPOSE map[5000/tcp:{}]
# Thu, 24 Dec 2026 06:49:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 24 Dec 2026 06:49:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13433d34889277325989f25c0684c87146cda9db6a63775776db8a9abaae77a3`  
		Last Modified: Thu, 17 Dec 2026 18:37:10 GMT  
		Size: 244.9 KB (244883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb3431ecdf2e88eeee95f71023031dd7ad54fa5e89940eb2c2b78e9077cb3844`  
		Last Modified: Thu, 24 Dec 2026 06:50:53 GMT  
		Size: 13.1 MB (13118086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a59445123d4823a0ff2bd27ac67086c2f7a4acf3f8b9e8bb385844873b7e17bb`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32addc401c9ed7d65f9d8db5d41f154ac8d86afe2b2007aa66b2d07da9c01525`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:2282f00dbf097afc2f54d32541238880c66d02d1608a4b2f9fd9e3fdfc347ee8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e890c1df951c4ab0a4b831f6df2549e9c3d46b39035f9cb02c9828891ba950`

```dockerfile
```

-	Layers:
	-	`sha256:9e0731ea0abe1e09870479a05e03336bae479ecbb9e1ad7a56cdb7364c28c66a`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 364.5 KB (364468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655b71e3b97f7a5947035b148776ca7564725b5754fb95d9ec8999d25227e0f3`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 14.4 KB (14370 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; s390x

```console
$ docker pull registry@sha256:9be6c8b463e6f6c63f2c0dcb65ebe6b6ba21fea591180d9fefb4e2afb0ced9c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17416427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb1f8ab98c1d906386b92ce2e6d8a74ff7cc4eada21373362e23e3b9fe2e1f3e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:41 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:41 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:41 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:41 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4c8a3217a010a15acb4b2a2ae24044eea6c16523319274bf86b898b78e70afb`  
		Last Modified: Tue, 22 Dec 2026 00:38:20 GMT  
		Size: 13.4 MB (13437200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b390bcf8e9e3ec98205d591b9b29170a95316e0cac52767b110d360b16e9a2d`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09aa481b3329043fad51ec5285ae505d7eb3cb04e7f91f2e2b3abd81f8a8606`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:181aeb9f134ef7cc0191b5031c962359721905a9943719399722e83d93fd6f0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb280c157a3b04edc5eeb3f0e71d57a56582c7e4c15435b14d2d33ac515d1fce`

```dockerfile
```

-	Layers:
	-	`sha256:d704c36a10509f54214467b4bc4fd16435331d7db9e0d30cd874b002abd7a868`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 365.2 KB (365189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b7aa87e611f8552ed6aacce369ccfb8954949b29212c96b6904b83749e0ebc3`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1.5`

```console
$ docker pull registry@sha256:b16f50434f3fc0f545c4b340b166b0d80f229c027859729bff1407396d006586
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:3.1.5` - linux; amd64

```console
$ docker pull registry@sha256:95c869e56b878d8b286aaac5ae39772c9ce0bb4fbfff740ab105ed4e3495f78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (17992333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab48fe8a81bdab4d77aea4e2f23a97d5aa59a7905a258dfbbd3a5a473c200138`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:02 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:03 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:03 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b053487ab34c68e71b5063df5aa85ba2152f6ac1943d74280332b39585f9bc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 244.5 KB (244484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718674accd209fa2bc572591267cfe7334119a5ee2c064f1938f5aa6d520e88f`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 13.9 MB (13873423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20d8f117df02a0ecdfeda5d923087ed8ddff5036a1091d730f7b4ec3073247ae`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d9fc9c692d4fd2ab03a17e2f25ed9d89afcd9b55bab661c669a6a4826b6efc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:9d523eb4d510d3e403168bc74f555f9384b84c5e93bfe40616b1c3d0a609d9e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.4 KB (379391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b10a3fba85970e5fe049ba5118dedf29f1515537786f54e96adaaaf8de57f4`

```dockerfile
```

-	Layers:
	-	`sha256:7c18d4b4b681f60474a7291376fc9fa57363b6bcf0554d224e4fd4aa227ca958`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 365.1 KB (365066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92cef6e08f6476234fc27c6c889dd57d4f6461f2306014be661471a4adc2753e`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; arm variant v6

```console
$ docker pull registry@sha256:1888b2d96a2994ffc87daf388e63c533b89b1aa426aa9117bb09fe201847e2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16983225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e2dcf1921c82d2499b271780eda0b8207d2bb30cc68343ad6e8b3508dec1a2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:08 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:10 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:10 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:10 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a8932d91ba75aa9238fc62e79eededafcfafae03829a99cded3bfc21c5c3b81`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 245.6 KB (245575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ff2ec958b9b480ca84022f2e5109b5c6c654cfdd8ac49c9a43aec9c8bb0d24`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 13.2 MB (13157604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed65e1ca42e191f707ee8d744026d9266790bd946cf2d48c6c8cdf5ea2db3bef`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f778918a25f7c595b032c79690ac213b38f4836cd9d780aa375a41cf4f4e1ca`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:24265b362819beff297844a62d59b0d202ac44961f5bb526f547951a8c50c831
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90270522ee47ea57e40308b8cce057ecc8cb383976ef6a9831f9ec1132f23708`

```dockerfile
```

-	Layers:
	-	`sha256:36551d50e9dbfa5f89838a4b7607ccedc15eeb63d6b09ba8803d4ca626bda653`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; arm variant v7

```console
$ docker pull registry@sha256:c2d2a0ef9bd5d5c1aeded8b243e004ed84770229b50646818c6ca19c02381ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.7 MB (16673416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba0938fc525ab3841dca327ea8f0b4b56d8628a3486aa99d9126d863754c40a0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:18 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:20 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:20 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:20 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22e1901e9dce8cac80cee067b1fbc26345ed5252f742953a7851d4337c71650`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 244.5 KB (244517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b472f198f83d1fb6c8481b144ae3b21eb765d66bd6154e252a287295944b55`  
		Last Modified: Tue, 22 Dec 2026 00:38:28 GMT  
		Size: 13.1 MB (13141761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a98adf0c2b5a3f42742dcbabc9ccd11ddbb6d192c0033ad9fd36c1613ab55`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c7c7bad75edd490a97c8c2d9e96f3eefa99f465f3516005e767b80974e13aa`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:68400e914f2c58a25dac3d33967bf71a077cda38fec6426a6a20ab7b06ca58a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c9362d2ce5c6546e4ab84d5bf2a776b89a17331bb58afe1b03ec9880044432`

```dockerfile
```

-	Layers:
	-	`sha256:75c40908ef56e84b8136748cf49427cdfe473823d1313afaa94b64270957a164`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 364.4 KB (364429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9033ee4685fdb01d5a9419fc1d0da6bfb5c886f9c14505991152eda8e8655ead`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:723012193e852ac69b5778b19f1717fc7070ba3d43b2a5073b0fd0e339fe285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17024205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d59bbf9a52ff4e545c927307ca5d9914cb798778f8b749a17d0a95dd88b48c70`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:05 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:05 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:05 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:05 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15826fda0e23a32d3280b93c82d6870054668c7d83d1f72eefa5aabd46733bd0`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 246.9 KB (246949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2afb61cca64364162beb3ef2f75741ad100310eeb5a4f9879b58043d6b1cc2ca`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 12.6 MB (12567433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10763c528a93044b9e3724362075792f17a67eabcda57b3390efe31e970c7ec9`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d5991064254c8533f9e82749bc35dbc30e6c43ed718ce44aeb5c93297156d4`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:46aaaf31c759499d4da76213d4507424f7d78db8e59db83105fb4838bd503222
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.9 KB (378939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:244926cec938d88ce7d19511684d8fcc0dd84ea9539ac82235cf29bad480513d`

```dockerfile
```

-	Layers:
	-	`sha256:8ec3eaad1ef736e862728de69a34be3c07089c94fe816aa25fd73f7403740e07`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 364.5 KB (364495 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:274f62d99abb6dae9040cca9d333d84c90d19114e1d582cfb983ef1d44fdfd3a`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; ppc64le

```console
$ docker pull registry@sha256:06d23c9f2f04e262a228e89b210c18e26f1ddc85de25857f117b75e45e1ea62d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16644906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15cd7f8c12e9382a52d8de65505726f23d8ea7825aa3713a9f78108a613fdbcb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:23 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:24 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:24 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d55d5b3b77de4b76cbc12506dd83b97b625ccdc325cacb965394ac1c08da31a`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 247.4 KB (247365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13be324fb1ecda4234e787d63a44d7a3ea526a334c52f62d295f8739ec3705f`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 12.6 MB (12558350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89f67557682dd1c6a0cc37af20fb80832f5753336308b10902e879fcf056601c`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18d2a0acc0351ccec54ebd51c793f40fda59d58e3e7351871898638c81db519`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:ac6eddcfafb58e0d9d9deffd42395c5c4a02fc9b74a459cb24e442c3c3d2fb02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59994b93824534bb8ce3f79f4df2fa12c1f68a00198a2238a81028981a314c20`

```dockerfile
```

-	Layers:
	-	`sha256:c9f045f17b5d8d79951a33c11d0387b9ea761c688659dc2e1480c41e33037e84`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 364.5 KB (364472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ee2318966915cd514a12b78461b25a4025275cc53d3c02b1f500211781c7ca5`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; riscv64

```console
$ docker pull registry@sha256:430c3c6af3b0673d30f5ad228736321c3476c70c7c66f1e667a5ce04f96e006a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16962828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c19fa2bde7c2b2eb18115f33842a26a81528e923f957e2d6281bf86a363a6bd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:36:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Thu, 24 Dec 2026 06:49:45 GMT
VOLUME [/var/lib/registry]
# Thu, 24 Dec 2026 06:49:45 GMT
EXPOSE map[5000/tcp:{}]
# Thu, 24 Dec 2026 06:49:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 24 Dec 2026 06:49:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13433d34889277325989f25c0684c87146cda9db6a63775776db8a9abaae77a3`  
		Last Modified: Thu, 17 Dec 2026 18:37:10 GMT  
		Size: 244.9 KB (244883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb3431ecdf2e88eeee95f71023031dd7ad54fa5e89940eb2c2b78e9077cb3844`  
		Last Modified: Thu, 24 Dec 2026 06:50:53 GMT  
		Size: 13.1 MB (13118086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a59445123d4823a0ff2bd27ac67086c2f7a4acf3f8b9e8bb385844873b7e17bb`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32addc401c9ed7d65f9d8db5d41f154ac8d86afe2b2007aa66b2d07da9c01525`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:2282f00dbf097afc2f54d32541238880c66d02d1608a4b2f9fd9e3fdfc347ee8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e890c1df951c4ab0a4b831f6df2549e9c3d46b39035f9cb02c9828891ba950`

```dockerfile
```

-	Layers:
	-	`sha256:9e0731ea0abe1e09870479a05e03336bae479ecbb9e1ad7a56cdb7364c28c66a`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 364.5 KB (364468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655b71e3b97f7a5947035b148776ca7564725b5754fb95d9ec8999d25227e0f3`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 14.4 KB (14370 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.5` - linux; s390x

```console
$ docker pull registry@sha256:9be6c8b463e6f6c63f2c0dcb65ebe6b6ba21fea591180d9fefb4e2afb0ced9c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17416427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb1f8ab98c1d906386b92ce2e6d8a74ff7cc4eada21373362e23e3b9fe2e1f3e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:41 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:41 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:41 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:41 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4c8a3217a010a15acb4b2a2ae24044eea6c16523319274bf86b898b78e70afb`  
		Last Modified: Tue, 22 Dec 2026 00:38:20 GMT  
		Size: 13.4 MB (13437200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b390bcf8e9e3ec98205d591b9b29170a95316e0cac52767b110d360b16e9a2d`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09aa481b3329043fad51ec5285ae505d7eb3cb04e7f91f2e2b3abd81f8a8606`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.5` - unknown; unknown

```console
$ docker pull registry@sha256:181aeb9f134ef7cc0191b5031c962359721905a9943719399722e83d93fd6f0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb280c157a3b04edc5eeb3f0e71d57a56582c7e4c15435b14d2d33ac515d1fce`

```dockerfile
```

-	Layers:
	-	`sha256:d704c36a10509f54214467b4bc4fd16435331d7db9e0d30cd874b002abd7a868`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 365.2 KB (365189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b7aa87e611f8552ed6aacce369ccfb8954949b29212c96b6904b83749e0ebc3`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:latest`

```console
$ docker pull registry@sha256:b16f50434f3fc0f545c4b340b166b0d80f229c027859729bff1407396d006586
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `registry:latest` - linux; amd64

```console
$ docker pull registry@sha256:95c869e56b878d8b286aaac5ae39772c9ce0bb4fbfff740ab105ed4e3495f78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.0 MB (17992333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab48fe8a81bdab4d77aea4e2f23a97d5aa59a7905a258dfbbd3a5a473c200138`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:02 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:03 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:03 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:03 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b053487ab34c68e71b5063df5aa85ba2152f6ac1943d74280332b39585f9bc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 244.5 KB (244484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:718674accd209fa2bc572591267cfe7334119a5ee2c064f1938f5aa6d520e88f`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 13.9 MB (13873423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20d8f117df02a0ecdfeda5d923087ed8ddff5036a1091d730f7b4ec3073247ae`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34d9fc9c692d4fd2ab03a17e2f25ed9d89afcd9b55bab661c669a6a4826b6efc`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:9d523eb4d510d3e403168bc74f555f9384b84c5e93bfe40616b1c3d0a609d9e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.4 KB (379391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b10a3fba85970e5fe049ba5118dedf29f1515537786f54e96adaaaf8de57f4`

```dockerfile
```

-	Layers:
	-	`sha256:7c18d4b4b681f60474a7291376fc9fa57363b6bcf0554d224e4fd4aa227ca958`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 365.1 KB (365066 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:92cef6e08f6476234fc27c6c889dd57d4f6461f2306014be661471a4adc2753e`  
		Last Modified: Tue, 22 Dec 2026 00:37:10 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v6

```console
$ docker pull registry@sha256:1888b2d96a2994ffc87daf388e63c533b89b1aa426aa9117bb09fe201847e2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16983225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e2dcf1921c82d2499b271780eda0b8207d2bb30cc68343ad6e8b3508dec1a2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:08 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:09 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:10 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:10 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:10 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:10 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:10 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a8932d91ba75aa9238fc62e79eededafcfafae03829a99cded3bfc21c5c3b81`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 245.6 KB (245575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ff2ec958b9b480ca84022f2e5109b5c6c654cfdd8ac49c9a43aec9c8bb0d24`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 13.2 MB (13157604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed65e1ca42e191f707ee8d744026d9266790bd946cf2d48c6c8cdf5ea2db3bef`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f778918a25f7c595b032c79690ac213b38f4836cd9d780aa375a41cf4f4e1ca`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:24265b362819beff297844a62d59b0d202ac44961f5bb526f547951a8c50c831
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90270522ee47ea57e40308b8cce057ecc8cb383976ef6a9831f9ec1132f23708`

```dockerfile
```

-	Layers:
	-	`sha256:36551d50e9dbfa5f89838a4b7607ccedc15eeb63d6b09ba8803d4ca626bda653`  
		Last Modified: Tue, 22 Dec 2026 00:38:15 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v7

```console
$ docker pull registry@sha256:c2d2a0ef9bd5d5c1aeded8b243e004ed84770229b50646818c6ca19c02381ee2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.7 MB (16673416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba0938fc525ab3841dca327ea8f0b4b56d8628a3486aa99d9126d863754c40a0`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:38:18 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:38:20 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:38:20 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:38:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:38:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:38:20 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e22e1901e9dce8cac80cee067b1fbc26345ed5252f742953a7851d4337c71650`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 244.5 KB (244517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b472f198f83d1fb6c8481b144ae3b21eb765d66bd6154e252a287295944b55`  
		Last Modified: Tue, 22 Dec 2026 00:38:28 GMT  
		Size: 13.1 MB (13141761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e7a98adf0c2b5a3f42742dcbabc9ccd11ddbb6d192c0033ad9fd36c1613ab55`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c7c7bad75edd490a97c8c2d9e96f3eefa99f465f3516005e767b80974e13aa`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:68400e914f2c58a25dac3d33967bf71a077cda38fec6426a6a20ab7b06ca58a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c9362d2ce5c6546e4ab84d5bf2a776b89a17331bb58afe1b03ec9880044432`

```dockerfile
```

-	Layers:
	-	`sha256:75c40908ef56e84b8136748cf49427cdfe473823d1313afaa94b64270957a164`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 364.4 KB (364429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9033ee4685fdb01d5a9419fc1d0da6bfb5c886f9c14505991152eda8e8655ead`  
		Last Modified: Tue, 22 Dec 2026 00:38:27 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:723012193e852ac69b5778b19f1717fc7070ba3d43b2a5073b0fd0e339fe285d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (17024205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d59bbf9a52ff4e545c927307ca5d9914cb798778f8b749a17d0a95dd88b48c70`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:03 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:05 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:05 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:05 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:05 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:05 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15826fda0e23a32d3280b93c82d6870054668c7d83d1f72eefa5aabd46733bd0`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 246.9 KB (246949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2afb61cca64364162beb3ef2f75741ad100310eeb5a4f9879b58043d6b1cc2ca`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 12.6 MB (12567433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10763c528a93044b9e3724362075792f17a67eabcda57b3390efe31e970c7ec9`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d5991064254c8533f9e82749bc35dbc30e6c43ed718ce44aeb5c93297156d4`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:46aaaf31c759499d4da76213d4507424f7d78db8e59db83105fb4838bd503222
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.9 KB (378939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:244926cec938d88ce7d19511684d8fcc0dd84ea9539ac82235cf29bad480513d`

```dockerfile
```

-	Layers:
	-	`sha256:8ec3eaad1ef736e862728de69a34be3c07089c94fe816aa25fd73f7403740e07`  
		Last Modified: Tue, 22 Dec 2026 00:37:14 GMT  
		Size: 364.5 KB (364495 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:274f62d99abb6dae9040cca9d333d84c90d19114e1d582cfb983ef1d44fdfd3a`  
		Last Modified: Tue, 22 Dec 2026 00:37:13 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; ppc64le

```console
$ docker pull registry@sha256:06d23c9f2f04e262a228e89b210c18e26f1ddc85de25857f117b75e45e1ea62d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.6 MB (16644906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15cd7f8c12e9382a52d8de65505726f23d8ea7825aa3713a9f78108a613fdbcb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:37:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:23 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:24 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:24 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:24 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d55d5b3b77de4b76cbc12506dd83b97b625ccdc325cacb965394ac1c08da31a`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 247.4 KB (247365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13be324fb1ecda4234e787d63a44d7a3ea526a334c52f62d295f8739ec3705f`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 12.6 MB (12558350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89f67557682dd1c6a0cc37af20fb80832f5753336308b10902e879fcf056601c`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a18d2a0acc0351ccec54ebd51c793f40fda59d58e3e7351871898638c81db519`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:ac6eddcfafb58e0d9d9deffd42395c5c4a02fc9b74a459cb24e442c3c3d2fb02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59994b93824534bb8ce3f79f4df2fa12c1f68a00198a2238a81028981a314c20`

```dockerfile
```

-	Layers:
	-	`sha256:c9f045f17b5d8d79951a33c11d0387b9ea761c688659dc2e1480c41e33037e84`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 364.5 KB (364472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ee2318966915cd514a12b78461b25a4025275cc53d3c02b1f500211781c7ca5`  
		Last Modified: Tue, 22 Dec 2026 00:37:44 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; riscv64

```console
$ docker pull registry@sha256:430c3c6af3b0673d30f5ad228736321c3476c70c7c66f1e667a5ce04f96e006a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16962828 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c19fa2bde7c2b2eb18115f33842a26a81528e923f957e2d6281bf86a363a6bd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:36:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Thu, 24 Dec 2026 06:49:45 GMT
VOLUME [/var/lib/registry]
# Thu, 24 Dec 2026 06:49:45 GMT
EXPOSE map[5000/tcp:{}]
# Thu, 24 Dec 2026 06:49:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Thu, 24 Dec 2026 06:49:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 24 Dec 2026 06:49:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13433d34889277325989f25c0684c87146cda9db6a63775776db8a9abaae77a3`  
		Last Modified: Thu, 17 Dec 2026 18:37:10 GMT  
		Size: 244.9 KB (244883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb3431ecdf2e88eeee95f71023031dd7ad54fa5e89940eb2c2b78e9077cb3844`  
		Last Modified: Thu, 24 Dec 2026 06:50:53 GMT  
		Size: 13.1 MB (13118086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a59445123d4823a0ff2bd27ac67086c2f7a4acf3f8b9e8bb385844873b7e17bb`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32addc401c9ed7d65f9d8db5d41f154ac8d86afe2b2007aa66b2d07da9c01525`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:2282f00dbf097afc2f54d32541238880c66d02d1608a4b2f9fd9e3fdfc347ee8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **378.8 KB (378838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61e890c1df951c4ab0a4b831f6df2549e9c3d46b39035f9cb02c9828891ba950`

```dockerfile
```

-	Layers:
	-	`sha256:9e0731ea0abe1e09870479a05e03336bae479ecbb9e1ad7a56cdb7364c28c66a`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 364.5 KB (364468 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:655b71e3b97f7a5947035b148776ca7564725b5754fb95d9ec8999d25227e0f3`  
		Last Modified: Thu, 24 Dec 2026 06:50:51 GMT  
		Size: 14.4 KB (14370 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; s390x

```console
$ docker pull registry@sha256:9be6c8b463e6f6c63f2c0dcb65ebe6b6ba21fea591180d9fefb4e2afb0ced9c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.4 MB (17416427 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb1f8ab98c1d906386b92ce2e6d8a74ff7cc4eada21373362e23e3b9fe2e1f3e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
RUN set -eux; 	version='3.1.5'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='7f3a513972b879e16d3dda6f95699b71504c953f27516894c76c025472c1808b' ;; 		aarch64) arch='arm64';   sha256='05ca795bba490ffa4bd263282f208561432d4476c66282ce33f0e74792f4c8d2' ;; 		armhf)   arch='armv6';   sha256='5f8480f0d4d104962ad769f2a2bc55b1facc6753da7c79c5b409403dcf52a199' ;; 		armv7)   arch='armv7';   sha256='5afc0be9eacdc1282767be6eb216975779c7688e8cc5f567abbad23730fc9e5f' ;; 		ppc64le) arch='ppc64le'; sha256='166d25bb9828255e7842c3c8f834f62f47f6614c7853e6931767129d60f716f6' ;; 		s390x)   arch='s390x';   sha256='40fc37740217c5710021c103dea7696032713816c90bba695528ace45123008f' ;; 		riscv64) arch='riscv64'; sha256='f5135606d101ae41dbc991e63c475aa0b0075e4093b190543efe8850cf36584c' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Tue, 22 Dec 2026 00:37:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENV OTEL_TRACES_EXPORTER=none
# Tue, 22 Dec 2026 00:37:41 GMT
VOLUME [/var/lib/registry]
# Tue, 22 Dec 2026 00:37:41 GMT
EXPOSE map[5000/tcp:{}]
# Tue, 22 Dec 2026 00:37:41 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 22 Dec 2026 00:37:41 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Tue, 22 Dec 2026 00:37:41 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4c8a3217a010a15acb4b2a2ae24044eea6c16523319274bf86b898b78e70afb`  
		Last Modified: Tue, 22 Dec 2026 00:38:20 GMT  
		Size: 13.4 MB (13437200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b390bcf8e9e3ec98205d591b9b29170a95316e0cac52767b110d360b16e9a2d`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f09aa481b3329043fad51ec5285ae505d7eb3cb04e7f91f2e2b3abd81f8a8606`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:181aeb9f134ef7cc0191b5031c962359721905a9943719399722e83d93fd6f0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **379.5 KB (379514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb280c157a3b04edc5eeb3f0e71d57a56582c7e4c15435b14d2d33ac515d1fce`

```dockerfile
```

-	Layers:
	-	`sha256:d704c36a10509f54214467b4bc4fd16435331d7db9e0d30cd874b002abd7a868`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 365.2 KB (365189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b7aa87e611f8552ed6aacce369ccfb8954949b29212c96b6904b83749e0ebc3`  
		Last Modified: Tue, 22 Dec 2026 00:38:19 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json
