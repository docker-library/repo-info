## `sapmachine:27-jre-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:00d071a7a2b49ec8dc1eec93a1c5ccb007c2c1868120dccd4b19e1fc534f1b60
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:5c433fb44571d630bc0c9b2d8e793394ca9a96e5d6457eea9b564b781296bff6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.6 MB (91610641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d53e94252590f84214d9330e36a2044b5570d0e1e33476dcfdb15b0381f62441`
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
# Wed, 02 Dec 2026 05:22:14 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:14 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:14 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6283f86c5e48cad904d7658f46aa195eaa24d083d3a48c8087ed1aafda0a3b7d`  
		Last Modified: Wed, 02 Dec 2026 05:22:27 GMT  
		Size: 61.8 MB (61816820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:907d4c597e148d8397d4c779e90c3b32c7d4f23f620c7c2115c6cb71a9bcaa43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2292235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fb0eb2ea6a550fff53b74438dfab2a798c32794435ff2c4ccd9a5ae75535458`

```dockerfile
```

-	Layers:
	-	`sha256:7ecf068807058b40e9f8d2e3f45382f369703d86219644be73912c432dfaa4e0`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 2.3 MB (2279921 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0a5cd7ea31d54f173626b0e70283f1552dbdb14c11cfdcb432b05f7f731bc89`  
		Last Modified: Wed, 02 Dec 2026 05:22:25 GMT  
		Size: 12.3 KB (12314 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:33c1b546218f9d2b6b2a882162490b9cf59660b779f52584d58c9646e51dbc3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **87.4 MB (87417479 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86da1db515c207051718eb9acc86c1616e5ffa13df7dea800fbe15c8551a7ff5`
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
# Wed, 16 Dec 2026 03:10:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2460cc4e17e7a46c63af5cfcf7639ff1cdbf1055b328a48fc39a7149ec013de`  
		Last Modified: Wed, 16 Dec 2026 03:11:02 GMT  
		Size: 58.4 MB (58449763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:9f6e1fdebda4e68700d106b9b0d46168521858d17945c970573d78b1833e452b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2305394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad37dfb98374e9c1de0a409fd0d3ea0742dc44a38cd3a0b7a2d98f1e22253fc8`

```dockerfile
```

-	Layers:
	-	`sha256:0a77f358d7c285abda007a70abfb67de25f5fd1de60734cdc8fe90df9eec75b7`  
		Last Modified: Wed, 16 Dec 2026 03:11:00 GMT  
		Size: 2.3 MB (2292880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75d83f7b29f751b191bf819b7e40b0bbf2c0862b02c578cc8808a3411b9cc3a7`  
		Last Modified: Wed, 16 Dec 2026 03:11:00 GMT  
		Size: 12.5 KB (12514 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-headless-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:8b2d63611ce21b1d23955dae2be2449805ce418049728d392b5b931bccb14767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.6 MB (95607308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7e00c56f947b7153b21a919be9c11dad5ed35aabbc34802a570adb43ede0444`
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
# Wed, 02 Dec 2026 06:26:04 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:26:04 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:26:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b389108815ea0560e6ad0e7eb2be2ef53496c8907b5ca5c03a71a5b8dab78992`  
		Last Modified: Wed, 02 Dec 2026 06:26:35 GMT  
		Size: 61.2 MB (61197523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:cbe6f1a3ca741ca024d6ebab83cb428ce5b2ea08276c5bd0f51cb8f97d8356f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2291138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33c32dc680dbf0ca6e24f908942849b6ed7c62920c120b2624b1f5ca07c2ef60`

```dockerfile
```

-	Layers:
	-	`sha256:ba9d3dd709fd84134c606941e3f29cf998eb7fc820270608249ac8692254605c`  
		Last Modified: Wed, 02 Dec 2026 06:26:34 GMT  
		Size: 2.3 MB (2278732 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c75a5db70178b994ce8554485e7c7c3ac90f119757d87c1087799805cb065527`  
		Last Modified: Wed, 02 Dec 2026 06:26:33 GMT  
		Size: 12.4 KB (12406 bytes)  
		MIME: application/vnd.in-toto+json
