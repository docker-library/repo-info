## `sapmachine:27-jdk-ubuntu-22.04`

```console
$ docker pull sapmachine@sha256:b31ddd02b122a02fa156bb86753b2571b84d7062dd81214fca48395a7d5f1f97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-ubuntu-22.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:2180aabe28d0442e3bb2e9f78b630a5bca9989d2c684f1b44efff6e68811da71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.2 MB (169186191 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7c481d2d88f86f22c8a251e1423ac1cbb8c916bf557fe246446c22a52746886`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 02:59:10 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 02:59:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f0a7dca40db5ac61dcc0f072d30c156cb9688c071a6d9f6a2174c6fe5fe47a5`  
		Last Modified: Wed, 16 Dec 2026 02:59:54 GMT  
		Size: 139.3 MB (139308983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:78f012ef5f604cff1e18773798becd11d2f6cd6c7a5925f87d5223da9658dc15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2603901 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03b2c2a036aff77e47952a5909355187082475b3535f65b3c3f96ac495a62d54`

```dockerfile
```

-	Layers:
	-	`sha256:01d0f6b40c826706d38edc87cedcf8a74dc2928c20d79d4572fd44eea1899686`  
		Last Modified: Wed, 16 Dec 2026 02:59:51 GMT  
		Size: 2.6 MB (2591775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:47876fa39990e9f79dbd5731643f1b6e9e22036eb04a4c0ab34591bd72c7604a`  
		Last Modified: Wed, 16 Dec 2026 02:59:51 GMT  
		Size: 12.1 KB (12126 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-22.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:e89f5ff270f8b9ae244921faa7df5225a3c69cecc52b8c3b9086daae9a5d9e8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.2 MB (166169482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21894345fd49b81e5361eae5fc563bbd2aafd9170ea90c9107cc485e06649878`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:11:41 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:11:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:11:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eae13f8cbfdeb4ba7f6d57d1418fb6bf65232c5a3b64fc363afc8dc5d695f224`  
		Last Modified: Wed, 16 Dec 2026 03:12:32 GMT  
		Size: 138.4 MB (138359115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:315b996b2bd4da6adbb92645fbddc9d3e633bdc8356d1ee084ed917ca9417698
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2603876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8724181e276707260f6643fc31962f85d994ecf567243ed049d54acb0559ea92`

```dockerfile
```

-	Layers:
	-	`sha256:038fd95e9da4892820e67db429871911dee67f42ebbb705050a5e12191a38316`  
		Last Modified: Wed, 16 Dec 2026 03:12:26 GMT  
		Size: 2.6 MB (2591550 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f563e7be218a26a46579751bb0dc69007bf3843682464a8be7a704f6cb8f164`  
		Last Modified: Wed, 16 Dec 2026 03:12:25 GMT  
		Size: 12.3 KB (12326 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-ubuntu-22.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:9e49cb4830f95fe173ad9c292eb3a5c317fb6ce7e6fa04b6b1cbaec8fdbee9d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.3 MB (173327628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:133c435f119000b32373179161222c1e38e0a50a19c9c3aa45957d5cdb62f676`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 06:42:36 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:42:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 06:42:36 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c286f039e13aac9c44596739ca22cd516207fdf271926145e0dbeb9d75cfde4`  
		Last Modified: Wed, 16 Dec 2026 06:43:47 GMT  
		Size: 138.5 MB (138496635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-ubuntu-22.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f1c7ca9172c55e12ac729bd52a1c656317e934fd12ed7149c17ce04395a1d306
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2602529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e32ddf54a59073aad62c27b336e23fd07e2369e497a8dc2492e880bf2d559b2f`

```dockerfile
```

-	Layers:
	-	`sha256:9f80e7bcda25376e45bfdc5c9c1d1a4702ff64d114dd7ef329de0008f38039e7`  
		Last Modified: Wed, 16 Dec 2026 06:43:44 GMT  
		Size: 2.6 MB (2590311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5366bdd55c6cd2ddd69eb4137ef8d06a77ab76000ec230198fa915e443e0ce26`  
		Last Modified: Wed, 16 Dec 2026 06:43:44 GMT  
		Size: 12.2 KB (12218 bytes)  
		MIME: application/vnd.in-toto+json
