## `sapmachine:25-jre-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:ab2c28c920315ae54b330439f5335079bbde5b41ade88c4aab398f376fea4585
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:25-jre-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:4163a47f41c4e5be27f5ab1cd5284ea9fad4c905078f09d38f35dccd183458e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **90.8 MB (90796759 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4677b8c0cd863a0140c15ee1985f7393aef5d28b70c24658ebd7850630d28bee`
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
# Wed, 16 Dec 2026 02:59:30 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:59:30 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 02:59:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:095fad1701433b9b80f984fe1c4881907cea3c28da3114f62e22db62d47f5dd2`  
		Last Modified: Wed, 16 Dec 2026 03:00:14 GMT  
		Size: 61.0 MB (61000934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:25-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:0c5bc00787f777c0bfa2cefbc1a202db697b92aee0370fa563782853c032411b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2553228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8031177fa231796eb264fe39f341d7dd92f23fd267dd95a7d8ad73b5db248a2`

```dockerfile
```

-	Layers:
	-	`sha256:6a63fc6fc54a108715993f131ca6351b1af618f394c7e585bbfd13140798cb1c`  
		Last Modified: Wed, 16 Dec 2026 03:00:11 GMT  
		Size: 2.5 MB (2541446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa5256d8ffc8b950713ba29ee0898e6886039870ccb0d41d7476bbcee7ee181c`  
		Last Modified: Wed, 16 Dec 2026 03:00:10 GMT  
		Size: 11.8 KB (11782 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:25-jre-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:f3d29a07cfa0dc8843cdcc40ff15bcb2421fc4282f38831ff53e446ddf473f31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88916381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:896a0d1dca92f3f6a2627f007b5b35d96c29970514f99eecffff8a50a7adbe73`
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
# Wed, 16 Dec 2026 03:12:02 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:12:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 16 Dec 2026 03:12:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97d1f5964fa976364a3edf2a215e5dde19f0a54bd6278af5a3fb32bbdc6d089f`  
		Last Modified: Wed, 16 Dec 2026 03:12:42 GMT  
		Size: 59.9 MB (59948665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:25-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:5d09d0e4e8bae5bb4ed0d16cce5c82118fbbf44e4530bd6d71e13b2c0cc48796
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2553966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bd8a80db314483e46830bd207de0e1a3b28a9498f8e4abd598eb23cc2a9486f`

```dockerfile
```

-	Layers:
	-	`sha256:854c4fdaaf4c7bfb3e207d42e2ae4507d4853eba694ffe5e64add7ff58246eb6`  
		Last Modified: Wed, 16 Dec 2026 03:12:41 GMT  
		Size: 2.5 MB (2541995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b09d7f644a3dc4d8c02b71080110aff1d8edcf83bbcaeca21bc3c1fc01ff01ed`  
		Last Modified: Wed, 16 Dec 2026 03:12:41 GMT  
		Size: 12.0 KB (11971 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:25-jre-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:c044f7d4f9c9208d23a57c99fb7af0039018e1292eae4aa9b473065629f0a518
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **96.4 MB (96445965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b86163682f9fc0497e5d3532394f120f932d4e9a01f48b811086a3f64334d094`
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
# Wed, 02 Dec 2026 06:29:35 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:29:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 06:29:35 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f9c6bb105b3eea1244b9c3c47dc3826a8a98c84ce9cd33621a2adc23a3f5978`  
		Last Modified: Wed, 02 Dec 2026 06:30:06 GMT  
		Size: 62.0 MB (62036180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:25-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:f611328e6be2648e873703eac2c8aa53537611dcfe07b26f745d715dab091a67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2539339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f18af6ec52fd4707629b466a8500a63b9f6f4a97becb8992c46b11aaf0be4e48`

```dockerfile
```

-	Layers:
	-	`sha256:e26a8e944c272489aa29f05b95b6821afd69777c18d815a14ee3f3e96b273a97`  
		Last Modified: Wed, 02 Dec 2026 06:30:04 GMT  
		Size: 2.5 MB (2527472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2452f227938a3356be5a93695f36254d2e572059f0b9027cc0350f4afedab69`  
		Last Modified: Wed, 02 Dec 2026 06:30:04 GMT  
		Size: 11.9 KB (11867 bytes)  
		MIME: application/vnd.in-toto+json
