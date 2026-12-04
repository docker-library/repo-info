<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `registry`

-	[`registry:3`](#registry3)
-	[`registry:3.1`](#registry31)
-	[`registry:3.1.3`](#registry313)
-	[`registry:latest`](#registrylatest)

## `registry:3`

```console
$ docker pull registry@sha256:29172d09b5bc18e830ee72cb587f969766f6305b479daacab52575e1bbc27469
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
$ docker pull registry@sha256:0048f150f897f13caeb4874e7a9c581792c6a7a101f60b024ddec7d81835cf89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16998388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea940e4240a2c09fc1b8e72130902193bbdd03f6ede684cd8209ebe04ff0f26e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:34 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:35 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:35 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed7f01e1e04c48f2b49c1fd7549e0da0ef97368db4ab9fcf4f7e97f8c8c7f8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 244.5 KB (244481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a71e154adfb91e0734148ddeda2df95134905ab4f2fa229e85315d1bec9df50`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 12.9 MB (12899627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dee62b1c76e6ed295ec5a32828af0df0cbd643f1eed2451bd934e5674bb1a38e`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75163598c1d6a2f2fdc089f552ee9343eb7f5d8aac1e4221a1c27a229fa25e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:2b180edddd457c018fe3c0def363bb36fe4a1ee0f68766491d2c1739e676f02d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.9 KB (259947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5db9b25a9c0a0113951e9fcb9c260c2fea691b72ac721adfe98925a78befb6a7`

```dockerfile
```

-	Layers:
	-	`sha256:3379609f1030048480db0042ea888c3a3bf81b3e513c44396b1fe784c4fb4e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 245.6 KB (245622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ef93bc36e67f54ed121cc4195b9c4c89289c7b38748b9489808264484dcd8e4`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v6

```console
$ docker pull registry@sha256:4ee365c2424326ff2e010a9f22bf59803f594ec5a652e5cd18a38093229a4ae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16065066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe217931ea231f6d5d62ec0f4e5c111590cbd3273922c3571d78ce79bb63ff68`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:44 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:45 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:45 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fef72b90e9f13039986b4bb558aae438d9493ab5d96730ff3f3968521e535a2`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 245.6 KB (245568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01c74231dfdb92c80b6be3d613eee777e60b4d39aa6029d6512829c650e565fb`  
		Last Modified: Fri, 04 Dec 2026 00:09:51 GMT  
		Size: 12.3 MB (12260487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571f8ea973f24775103fb123a0bb6071f6d5331043c22a2e8474f152013101`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8d4f588fc8a405bbbe5752b8778afc1e12c9c5034200a52ae5c32ee2d3ff92`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:e40b65285931104c074c7d32285daa9d4602544d4f5ea06f7ccddf927f0c09bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aef424c9293fb74a777cc0a86e4e0a479b11dd064880e9ab8c71d295574aa81`

```dockerfile
```

-	Layers:
	-	`sha256:54641eaaea333409fbf0bcbedb28c8c4887d6e4c272fe9722518d1921ca5a7f6`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm variant v7

```console
$ docker pull registry@sha256:868e0063d76e6f4ccf6a3ea2a0890cfc0bf0f0b1d3e8684f04933b930ba03321
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15757843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97fb357f2f191aa8f9a940ee6e70ad73560c9df600bcac1b57c44a11d11e77a6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:38 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:40 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:40 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:40 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25971c8c9844fece569cc9b4549ff9e9858142b59a22ec707636052611907bc7`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 244.5 KB (244524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a0c6b8dd2de4fff47a3177f9c7998af8eedf1a4146427f80b2031f42f6f41f`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 12.2 MB (12244977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675a1c787d99f2d066bf79d5e4ae1237602f679dea27b6bad86e943f492b9b53`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ef761abe7851ff02d3e47fcfe762209c7970caf4351e697fc8de9bfd4cf37fa`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:b3270c3b15c6e46e3c6ba0495bad9a2fa853bdeec0a7fc29df54d6eda025f8a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6da956181bbe4051aa28ab8ecff6050e5f6992998bc7e945bc8dd52be2c93a7`

```dockerfile
```

-	Layers:
	-	`sha256:0f26f945805886ae6b59018576ac7fc9f33eb74e120dfe0432df10619bd92541`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 245.0 KB (245008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e2bde71cb386ff6f84f1c06c743a83b13127b98a915ce5a3ecdd418851038ed`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:65e52f97a3770f199db74f76b3d7cf82c683ca1a7c698dbd3f5c0177fe1ff0ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16103803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54c4ca34676b0723e8179b6f1ebcd40bc566f4dfcdd5cd131bef232a2a804dfb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:37 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:37 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69a5a26b4873f6264a2a25687379ec63d87814652a567e4d5f8541bddb2ef17`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 246.9 KB (246928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9ae9fa8d88c1eca435e5c8e604023e21db547f73c42d8efdcc08b2990c9d7a`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 11.7 MB (11665673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dc6724b4f18568d53b054883dc8e6355cafb69bea9540254998572208e8ca8`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de333a737eeefaac0d13f6c649fcccef7cfdba5924f40b9f9fe2db1c356a7e8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:a1d4c398c8fbcd46d8ec64dc610b811fcb88ad4aa157ec4030e1f7b37c04c303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.5 KB (259472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3697c7b81dbc658ad1830290ad15c4bd2be45b34439e9505cd33386338ca9f4`

```dockerfile
```

-	Layers:
	-	`sha256:cd6e7b45f867bf04e85f8a6f4490af63e1cc51eed39475c278d0998062d332bb`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 245.0 KB (245028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb1a46bcdf85f6edfc84c91867767b553c48f99b90152e14d140b52e4579151`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; ppc64le

```console
$ docker pull registry@sha256:ea516c8514c10cbd454882306875c3f5841eac08940bd3b420f0afe45ebbaa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15720565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3343cff7c4344b823b820afa34fb1f9916c8ccc90b4391fdef20009d717ab8f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:04 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:04 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:04 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24e3c8ccd3d413ea135087bad43be1c575e8a474baca8ba45a5a92601a82ff8`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 11.7 MB (11650671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608b208c554227296adef98051e19cb8e6dfa9a9bd696d4e130424750b25eb41`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69469ea00a7b216818c1bfda2c418691070055b648db8de236fd1cc1a20fb617`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:3b67716fef8100cbe3a97b819f3b5eec8a3b45ade380dd6c60694680464ed9ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e8b68bea37bedd2457b243f2e4fb60feb00cbff48bf89bc00107df11c74141`

```dockerfile
```

-	Layers:
	-	`sha256:35046b002605a0263c224d4e94b0c4468cc858dd3a17cd1502fe9f4ce00a05c3`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 245.0 KB (245005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2608fccbfeaae84b088d3e4a8bbc7f5bc3c618c4e885c83f038b01e0982ec40a`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; riscv64

```console
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3` - linux; s390x

```console
$ docker pull registry@sha256:c5f0aeb7f1bf9a74de6de684099cc16971a75e372e282f597aca97e0a5860862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.5 MB (16452789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eddfd79fbbab22319ec12f5d43013e9dff3ec5aaa62ba533c3230e04231cc65e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:10:16 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:10:23 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:10:25 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:10:26 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:10:26 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:10:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:10:26 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d506d01d2b30ef1caed6a3803a999484ea1c092424a4e56a6e6c733d464bcd9c`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a60787d364a5f3a5c144512414db6b0df4a4e85846986adf751a354d13052b`  
		Last Modified: Fri, 04 Dec 2026 00:11:35 GMT  
		Size: 12.5 MB (12485924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a4edccd30bf925919c4a3fc3f26096761b480902dc3518cfdfd8906161398d`  
		Last Modified: Fri, 04 Dec 2026 00:11:29 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca83422cc568a0465df508c21818b2e14ebee59fe0a14be438b701e1c097fbc`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3` - unknown; unknown

```console
$ docker pull registry@sha256:d8b597c7c4473c4abbceeea52156e22c1f1257f3e38a3e1129ccc8d297779793
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.1 KB (260060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adf0ef453df3b2408962a4278dbeee154d29c01528d4701f52bd37d10c7e786`

```dockerfile
```

-	Layers:
	-	`sha256:3c2f55565e5208d6832fd9d19ba74e817d90eb54c0663cc84f27de4e5fc4fcf7`  
		Last Modified: Fri, 04 Dec 2026 00:11:31 GMT  
		Size: 245.7 KB (245735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:656b1e6ad44b070b708e8def9dd94847078472f6408f7e20a572c8353cc1af2d`  
		Last Modified: Fri, 04 Dec 2026 00:11:30 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1`

```console
$ docker pull registry@sha256:29172d09b5bc18e830ee72cb587f969766f6305b479daacab52575e1bbc27469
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
$ docker pull registry@sha256:0048f150f897f13caeb4874e7a9c581792c6a7a101f60b024ddec7d81835cf89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16998388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea940e4240a2c09fc1b8e72130902193bbdd03f6ede684cd8209ebe04ff0f26e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:34 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:35 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:35 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed7f01e1e04c48f2b49c1fd7549e0da0ef97368db4ab9fcf4f7e97f8c8c7f8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 244.5 KB (244481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a71e154adfb91e0734148ddeda2df95134905ab4f2fa229e85315d1bec9df50`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 12.9 MB (12899627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dee62b1c76e6ed295ec5a32828af0df0cbd643f1eed2451bd934e5674bb1a38e`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75163598c1d6a2f2fdc089f552ee9343eb7f5d8aac1e4221a1c27a229fa25e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:2b180edddd457c018fe3c0def363bb36fe4a1ee0f68766491d2c1739e676f02d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.9 KB (259947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5db9b25a9c0a0113951e9fcb9c260c2fea691b72ac721adfe98925a78befb6a7`

```dockerfile
```

-	Layers:
	-	`sha256:3379609f1030048480db0042ea888c3a3bf81b3e513c44396b1fe784c4fb4e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 245.6 KB (245622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ef93bc36e67f54ed121cc4195b9c4c89289c7b38748b9489808264484dcd8e4`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v6

```console
$ docker pull registry@sha256:4ee365c2424326ff2e010a9f22bf59803f594ec5a652e5cd18a38093229a4ae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16065066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe217931ea231f6d5d62ec0f4e5c111590cbd3273922c3571d78ce79bb63ff68`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:44 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:45 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:45 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fef72b90e9f13039986b4bb558aae438d9493ab5d96730ff3f3968521e535a2`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 245.6 KB (245568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01c74231dfdb92c80b6be3d613eee777e60b4d39aa6029d6512829c650e565fb`  
		Last Modified: Fri, 04 Dec 2026 00:09:51 GMT  
		Size: 12.3 MB (12260487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571f8ea973f24775103fb123a0bb6071f6d5331043c22a2e8474f152013101`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8d4f588fc8a405bbbe5752b8778afc1e12c9c5034200a52ae5c32ee2d3ff92`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:e40b65285931104c074c7d32285daa9d4602544d4f5ea06f7ccddf927f0c09bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aef424c9293fb74a777cc0a86e4e0a479b11dd064880e9ab8c71d295574aa81`

```dockerfile
```

-	Layers:
	-	`sha256:54641eaaea333409fbf0bcbedb28c8c4887d6e4c272fe9722518d1921ca5a7f6`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm variant v7

```console
$ docker pull registry@sha256:868e0063d76e6f4ccf6a3ea2a0890cfc0bf0f0b1d3e8684f04933b930ba03321
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15757843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97fb357f2f191aa8f9a940ee6e70ad73560c9df600bcac1b57c44a11d11e77a6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:38 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:40 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:40 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:40 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25971c8c9844fece569cc9b4549ff9e9858142b59a22ec707636052611907bc7`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 244.5 KB (244524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a0c6b8dd2de4fff47a3177f9c7998af8eedf1a4146427f80b2031f42f6f41f`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 12.2 MB (12244977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675a1c787d99f2d066bf79d5e4ae1237602f679dea27b6bad86e943f492b9b53`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ef761abe7851ff02d3e47fcfe762209c7970caf4351e697fc8de9bfd4cf37fa`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:b3270c3b15c6e46e3c6ba0495bad9a2fa853bdeec0a7fc29df54d6eda025f8a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6da956181bbe4051aa28ab8ecff6050e5f6992998bc7e945bc8dd52be2c93a7`

```dockerfile
```

-	Layers:
	-	`sha256:0f26f945805886ae6b59018576ac7fc9f33eb74e120dfe0432df10619bd92541`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 245.0 KB (245008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e2bde71cb386ff6f84f1c06c743a83b13127b98a915ce5a3ecdd418851038ed`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:65e52f97a3770f199db74f76b3d7cf82c683ca1a7c698dbd3f5c0177fe1ff0ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16103803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54c4ca34676b0723e8179b6f1ebcd40bc566f4dfcdd5cd131bef232a2a804dfb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:37 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:37 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69a5a26b4873f6264a2a25687379ec63d87814652a567e4d5f8541bddb2ef17`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 246.9 KB (246928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9ae9fa8d88c1eca435e5c8e604023e21db547f73c42d8efdcc08b2990c9d7a`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 11.7 MB (11665673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dc6724b4f18568d53b054883dc8e6355cafb69bea9540254998572208e8ca8`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de333a737eeefaac0d13f6c649fcccef7cfdba5924f40b9f9fe2db1c356a7e8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:a1d4c398c8fbcd46d8ec64dc610b811fcb88ad4aa157ec4030e1f7b37c04c303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.5 KB (259472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3697c7b81dbc658ad1830290ad15c4bd2be45b34439e9505cd33386338ca9f4`

```dockerfile
```

-	Layers:
	-	`sha256:cd6e7b45f867bf04e85f8a6f4490af63e1cc51eed39475c278d0998062d332bb`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 245.0 KB (245028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb1a46bcdf85f6edfc84c91867767b553c48f99b90152e14d140b52e4579151`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; ppc64le

```console
$ docker pull registry@sha256:ea516c8514c10cbd454882306875c3f5841eac08940bd3b420f0afe45ebbaa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15720565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3343cff7c4344b823b820afa34fb1f9916c8ccc90b4391fdef20009d717ab8f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:04 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:04 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:04 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24e3c8ccd3d413ea135087bad43be1c575e8a474baca8ba45a5a92601a82ff8`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 11.7 MB (11650671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608b208c554227296adef98051e19cb8e6dfa9a9bd696d4e130424750b25eb41`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69469ea00a7b216818c1bfda2c418691070055b648db8de236fd1cc1a20fb617`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:3b67716fef8100cbe3a97b819f3b5eec8a3b45ade380dd6c60694680464ed9ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e8b68bea37bedd2457b243f2e4fb60feb00cbff48bf89bc00107df11c74141`

```dockerfile
```

-	Layers:
	-	`sha256:35046b002605a0263c224d4e94b0c4468cc858dd3a17cd1502fe9f4ce00a05c3`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 245.0 KB (245005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2608fccbfeaae84b088d3e4a8bbc7f5bc3c618c4e885c83f038b01e0982ec40a`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; riscv64

```console
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1` - linux; s390x

```console
$ docker pull registry@sha256:c5f0aeb7f1bf9a74de6de684099cc16971a75e372e282f597aca97e0a5860862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.5 MB (16452789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eddfd79fbbab22319ec12f5d43013e9dff3ec5aaa62ba533c3230e04231cc65e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:10:16 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:10:23 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:10:25 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:10:26 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:10:26 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:10:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:10:26 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d506d01d2b30ef1caed6a3803a999484ea1c092424a4e56a6e6c733d464bcd9c`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a60787d364a5f3a5c144512414db6b0df4a4e85846986adf751a354d13052b`  
		Last Modified: Fri, 04 Dec 2026 00:11:35 GMT  
		Size: 12.5 MB (12485924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a4edccd30bf925919c4a3fc3f26096761b480902dc3518cfdfd8906161398d`  
		Last Modified: Fri, 04 Dec 2026 00:11:29 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca83422cc568a0465df508c21818b2e14ebee59fe0a14be438b701e1c097fbc`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1` - unknown; unknown

```console
$ docker pull registry@sha256:d8b597c7c4473c4abbceeea52156e22c1f1257f3e38a3e1129ccc8d297779793
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.1 KB (260060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adf0ef453df3b2408962a4278dbeee154d29c01528d4701f52bd37d10c7e786`

```dockerfile
```

-	Layers:
	-	`sha256:3c2f55565e5208d6832fd9d19ba74e817d90eb54c0663cc84f27de4e5fc4fcf7`  
		Last Modified: Fri, 04 Dec 2026 00:11:31 GMT  
		Size: 245.7 KB (245735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:656b1e6ad44b070b708e8def9dd94847078472f6408f7e20a572c8353cc1af2d`  
		Last Modified: Fri, 04 Dec 2026 00:11:30 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:3.1.3`

```console
$ docker pull registry@sha256:29172d09b5bc18e830ee72cb587f969766f6305b479daacab52575e1bbc27469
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

### `registry:3.1.3` - linux; amd64

```console
$ docker pull registry@sha256:0048f150f897f13caeb4874e7a9c581792c6a7a101f60b024ddec7d81835cf89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16998388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea940e4240a2c09fc1b8e72130902193bbdd03f6ede684cd8209ebe04ff0f26e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:34 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:35 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:35 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed7f01e1e04c48f2b49c1fd7549e0da0ef97368db4ab9fcf4f7e97f8c8c7f8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 244.5 KB (244481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a71e154adfb91e0734148ddeda2df95134905ab4f2fa229e85315d1bec9df50`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 12.9 MB (12899627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dee62b1c76e6ed295ec5a32828af0df0cbd643f1eed2451bd934e5674bb1a38e`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75163598c1d6a2f2fdc089f552ee9343eb7f5d8aac1e4221a1c27a229fa25e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:2b180edddd457c018fe3c0def363bb36fe4a1ee0f68766491d2c1739e676f02d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.9 KB (259947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5db9b25a9c0a0113951e9fcb9c260c2fea691b72ac721adfe98925a78befb6a7`

```dockerfile
```

-	Layers:
	-	`sha256:3379609f1030048480db0042ea888c3a3bf81b3e513c44396b1fe784c4fb4e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 245.6 KB (245622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ef93bc36e67f54ed121cc4195b9c4c89289c7b38748b9489808264484dcd8e4`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; arm variant v6

```console
$ docker pull registry@sha256:4ee365c2424326ff2e010a9f22bf59803f594ec5a652e5cd18a38093229a4ae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16065066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe217931ea231f6d5d62ec0f4e5c111590cbd3273922c3571d78ce79bb63ff68`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:44 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:45 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:45 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fef72b90e9f13039986b4bb558aae438d9493ab5d96730ff3f3968521e535a2`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 245.6 KB (245568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01c74231dfdb92c80b6be3d613eee777e60b4d39aa6029d6512829c650e565fb`  
		Last Modified: Fri, 04 Dec 2026 00:09:51 GMT  
		Size: 12.3 MB (12260487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571f8ea973f24775103fb123a0bb6071f6d5331043c22a2e8474f152013101`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8d4f588fc8a405bbbe5752b8778afc1e12c9c5034200a52ae5c32ee2d3ff92`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:e40b65285931104c074c7d32285daa9d4602544d4f5ea06f7ccddf927f0c09bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aef424c9293fb74a777cc0a86e4e0a479b11dd064880e9ab8c71d295574aa81`

```dockerfile
```

-	Layers:
	-	`sha256:54641eaaea333409fbf0bcbedb28c8c4887d6e4c272fe9722518d1921ca5a7f6`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; arm variant v7

```console
$ docker pull registry@sha256:868e0063d76e6f4ccf6a3ea2a0890cfc0bf0f0b1d3e8684f04933b930ba03321
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15757843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97fb357f2f191aa8f9a940ee6e70ad73560c9df600bcac1b57c44a11d11e77a6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:38 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:40 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:40 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:40 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25971c8c9844fece569cc9b4549ff9e9858142b59a22ec707636052611907bc7`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 244.5 KB (244524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a0c6b8dd2de4fff47a3177f9c7998af8eedf1a4146427f80b2031f42f6f41f`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 12.2 MB (12244977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675a1c787d99f2d066bf79d5e4ae1237602f679dea27b6bad86e943f492b9b53`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ef761abe7851ff02d3e47fcfe762209c7970caf4351e697fc8de9bfd4cf37fa`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:b3270c3b15c6e46e3c6ba0495bad9a2fa853bdeec0a7fc29df54d6eda025f8a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6da956181bbe4051aa28ab8ecff6050e5f6992998bc7e945bc8dd52be2c93a7`

```dockerfile
```

-	Layers:
	-	`sha256:0f26f945805886ae6b59018576ac7fc9f33eb74e120dfe0432df10619bd92541`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 245.0 KB (245008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e2bde71cb386ff6f84f1c06c743a83b13127b98a915ce5a3ecdd418851038ed`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:65e52f97a3770f199db74f76b3d7cf82c683ca1a7c698dbd3f5c0177fe1ff0ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16103803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54c4ca34676b0723e8179b6f1ebcd40bc566f4dfcdd5cd131bef232a2a804dfb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:37 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:37 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69a5a26b4873f6264a2a25687379ec63d87814652a567e4d5f8541bddb2ef17`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 246.9 KB (246928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9ae9fa8d88c1eca435e5c8e604023e21db547f73c42d8efdcc08b2990c9d7a`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 11.7 MB (11665673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dc6724b4f18568d53b054883dc8e6355cafb69bea9540254998572208e8ca8`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de333a737eeefaac0d13f6c649fcccef7cfdba5924f40b9f9fe2db1c356a7e8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:a1d4c398c8fbcd46d8ec64dc610b811fcb88ad4aa157ec4030e1f7b37c04c303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.5 KB (259472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3697c7b81dbc658ad1830290ad15c4bd2be45b34439e9505cd33386338ca9f4`

```dockerfile
```

-	Layers:
	-	`sha256:cd6e7b45f867bf04e85f8a6f4490af63e1cc51eed39475c278d0998062d332bb`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 245.0 KB (245028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb1a46bcdf85f6edfc84c91867767b553c48f99b90152e14d140b52e4579151`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; ppc64le

```console
$ docker pull registry@sha256:ea516c8514c10cbd454882306875c3f5841eac08940bd3b420f0afe45ebbaa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15720565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3343cff7c4344b823b820afa34fb1f9916c8ccc90b4391fdef20009d717ab8f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:04 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:04 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:04 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24e3c8ccd3d413ea135087bad43be1c575e8a474baca8ba45a5a92601a82ff8`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 11.7 MB (11650671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608b208c554227296adef98051e19cb8e6dfa9a9bd696d4e130424750b25eb41`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69469ea00a7b216818c1bfda2c418691070055b648db8de236fd1cc1a20fb617`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:3b67716fef8100cbe3a97b819f3b5eec8a3b45ade380dd6c60694680464ed9ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e8b68bea37bedd2457b243f2e4fb60feb00cbff48bf89bc00107df11c74141`

```dockerfile
```

-	Layers:
	-	`sha256:35046b002605a0263c224d4e94b0c4468cc858dd3a17cd1502fe9f4ce00a05c3`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 245.0 KB (245005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2608fccbfeaae84b088d3e4a8bbc7f5bc3c618c4e885c83f038b01e0982ec40a`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; riscv64

```console
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:3.1.3` - linux; s390x

```console
$ docker pull registry@sha256:c5f0aeb7f1bf9a74de6de684099cc16971a75e372e282f597aca97e0a5860862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.5 MB (16452789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eddfd79fbbab22319ec12f5d43013e9dff3ec5aaa62ba533c3230e04231cc65e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:10:16 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:10:23 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:10:25 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:10:26 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:10:26 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:10:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:10:26 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d506d01d2b30ef1caed6a3803a999484ea1c092424a4e56a6e6c733d464bcd9c`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a60787d364a5f3a5c144512414db6b0df4a4e85846986adf751a354d13052b`  
		Last Modified: Fri, 04 Dec 2026 00:11:35 GMT  
		Size: 12.5 MB (12485924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a4edccd30bf925919c4a3fc3f26096761b480902dc3518cfdfd8906161398d`  
		Last Modified: Fri, 04 Dec 2026 00:11:29 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca83422cc568a0465df508c21818b2e14ebee59fe0a14be438b701e1c097fbc`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:3.1.3` - unknown; unknown

```console
$ docker pull registry@sha256:d8b597c7c4473c4abbceeea52156e22c1f1257f3e38a3e1129ccc8d297779793
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.1 KB (260060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adf0ef453df3b2408962a4278dbeee154d29c01528d4701f52bd37d10c7e786`

```dockerfile
```

-	Layers:
	-	`sha256:3c2f55565e5208d6832fd9d19ba74e817d90eb54c0663cc84f27de4e5fc4fcf7`  
		Last Modified: Fri, 04 Dec 2026 00:11:31 GMT  
		Size: 245.7 KB (245735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:656b1e6ad44b070b708e8def9dd94847078472f6408f7e20a572c8353cc1af2d`  
		Last Modified: Fri, 04 Dec 2026 00:11:30 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

## `registry:latest`

```console
$ docker pull registry@sha256:29172d09b5bc18e830ee72cb587f969766f6305b479daacab52575e1bbc27469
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
$ docker pull registry@sha256:0048f150f897f13caeb4874e7a9c581792c6a7a101f60b024ddec7d81835cf89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.0 MB (16998388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea940e4240a2c09fc1b8e72130902193bbdd03f6ede684cd8209ebe04ff0f26e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:34 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:35 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:35 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:35 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:35 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed7f01e1e04c48f2b49c1fd7549e0da0ef97368db4ab9fcf4f7e97f8c8c7f8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 244.5 KB (244481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a71e154adfb91e0734148ddeda2df95134905ab4f2fa229e85315d1bec9df50`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 12.9 MB (12899627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dee62b1c76e6ed295ec5a32828af0df0cbd643f1eed2451bd934e5674bb1a38e`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75163598c1d6a2f2fdc089f552ee9343eb7f5d8aac1e4221a1c27a229fa25e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:2b180edddd457c018fe3c0def363bb36fe4a1ee0f68766491d2c1739e676f02d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.9 KB (259947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5db9b25a9c0a0113951e9fcb9c260c2fea691b72ac721adfe98925a78befb6a7`

```dockerfile
```

-	Layers:
	-	`sha256:3379609f1030048480db0042ea888c3a3bf81b3e513c44396b1fe784c4fb4e2b`  
		Last Modified: Fri, 04 Dec 2026 00:08:42 GMT  
		Size: 245.6 KB (245622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ef93bc36e67f54ed121cc4195b9c4c89289c7b38748b9489808264484dcd8e4`  
		Last Modified: Fri, 04 Dec 2026 00:08:41 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v6

```console
$ docker pull registry@sha256:4ee365c2424326ff2e010a9f22bf59803f594ec5a652e5cd18a38093229a4ae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16065066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe217931ea231f6d5d62ec0f4e5c111590cbd3273922c3571d78ce79bb63ff68`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:44 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:45 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:45 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:45 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:45 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fef72b90e9f13039986b4bb558aae438d9493ab5d96730ff3f3968521e535a2`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 245.6 KB (245568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01c74231dfdb92c80b6be3d613eee777e60b4d39aa6029d6512829c650e565fb`  
		Last Modified: Fri, 04 Dec 2026 00:09:51 GMT  
		Size: 12.3 MB (12260487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571f8ea973f24775103fb123a0bb6071f6d5331043c22a2e8474f152013101`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e8d4f588fc8a405bbbe5752b8778afc1e12c9c5034200a52ae5c32ee2d3ff92`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:e40b65285931104c074c7d32285daa9d4602544d4f5ea06f7ccddf927f0c09bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.2 KB (14203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aef424c9293fb74a777cc0a86e4e0a479b11dd064880e9ab8c71d295574aa81`

```dockerfile
```

-	Layers:
	-	`sha256:54641eaaea333409fbf0bcbedb28c8c4887d6e4c272fe9722518d1921ca5a7f6`  
		Last Modified: Fri, 04 Dec 2026 00:09:50 GMT  
		Size: 14.2 KB (14203 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm variant v7

```console
$ docker pull registry@sha256:868e0063d76e6f4ccf6a3ea2a0890cfc0bf0f0b1d3e8684f04933b930ba03321
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.8 MB (15757843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97fb357f2f191aa8f9a940ee6e70ad73560c9df600bcac1b57c44a11d11e77a6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:09:38 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:40 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:40 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:40 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:40 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25971c8c9844fece569cc9b4549ff9e9858142b59a22ec707636052611907bc7`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 244.5 KB (244524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a0c6b8dd2de4fff47a3177f9c7998af8eedf1a4146427f80b2031f42f6f41f`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 12.2 MB (12244977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:675a1c787d99f2d066bf79d5e4ae1237602f679dea27b6bad86e943f492b9b53`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ef761abe7851ff02d3e47fcfe762209c7970caf4351e697fc8de9bfd4cf37fa`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:b3270c3b15c6e46e3c6ba0495bad9a2fa853bdeec0a7fc29df54d6eda025f8a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6da956181bbe4051aa28ab8ecff6050e5f6992998bc7e945bc8dd52be2c93a7`

```dockerfile
```

-	Layers:
	-	`sha256:0f26f945805886ae6b59018576ac7fc9f33eb74e120dfe0432df10619bd92541`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 245.0 KB (245008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e2bde71cb386ff6f84f1c06c743a83b13127b98a915ce5a3ecdd418851038ed`  
		Last Modified: Fri, 04 Dec 2026 00:09:47 GMT  
		Size: 14.4 KB (14418 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; arm64 variant v8

```console
$ docker pull registry@sha256:65e52f97a3770f199db74f76b3d7cf82c683ca1a7c698dbd3f5c0177fe1ff0ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.1 MB (16103803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54c4ca34676b0723e8179b6f1ebcd40bc566f4dfcdd5cd131bef232a2a804dfb`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:08:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:08:37 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:08:37 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:08:37 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:08:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:08:37 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69a5a26b4873f6264a2a25687379ec63d87814652a567e4d5f8541bddb2ef17`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 246.9 KB (246928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9ae9fa8d88c1eca435e5c8e604023e21db547f73c42d8efdcc08b2990c9d7a`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 11.7 MB (11665673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dc6724b4f18568d53b054883dc8e6355cafb69bea9540254998572208e8ca8`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 395.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de333a737eeefaac0d13f6c649fcccef7cfdba5924f40b9f9fe2db1c356a7e8c`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:a1d4c398c8fbcd46d8ec64dc610b811fcb88ad4aa157ec4030e1f7b37c04c303
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.5 KB (259472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3697c7b81dbc658ad1830290ad15c4bd2be45b34439e9505cd33386338ca9f4`

```dockerfile
```

-	Layers:
	-	`sha256:cd6e7b45f867bf04e85f8a6f4490af63e1cc51eed39475c278d0998062d332bb`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 245.0 KB (245028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb1a46bcdf85f6edfc84c91867767b553c48f99b90152e14d140b52e4579151`  
		Last Modified: Fri, 04 Dec 2026 00:08:44 GMT  
		Size: 14.4 KB (14444 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; ppc64le

```console
$ docker pull registry@sha256:ea516c8514c10cbd454882306875c3f5841eac08940bd3b420f0afe45ebbaa16
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.7 MB (15720565 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3343cff7c4344b823b820afa34fb1f9916c8ccc90b4391fdef20009d717ab8f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:09:04 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:09:04 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:09:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:09:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:09:04 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24e3c8ccd3d413ea135087bad43be1c575e8a474baca8ba45a5a92601a82ff8`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 11.7 MB (11650671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608b208c554227296adef98051e19cb8e6dfa9a9bd696d4e130424750b25eb41`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 396.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69469ea00a7b216818c1bfda2c418691070055b648db8de236fd1cc1a20fb617`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 212.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:3b67716fef8100cbe3a97b819f3b5eec8a3b45ade380dd6c60694680464ed9ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16e8b68bea37bedd2457b243f2e4fb60feb00cbff48bf89bc00107df11c74141`

```dockerfile
```

-	Layers:
	-	`sha256:35046b002605a0263c224d4e94b0c4468cc858dd3a17cd1502fe9f4ce00a05c3`  
		Last Modified: Fri, 04 Dec 2026 00:09:24 GMT  
		Size: 245.0 KB (245005 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2608fccbfeaae84b088d3e4a8bbc7f5bc3c618c4e885c83f038b01e0982ec40a`  
		Last Modified: Fri, 04 Dec 2026 00:09:23 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; riscv64

```console
$ docker pull registry@sha256:4e25d096446758f13033418f7b476476762be27c8315871c29012db3ca7bd292
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.0 MB (16034622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690e2bc62ef130c9a2e0ea2a5866b02ab2b183d0ea89590b1b0f0b3c0bcc7fb6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 03:20:28 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 03:20:28 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 03:20:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:20:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 03:20:28 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3044046f0541824e1e7999d2857f7fd799164975f2fbd4cf21c3573c8b9c96e`  
		Last Modified: Fri, 04 Dec 2026 03:21:35 GMT  
		Size: 12.2 MB (12208523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eaed9dec1e5b430ade952fb7826242efdee41d0f65a73f42ed2ede5ec1f91e`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e29234cc464a0e5044e5007f9f08519aef512a7203f3121310db70b04e06c303`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:25696add12b73355f2d726ad2f534224600c2b667e35d4c926764ba3c9d3d588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.4 KB (259372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccdd89df14d686ecbf6d294f8cb4bd613b4d53414364b704296041d8189f4210`

```dockerfile
```

-	Layers:
	-	`sha256:7c0a8d75c3cf6e83a89a1004d4c0ce5142c0d0e5d41341eeefde310aec37319e`  
		Last Modified: Fri, 04 Dec 2026 03:21:34 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f23e33cab29bf1d4ad05df73cddc2e10ca2c5d99c05827f450fd3be426abd8bd`  
		Last Modified: Fri, 04 Dec 2026 03:21:33 GMT  
		Size: 14.4 KB (14371 bytes)  
		MIME: application/vnd.in-toto+json

### `registry:latest` - linux; s390x

```console
$ docker pull registry@sha256:c5f0aeb7f1bf9a74de6de684099cc16971a75e372e282f597aca97e0a5860862
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **16.5 MB (16452789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eddfd79fbbab22319ec12f5d43013e9dff3ec5aaa62ba533c3230e04231cc65e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["\/etc\/distribution\/config.yml"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 00:10:16 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 04 Dec 2026 00:10:23 GMT
RUN set -eux; 	version='3.1.3'; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  arch='amd64';   sha256='f5aab6783c3cadcb8b9631a21455d7fd5c51cc19beccdac810231c39cc6c12be' ;; 		aarch64) arch='arm64';   sha256='4dedb612b0efc4f73aad69fe767fd9c912a91e7f40c0dd92e71ecc2c11963f32' ;; 		armhf)   arch='armv6';   sha256='64105cb543ac376b37877805fcd7c37eaeba16f135bdefa0195441d2a56a80fc' ;; 		armv7)   arch='armv7';   sha256='6bdd266783e4f00d0002d605ad6f3f82f3db337ff7bc3008ccb701e9ec964c1a' ;; 		ppc64le) arch='ppc64le'; sha256='24796bf0f01abe74998a812ea794dcb703bf6ac27de4fdee00a5906ddb93924c' ;; 		s390x)   arch='s390x';   sha256='4c6a0abbadb9445e935a35e3b129ba5c500f228eafe62d2dc881d1d64656efc5' ;; 		riscv64) arch='riscv64'; sha256='38619c12b1f15c9d52318a76b430521b802e142f250e8152d92a59a0a95f0ade' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget -O registry.tar.gz "https://github.com/distribution/distribution/releases/download/v${version}/registry_${version}_linux_${arch}.tar.gz"; 	echo "$sha256 *registry.tar.gz" | sha256sum -c -; 	tar --extract --verbose --file registry.tar.gz --directory /bin/ registry; 	rm registry.tar.gz; 	registry --version # buildkit
# Fri, 04 Dec 2026 00:10:25 GMT
COPY ./config-example.yml /etc/distribution/config.yml # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENV OTEL_TRACES_EXPORTER=none
# Fri, 04 Dec 2026 00:10:26 GMT
VOLUME [/var/lib/registry]
# Fri, 04 Dec 2026 00:10:26 GMT
EXPOSE map[5000/tcp:{}]
# Fri, 04 Dec 2026 00:10:26 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 00:10:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Fri, 04 Dec 2026 00:10:26 GMT
CMD ["/etc/distribution/config.yml"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d506d01d2b30ef1caed6a3803a999484ea1c092424a4e56a6e6c733d464bcd9c`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a60787d364a5f3a5c144512414db6b0df4a4e85846986adf751a354d13052b`  
		Last Modified: Fri, 04 Dec 2026 00:11:35 GMT  
		Size: 12.5 MB (12485924 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a4edccd30bf925919c4a3fc3f26096761b480902dc3518cfdfd8906161398d`  
		Last Modified: Fri, 04 Dec 2026 00:11:29 GMT  
		Size: 397.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca83422cc568a0465df508c21818b2e14ebee59fe0a14be438b701e1c097fbc`  
		Last Modified: Fri, 04 Dec 2026 00:11:32 GMT  
		Size: 213.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `registry:latest` - unknown; unknown

```console
$ docker pull registry@sha256:d8b597c7c4473c4abbceeea52156e22c1f1257f3e38a3e1129ccc8d297779793
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **260.1 KB (260060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3adf0ef453df3b2408962a4278dbeee154d29c01528d4701f52bd37d10c7e786`

```dockerfile
```

-	Layers:
	-	`sha256:3c2f55565e5208d6832fd9d19ba74e817d90eb54c0663cc84f27de4e5fc4fcf7`  
		Last Modified: Fri, 04 Dec 2026 00:11:31 GMT  
		Size: 245.7 KB (245735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:656b1e6ad44b070b708e8def9dd94847078472f6408f7e20a572c8353cc1af2d`  
		Last Modified: Fri, 04 Dec 2026 00:11:30 GMT  
		Size: 14.3 KB (14325 bytes)  
		MIME: application/vnd.in-toto+json
