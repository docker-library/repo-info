## `sapmachine:21-jre-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:3e484feb1e9717dc0a201324a303d9c9f1a3df29f548a227b1207345a74e9095
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-headless-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:88d3c2202482f1e7b7d9c67a6e4c287d9adbc6d4b1cea11f55f5913e163ea34a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.2 MB (92219599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ab511b43a42f395afa150fb88639286ea41c78fffd870c24222ac67fd25fe9a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:00:39 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:00:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:00:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a04f494bd96931d5911f4cd8f9983f7c018128581048284b9f72afb94c1184bc`  
		Last Modified: Wed, 16 Dec 2026 03:01:19 GMT  
		Size: 62.4 MB (62423774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:2c88d61d31677c6e07782f1f36282def2af26db25221a0387148ad0d48c8d404
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2299381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:366a4ac7f879a43aebba95f4c860db2cff8abee3c23c0af9bf6a05f9ed7bc4fb`

```dockerfile
```

-	Layers:
	-	`sha256:a81830de15c22a6a38954d216633e475c195e1b1fa62355394be9500759664e4`  
		Last Modified: Wed, 16 Dec 2026 03:01:18 GMT  
		Size: 2.3 MB (2288397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:954621b8a7dc53c0c1a8e545b04cc1fd74645bf6f5fb32fbb3c4c6053a0759ee`  
		Last Modified: Wed, 16 Dec 2026 03:01:17 GMT  
		Size: 11.0 KB (10984 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:f354258fec0c5218f2225bd8e1484a8a53d4f3d7551d9a21af5bc811d13a62db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.6 MB (90572899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d285dcf279fafa3cc613333d7f6b90cfbd94d6fd16c55db278a988c9135f2d31`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:13:55 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:13:55 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:13:55 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e2b175c1cee6b95dfec0ee0fed8506b1d735e8cdcaa9773266fc8f79aa8882d`  
		Last Modified: Wed, 16 Dec 2026 03:14:35 GMT  
		Size: 61.6 MB (61605183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0bd6d378810492159888d71d6b44217d848bf2c6f4fbf331091111f85795a0e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2300040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54c0644828923c582c797b1f46a2ccb291e094988cf30ace0f33ca9655b9b235`

```dockerfile
```

-	Layers:
	-	`sha256:7b5576169c74978d3276b459111fab1564acaffa009e51e515dd24ab0569a44c`  
		Last Modified: Wed, 16 Dec 2026 03:14:33 GMT  
		Size: 2.3 MB (2288904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ca55d9627d6c63952055cf3493bcaf8f2176dd10b6ccf42dbf4273a08ef2418`  
		Last Modified: Wed, 16 Dec 2026 03:14:33 GMT  
		Size: 11.1 KB (11136 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-headless-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:2da2958d40e57ef6b233e127a7c1694599a9d8e3a25aa6d5ab0fdc141a05c5e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **99.1 MB (99062312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1871937cbd6859f88a37941b2ba27cc0cc59d03b1d0e57a59f83d9fffcdff158`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 06:32:52 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:32:52 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:32:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a41f0ffe6b10c7e8cde5b63869fa90cd9625163c7d10b4b9b83183e4eb3f0693`  
		Last Modified: Wed, 02 Dec 2026 06:33:22 GMT  
		Size: 64.7 MB (64652527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:99f984a628f20c1bcf2361cf163fcb52e2902ac2f9074d3a28815088505363d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2286460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:011e4b53dd112ae46246de9b4e8cb0212259d479600a00b20a97b82e3ffd1cf3`

```dockerfile
```

-	Layers:
	-	`sha256:0f56c89ab19c953972e7a7108d5520221c54b8e4fb9914144d3e19e8b69be7a3`  
		Last Modified: Wed, 02 Dec 2026 06:33:20 GMT  
		Size: 2.3 MB (2275407 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:733ed4149bdd923da066550ae65bcbe738d3df6a35fcde3b9fd31799c9487695`  
		Last Modified: Wed, 02 Dec 2026 06:33:20 GMT  
		Size: 11.1 KB (11053 bytes)  
		MIME: application/vnd.in-toto+json
