## `sapmachine:21-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:7fc1d90951f73bb19241d6a61b2fc54ad057c1e7085210a59e74bbc8e08e997b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:21-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:d07b072238b6735157b0f157e428f2e48a97a8f5c5f4b34b8f992e9b9901ecdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.2 MB (96192294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9ce70f53741116e66c1afab0ead59e7bd4b9d8e3826be20b90fe8a2dfadbe83`
-	Default Command: `["bash"]`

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
# Wed, 02 Dec 2026 05:23:28 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 05:23:28 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1769a8d45aef5953a856b8146613a09b26661ec15c3bfabae49cf5b0bc3261f5`  
		Last Modified: Wed, 02 Dec 2026 05:23:42 GMT  
		Size: 66.4 MB (66398473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9c1ecd8f2430d37ab8721c6486296a92746376aff165488a02b9bda72e6b0ef2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2533914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27f87c34b061f0d7d6e049e39d91e347cf80206f9c1eeeeed8319ce2cd4ba374`

```dockerfile
```

-	Layers:
	-	`sha256:d7fda2ce8b8f9d6f29acf34c3c60a6bc611222cc569983ed3f8de0b044e73ee2`  
		Last Modified: Wed, 02 Dec 2026 05:23:40 GMT  
		Size: 2.5 MB (2523112 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11d73f5fa37932ce151ad3121d7295d75f037e5e6258a2ad0cb8fb6f9fc0223e`  
		Last Modified: Wed, 02 Dec 2026 05:23:40 GMT  
		Size: 10.8 KB (10802 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:1cd866275bca8ab257e8d7a7db668937686d1e6d3fcb6795d66e1cf792f2d4e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.2 MB (92158167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd112dfce79a3ed0ff6466819e191d6dbf6839a5985b44b604834ee67e602bbd`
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
# Wed, 16 Dec 2026 03:14:00 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:14:00 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 16 Dec 2026 03:14:00 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8763d4f0b5ccebda1a6e6b1c9389366b90dceb4a13766c45e8af9fd0e23d3e82`  
		Last Modified: Wed, 16 Dec 2026 03:14:43 GMT  
		Size: 63.2 MB (63190451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:64cf47eef5644f600338375edf461695489d0822271ceeee407ec5d1a7e3b20e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2547440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:183f96c85270727e4248203ed241abcac891450186830612fc177722961a36dc`

```dockerfile
```

-	Layers:
	-	`sha256:4d95d640c44d02127ff98844c15d3ed183783a5b8087bfe127c5103ffff514a2`  
		Last Modified: Wed, 16 Dec 2026 03:14:42 GMT  
		Size: 2.5 MB (2536488 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:61475fb1308f35b6d41513c4d8e93f028c7001e2934a410c446cb498ecf43c35`  
		Last Modified: Wed, 16 Dec 2026 03:14:41 GMT  
		Size: 11.0 KB (10952 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:21-jre-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:23e0b72852e8fc8c4b028c264c50d94533941dc47073d9e418351c63adcc4b2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **100.9 MB (100880543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b1e666b505987d2517c07ac492cb6e5b4a1381776c3b0228293703fe706a852`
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
# Wed, 02 Dec 2026 06:32:58 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-21-jre=21.0.13.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:32:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-21
# Wed, 02 Dec 2026 06:32:58 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2af637f8e42f3f36507ffa84d9b77cc54376f9e9f5b26d84e34f84475ab7311c`  
		Last Modified: Wed, 02 Dec 2026 06:33:27 GMT  
		Size: 66.5 MB (66470758 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:21-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:33cf18de1b196cde683a363f183ab074b1bd3d49c1fa1de0b8eff8921c7f3d66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2533480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7dd31d8427f054def29a14110083cf372778ee8af8988a1155ee9938ccc578a`

```dockerfile
```

-	Layers:
	-	`sha256:55ed3f27bc8789d801b96647a69b89637270cbaf38cdb22469e2ec8c6e60fefb`  
		Last Modified: Wed, 02 Dec 2026 06:33:25 GMT  
		Size: 2.5 MB (2522610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02b54a2e265c03b167761d9896c883c323635503dc98067a3637153af3742dc6`  
		Last Modified: Wed, 02 Dec 2026 06:33:25 GMT  
		Size: 10.9 KB (10870 bytes)  
		MIME: application/vnd.in-toto+json
