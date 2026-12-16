## `sapmachine:21-jre-headless-ubuntu-jammy`

```console
$ docker pull sapmachine@sha256:309c7abbad06b2581280c0dc527b284f84275823fc68b319602778eb6a0de723
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-headless-ubuntu-jammy` - linux; amd64

```console
$ docker pull sapmachine@sha256:02ce222809f26d92681479a637470a5c5694b13cd6a56df5646e9da4abb2c38b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.9 MB (91870151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6437b3f2a4fc819caac6b21171f626a5ad660909f9d4443a18d9fbee6ce952ba`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:01:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:01:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:01:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d94312b425deb877df9264d32030ef54bda1b28a9eae61d440e28b0006db0c16`  
		Last Modified: Wed, 16 Dec 2026 03:01:50 GMT  
		Size: 62.0 MB (61992943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:74ce7a63f11bf8b3856692bae66cd86bb88a5feeaba643e6ed133d5776613a2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db465b3e43ae96fdb5600c3900d95b03be522984f7733a07a12ccd90f1656db1`

```dockerfile
```

-	Layers:
	-	`sha256:c6e04d0fe05e4b9ad1c5bcac12a747bd1a77c5683192ac09a47b911d51257d8a`  
		Last Modified: Wed, 16 Dec 2026 03:01:48 GMT  
		Size: 2.3 MB (2312311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6297e1bd5a5bca3f24fb9e37eaa9823cc386bf66dd88df6bdb480e8e26f81505`  
		Last Modified: Wed, 16 Dec 2026 03:01:48 GMT  
		Size: 9.6 KB (9633 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-jammy` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:0171778886d129c41e2a34991c80c7f93977a746781a40d5c2cb89dbf842e5f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.0 MB (88972152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:431eda5dc92784813b5a6378fdee841ed86de60a83f7f6600e693cfcd0141ac7`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:15:00 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:15:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:15:00 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd5e6163d73123894a1711f82839e5fcff9ec3fc01b6da482e11056b132389f`  
		Last Modified: Wed, 16 Dec 2026 03:16:01 GMT  
		Size: 61.2 MB (61161785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:54bec3e72cc0438413862b5b7e04a3b53b32b6c989f56b33eece6440a2c4e148
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2321719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:445f8878db40f2ae9245ecaa039d6ad6bf400d72db843df423c6201b137d7b04`

```dockerfile
```

-	Layers:
	-	`sha256:3b8ecf6aa9354792125e228937f1a99f3e6665ac0fc14c926932654db0bfab4b`  
		Last Modified: Wed, 16 Dec 2026 03:16:00 GMT  
		Size: 2.3 MB (2311983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58d1752abd2671c91bde8c0683c682b2d3e9fc7c678c51061b88dd3b47021fa8`  
		Last Modified: Wed, 16 Dec 2026 03:15:59 GMT  
		Size: 9.7 KB (9736 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-jammy` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:d47d3eea5fc03cfa033d854ed9d82fa0ff01398dece328406e0db8c5fbca3a2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.5 MB (96495204 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d9774fe6ac5348e8c9c44b8676b7a52a8fa4ef5bb071cd2627d539b32d86eb`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:20:22 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:20:22 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:20:22 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:25 GMT
ADD file:864e29ad8b1d92dce321e0401fe4ef4bbac836267e9967e73cb6394dc831cccb in / 
# Tue, 17 Nov 2026 09:20:26 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 05:18:42 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 05:18:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 05:18:42 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a7ab357fd9dc2ccd4042230501ebce1346ff82314b13a35f8a4382786359aba5`  
		Last Modified: Tue, 17 Nov 2026 10:29:26 GMT  
		Size: 35.0 MB (35021662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68acf9bc79bab70a60d8d13232145698213aefc6800ea7b4a5d6d3fc0fa75235`  
		Last Modified: Fri, 20 Nov 2026 05:19:14 GMT  
		Size: 61.5 MB (61473542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-jammy` - unknown; unknown

```console
$ docker pull sapmachine@sha256:5a4f1769557f7c05e1fce7d2787c7183ec1147b148a0ad722ad537686250f848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2306371 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34183b1c250c39bd543ac6a1e1a5391219c312e442ec70d29ba15b8ea6a02d7b`

```dockerfile
```

-	Layers:
	-	`sha256:e5a60b97f6fbc66bb45fa1f63d9a8fb33c3f705b704e311750139772da5be201`  
		Last Modified: Fri, 20 Nov 2026 05:19:13 GMT  
		Size: 2.3 MB (2296695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9599e020e124dc0152f330d14d62259ce14dc0fc421714c67146fe7dd3294dec`  
		Last Modified: Fri, 20 Nov 2026 05:19:12 GMT  
		Size: 9.7 KB (9676 bytes)  
		MIME: application/vnd.in-toto+json
