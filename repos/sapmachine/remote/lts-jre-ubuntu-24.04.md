## `sapmachine:lts-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:cc232f09d4050aaf7d3afc39ce689571f9dba2a3eb9e559d04f4d6eba9f20eb6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:lts-jre-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:f3ae7e5d287eea4a8490eafdafe32dafd4f62243852fd644a94ddc937ee8890f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.2 MB (93199611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5238138b1fc064926211c90744aba90f2870a232ad7aa8b7b673e634b8599056`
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
# Wed, 02 Dec 2026 05:23:06 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:06 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dab4b85a05ad5c051d957590cdf3cd5fedf5b6dba753e0c281e7f45436279ec2`  
		Last Modified: Wed, 02 Dec 2026 05:23:20 GMT  
		Size: 63.4 MB (63405790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:7c547539e811e1d5a6ae920e13f51d5a8c7792e0cba022668a3c695c891cb5d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2540369 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c958aa69f26ec510bdd1fbb5479438f6cc47f8ecb0093c997fbbf2a8e77c6da`

```dockerfile
```

-	Layers:
	-	`sha256:feb6b6f6dbd2dbed57af098c7ac68553aaaf02784fb962869f763498103b6f92`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 2.5 MB (2528586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6205eb0edf0d9d831126482dfbcae80d7fc0782db157dc9ae1b1f9bb0de94ec2`  
		Last Modified: Wed, 02 Dec 2026 05:23:18 GMT  
		Size: 11.8 KB (11783 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:lts-jre-ubuntu-24.04` - linux; arm64 variant v8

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

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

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

### `sapmachine:lts-jre-ubuntu-24.04` - linux; ppc64le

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

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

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
