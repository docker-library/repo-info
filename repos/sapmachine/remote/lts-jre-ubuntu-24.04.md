## `sapmachine:lts-jre-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:cd5f85401dc64691328f1ffb593c0660a7351c533e866b88d40649a5f838e663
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
$ docker pull sapmachine@sha256:19fa6ba9d364fbcdb843b75d84a53a83b2ac033e21067d1318cdc43114cd746b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **91.2 MB (91170673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:780b3d17029a022d70ba80fe08c41e9950cce6b2ba8911f5b7c86d78d7f6e94e`
-	Default Command: `["bash"]`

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
# Wed, 02 Dec 2026 05:23:06 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-25-jre=25.0.5.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:23:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-25
# Wed, 02 Dec 2026 05:23:06 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7662eb518205a12e154c8da2d5014f04c54653ae063e3f9285b742d84d7bb3ab`  
		Last Modified: Wed, 02 Dec 2026 05:23:21 GMT  
		Size: 62.2 MB (62206294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:lts-jre-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:180db72372fd4739830509c4e754660dcdeec24761852bd94d2354590f1c6198
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2541106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79ec986e8150cc931841970fb26dc21591656e03ec024d392eeac8957773ae43`

```dockerfile
```

-	Layers:
	-	`sha256:567a9bdb9f52d97c4c00e09fe999796781f25251bbb49614160872ea24d42a35`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
		Size: 2.5 MB (2529135 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:68f320c524efc7b66c4f0de63e94f1e9bead221c50ff2d82b68ee7d8f89be119`  
		Last Modified: Wed, 02 Dec 2026 05:23:19 GMT  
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
