## `sapmachine:21-jre-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:22ddba0d7d833383e3649d28c98819347b8fb76d40fc0cf2510614bacd07b15e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:a33cd88d8970ffbf3a6f4ac267f2d3e8ecb6766a240ffb4561f5236b3719bfca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.0 MB (92046890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b36ecfde74efe09ed271706bd17d2ef812b2ca0e3eceb0d1f97dcc4169503918`
-	Default Command: `["bash"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:33:24 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Fri, 20 Nov 2026 03:33:24 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Fri, 20 Nov 2026 03:33:24 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa7865e924a55c3e04eff685d4ffe8c0eed6b6c0e4cacd206e689a0c1aab8d5`  
		Last Modified: Fri, 20 Nov 2026 03:33:38 GMT  
		Size: 62.0 MB (61977075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:edbabfd780aa1b0f261087f014411ad50e87383c74d7ccb15f28b6b29d6952e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2306885 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a7ccc7a578da5a0e2dddcad694bff7a31a17f102aceb7de51a5b74fe4fdcd62`

```dockerfile
```

-	Layers:
	-	`sha256:c39a5d425049def6c6e30134236e84913d47a94690aaed2f345658a55a737f6b`  
		Last Modified: Fri, 20 Nov 2026 03:33:36 GMT  
		Size: 2.3 MB (2297253 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce1b2842993543a2c85d21c98f37b3d7a43db78046a99b895a264de12088a82d`  
		Last Modified: Fri, 20 Nov 2026 03:33:36 GMT  
		Size: 9.6 KB (9632 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-22.04` - linux; arm64 variant v8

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

### `sapmachine:21-jre-headless-ubuntu-22.04` - unknown; unknown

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

### `sapmachine:21-jre-headless-ubuntu-22.04` - linux; ppc64le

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

### `sapmachine:21-jre-headless-ubuntu-22.04` - unknown; unknown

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
