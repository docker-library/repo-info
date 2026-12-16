## `sapmachine:21-jre-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:302de3473b078bac3645949e4009d472d5379ca5c477788d9914a9c9f0a19f28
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
$ docker pull sapmachine@sha256:68b6f25ff5e3accfc4122674bf58062e30582eafeb6948e4bd90d280af4489db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.4 MB (96381240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:076f5324edc9f91525bb87c2103cb81d0f5a79fa0d4e21eb8abeaf40f00110ad`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:50:59 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre-headless=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:50:59 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 06:50:59 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0916e68361f4756c7c59a2499fad4f0d23719612a166673b562b33474f71b28`  
		Last Modified: Wed, 16 Dec 2026 06:52:22 GMT  
		Size: 62.0 MB (61970467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:28aa7fedbe0bd26de456db4f49c855429b7169fe7d5f0d35f79eb226aa5bfb10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2298452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1154e3bae6295d2dbbf6bdbed3dbdee13b79301e010e5247ead154763a67d15e`

```dockerfile
```

-	Layers:
	-	`sha256:d5fe5a6927a73e18ed897e3f99663229269dc317f2a320df3edd7389eafac91f`  
		Last Modified: Wed, 16 Dec 2026 06:52:20 GMT  
		Size: 2.3 MB (2287400 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91789ad4f95947a15f4909773555cd5e90883ad048d93356cfb6b3acad58e532`  
		Last Modified: Wed, 16 Dec 2026 06:52:19 GMT  
		Size: 11.1 KB (11052 bytes)  
		MIME: application/vnd.in-toto+json
