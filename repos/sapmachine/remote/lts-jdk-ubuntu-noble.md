## `sapmachine:lts-jdk-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:28946d085fd83a83c5cfbbcd90afeea09e2fed074bd0780f7a855952615b723e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jdk-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:69507976d6c6c28688afb70f04f744b1d31ee768ab9ddb72e1d39fe948ddfb36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.0 MB (171035550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2732ed25ad7e4dc82178600e5f4ed44e9dacd90103bb086c592a94d5b8d1e6cf`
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
# Wed, 02 Dec 2026 05:23:15 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:15 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b039f94a1d62d711501ac79f0543c0dbb47f9e94f53f9e87a9dc9255406eea`  
		Last Modified: Wed, 02 Dec 2026 05:23:35 GMT  
		Size: 141.2 MB (141241729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:ac21a481b5cb59483243424a8d9bc41883ca08aecfc234fd8ba2f76e4d20f538
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2571306 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:658421822850b9721c71e82a2b3c36197cebdefd3e5594c10be8a074ecb57d67`

```dockerfile
```

-	Layers:
	-	`sha256:a3b4f70719a8bd87bae7edeb96049c7b979cd0dc0887161ca90d2ddf5bd9bce9`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 2.6 MB (2555692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f279b9acc5869e81c7549f8f502cb8b843ca21dc9ae87a778c38dadfe62c272`  
		Last Modified: Wed, 02 Dec 2026 05:23:32 GMT  
		Size: 15.6 KB (15614 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:8eea5e08d4c52cc84025b6c631d78ae98a37080b788b4bf4f50386e40cdbe2df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **169.1 MB (169054545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2a219da1bf7fe6928ea9c415c45516f397801ca71439f403750df34092b0dee`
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
# Wed, 02 Dec 2026 05:23:08 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:08 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:08 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49cd4c34f6b55936b4c716eff88f8d72a5b8bfa48c53b0597689fda8fc086520`  
		Last Modified: Wed, 02 Dec 2026 05:23:27 GMT  
		Size: 140.1 MB (140090166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:83352f1e551b27cbdfece3ab4d2a0bc693d5c30eac235fbdd1568ff144228155
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2572331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24042542db487b33757288399ab0267503cfb4def90162be908aa68015a171b5`

```dockerfile
```

-	Layers:
	-	`sha256:f6e7e23aad032ad5fcef31ac348227118efa52be191a82c1277c3070dfc1f0b9`  
		Last Modified: Wed, 02 Dec 2026 05:23:24 GMT  
		Size: 2.6 MB (2556385 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3e09c7904090a5de2e9728b0c0a8e79ca4344c6c1af9af4e1d23af31d66b0439`  
		Last Modified: Wed, 02 Dec 2026 05:23:24 GMT  
		Size: 15.9 KB (15946 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jdk-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:0d48970863e80352489a1fcb79f733724bcd669858c0ae68c49269429b8843dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.8 MB (173784509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3e187902c7407596481ab1700643c96fcdb4a01db39d73b4bc9a74110c25582`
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
# Wed, 02 Dec 2026 06:31:03 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jdk=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:31:03 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 06:31:03 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46dc60086f31099dfcf2362c7af3c297a1961ab7e8c6633feab507597c327cb8`  
		Last Modified: Wed, 02 Dec 2026 06:31:45 GMT  
		Size: 139.4 MB (139374724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jdk-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c5b3392d2ac1646d46fbcb57b1dd01b41657dcc2690f202869a5ff85dc323a7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2570422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8a76952b42d62a418e65f703bd077a6e40f55cb758da780784d8142ceac96c1`

```dockerfile
```

-	Layers:
	-	`sha256:85099ce10cc124e9d5a95b87f402b2726374e379eebe36892c0687734e693304`  
		Last Modified: Wed, 02 Dec 2026 06:31:41 GMT  
		Size: 2.6 MB (2554650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f98612e4ebf3ffd04e6f71dd620b0dd30f18acc61704f12c760e7156419373ac`  
		Last Modified: Wed, 02 Dec 2026 06:31:41 GMT  
		Size: 15.8 KB (15772 bytes)  
		MIME: application/vnd.in-toto+json
