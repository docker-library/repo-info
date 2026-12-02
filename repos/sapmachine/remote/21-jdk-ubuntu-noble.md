## `sapmachine:21-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:69b43c2f6996091a280b7b729559fbd74f37f5542492783d793c21777482523a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:84cb1ef4f375730c61c74e8bd2a7ffabaea510ae14839d9f2442ee6d077cfc1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **252.7 MB (252681848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb87e347caa0b36bdad942fb3bf3da2892833918b1649cee0ba3526542e9b613`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:46 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:46 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf9691bf8bfd0ab589d4405a9a8f6ad5071a96ca402fb60e9205bc87d678fe16`  
		Last Modified: Wed, 02 Dec 2026 05:24:09 GMT  
		Size: 222.9 MB (222888027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:75d8774beb6ffc9b1bc5ee9d13ad5cb5fe26241e3953fa62ac4250564cbb85e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2622584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:749d7206b4fbb32f731c626b8d8c5ba8a4d7ad0567b310bb85a3fa62fcfc3571`

```dockerfile
```

-	Layers:
	-	`sha256:83ef0c09faa819c54c7470c628a82869c2b45006456f90e928b6f5788e1eeca9`  
		Last Modified: Wed, 02 Dec 2026 05:24:04 GMT  
		Size: 2.6 MB (2609205 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0818ae2c3fd8c70ac9ed577d6896060d1a3827cfae6b11d19c1b643989925604`  
		Last Modified: Wed, 02 Dec 2026 05:24:04 GMT  
		Size: 13.4 KB (13379 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:4e1e92fb6d12cc7368349c5e7b3ba2db66ebfaf6ff73ebfa7bf85ccd59f1fee9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **249.9 MB (249916124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b68137b603db4688537febcb0b202f3ec28e9839751f0cfd3d92b7fb9eb5627d`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:23:48 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:48 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdcbbe38d0d83d1953dd4a5a04a83c746b43d1de289fed7e2dd5a5fecf1b9793`  
		Last Modified: Wed, 02 Dec 2026 05:24:13 GMT  
		Size: 221.0 MB (220951745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:51c558ca1e4580114e0867028f76eaa384b9d8b458a1c9804278960283769f64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2623444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9180ba2ec5c36a304441ca3015fd0d408e265cf4dfa458a4a4f3888aa21fdbc1`

```dockerfile
```

-	Layers:
	-	`sha256:37139464b74a6f12b72d7d6d84aaa9670d3fa9c79d5bcfb5fc644f0bf52b1e21`  
		Last Modified: Wed, 02 Dec 2026 05:24:08 GMT  
		Size: 2.6 MB (2609817 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:64facdce7c01a2c4a549d8017bfd97c95aa27155a620119110312b12a4ce2349`  
		Last Modified: Wed, 02 Dec 2026 05:24:08 GMT  
		Size: 13.6 KB (13627 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jdk-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:d00682b9ecbd9ae9d6dfb14331dd3d4f7fccf5f5eebaf3b024c5c31f96cfd295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **257.5 MB (257474966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3457c3673945a9f401fe4ec14e6ad027d8cdee70c7f700610a4b507d2cce0e6e`
-	Default Command: `["jshell"]`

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
# Wed, 02 Dec 2026 06:34:32 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jdk=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:34:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:34:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2689c5fe79526cfe24d9054cf3e7d8417c31b383d29403a31c6e92a97501912`  
		Last Modified: Wed, 02 Dec 2026 06:35:20 GMT  
		Size: 223.1 MB (223065181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:93c4558b68839a40fe09d0c6f91915733b085a6b6e62c3173e49d2b6a4353403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2620300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a3c2af7d59a513950ae048e79c654a2f01aae0b3b5d04da18263ab3cb0eee55`

```dockerfile
```

-	Layers:
	-	`sha256:f30d928a4db5f2e4c799d627420f345fd09cdc2755bc15f8a57a0f6dd052590d`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 2.6 MB (2606805 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96d1e8044333c7fe0a551ac918027735f2f31c09b30e280b900d010e7abc4c8a`  
		Last Modified: Wed, 02 Dec 2026 06:35:15 GMT  
		Size: 13.5 KB (13495 bytes)  
		MIME: application/vnd.in-toto+json
