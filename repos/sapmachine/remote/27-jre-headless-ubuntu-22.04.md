## `sapmachine:27-jre-headless-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:9ca2c0dec1719d6c6348e93f1578dd7dcf30f97b65ce10628d98ac67cbf061ab
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:1664fe106385fbe4650deade679d3a5776aa58035f36e20cedaa1b767449232f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88869525 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a4a63e17c9224ab1a4ae50e5f6e7af1f7f74ea143ea6e482e31d25368721fc5`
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
# Wed, 16 Dec 2026 02:58:36 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:58:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:58:36 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:978d0ae8a9b1757afde02835b7e2e287af82d1889adecaeb3f3d460f15a17513`  
		Last Modified: Wed, 16 Dec 2026 02:59:16 GMT  
		Size: 59.0 MB (58992317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c6386e83068d6e3d7c05792c363b9238920b197ec688f501448566b442345681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9484e7794b0e30a96e40fd915b506e93d9537e514cffa85f0ecc99bee9c7efee`

```dockerfile
```

-	Layers:
	-	`sha256:37ff43b685293fd7f28967054c5ae6c23feb3980ff3e882d39851a6891858f50`  
		Last Modified: Wed, 16 Dec 2026 02:59:15 GMT  
		Size: 2.3 MB (2315596 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ec3f5224193ca6ec821ab7965d8485c0786ee6cd7aa44051b6925d094bb07b4`  
		Last Modified: Wed, 16 Dec 2026 02:59:15 GMT  
		Size: 10.3 KB (10316 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:fd182b356713a01ad9a78aa03ec1dd30b1381f9a7b6767cc9b562e0be08d473e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **85.8 MB (85807749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ce4ffebf8fa9cf8bbe3aa0e3a47ab9617391a83f9e4c888356971eea33b157`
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
# Wed, 16 Dec 2026 03:10:56 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98be6e1e1784a360443d1f87168e9802fe4b41cde3b3f80509043c1c63b85678`  
		Last Modified: Wed, 16 Dec 2026 03:11:38 GMT  
		Size: 58.0 MB (57997382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1d05257b072b7a164f89eade68734ad53740b6c99395c2d1d74ead747c4775f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2325733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b57c8ea8d1133dbecc92b6166189b0395d969631deb2e0aec00a9e153cb49d05`

```dockerfile
```

-	Layers:
	-	`sha256:81dec0905915b24fc1f1a738414f129bd55c65068fc46e3262faa4d3522d934e`  
		Last Modified: Wed, 16 Dec 2026 03:11:36 GMT  
		Size: 2.3 MB (2315289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67581fee0fed2c39433869ec0c8655dbf038fe16f7949a3b50a2be71461e652b`  
		Last Modified: Wed, 16 Dec 2026 03:11:36 GMT  
		Size: 10.4 KB (10444 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:6c46af0c14def6e10ebd125f232b4facbd22ceddd21630785edd84848d9070d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92859939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96dcb359cc9b440c2fac17fd00bdd335a9496bd80299984b7790dc2bd4782f89`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 06:38:56 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:38:56 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:38:56 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9c62606a83d8a4d80c2499f0a47aa9aa9e2bdff6b0e8e727887e06dfbe18d82`  
		Last Modified: Wed, 16 Dec 2026 06:39:54 GMT  
		Size: 58.0 MB (58028946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1473d85805f656589571c65abdb9bdd9d1fc398c7d56d286d474ac811aecad6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2324378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01dc881ce7cd3589f04657f43e01adce84d5c470978a754d8f97d1b8f0ba6fb2`

```dockerfile
```

-	Layers:
	-	`sha256:2e142480f0144cac8bc024b7e0b7ed7019f4ec5379ee4027d6b6e60ec6794fdb`  
		Last Modified: Wed, 16 Dec 2026 06:39:52 GMT  
		Size: 2.3 MB (2314006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37c7778354fbcb74716ecbc9116d37d9e233506d5db2eb1e639e23b38a3e3402`  
		Last Modified: Wed, 16 Dec 2026 06:39:52 GMT  
		Size: 10.4 KB (10372 bytes)  
		MIME: application/vnd.in-toto+json
