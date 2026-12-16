## `sapmachine:27-jdk-headless-ubuntu-24.04`

```console
$ docker pull sapmachine@sha256:b28412096cabf1dc28aa84c2f1f046b232a44e8ef6000432803bbd831d53aebc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-headless-ubuntu-24.04` - linux; amd64

```console
$ docker pull sapmachine@sha256:55f124f2c7c05adde8e59e18000c4ec635ab5d25869391b1a93f43fd88938f8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.4 MB (170400390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc21aac27173fd0e335b61680bbdb69a45b33f9b75339f6873f1a2cef2336cef`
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
# Wed, 02 Dec 2026 05:22:49 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:49 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2d4450e77af2fc8a38798e589bf68de6100c6ad3a20918757e3daafbaa6953a`  
		Last Modified: Wed, 02 Dec 2026 05:23:07 GMT  
		Size: 140.6 MB (140606569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1e14ae863c6cf3ff5aa7b34e631a5a60790ff19d00427e088cc50f00b750e9b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2313608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5d75740bbbaa8cd2f124e9ef767efed0ac4ceeb714afc05cbec54287ac1094`

```dockerfile
```

-	Layers:
	-	`sha256:b8a17717a9e5aa7283d557aa760d30337d0762624ea821b931aced1e24b15b8b`  
		Last Modified: Wed, 02 Dec 2026 05:23:03 GMT  
		Size: 2.3 MB (2301293 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14ae6dde0f33645859994fb2c1fbd235e6d4fe406e7551f8cac88a88114432d1`  
		Last Modified: Wed, 02 Dec 2026 05:23:04 GMT  
		Size: 12.3 KB (12315 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-24.04` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:607534017662c76958579dec521d33490570bb54be157ae033f9dc706d068867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.2 MB (166238354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a53c43e10595c72a3d17a836385336012371c4dfdf999163ce30aedbc0b231d6`
-	Default Command: `["jshell"]`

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
# Wed, 16 Dec 2026 03:10:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7a38937ba10be5a32426862d1c629d617e104f671fd46b23817d3b376071161`  
		Last Modified: Wed, 16 Dec 2026 03:11:07 GMT  
		Size: 137.3 MB (137270638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:17777c5c06053ddeb1ab711553443e067dab0ba7bfb217e9718f7ab72e016937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2326767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f13db6a36f77b3a3e130741de7d874bc5e251dc4c511f6ad9552e63c86fc0fb3`

```dockerfile
```

-	Layers:
	-	`sha256:220f99f682b6ba00eebc646646880135b0451fdc9be95a24f5d20ebf4c9c6797`  
		Last Modified: Wed, 16 Dec 2026 03:11:04 GMT  
		Size: 2.3 MB (2314252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00b9d72bc99b3fca2f27eba56ec8d47f527f9f23c57c6b1078026968ff2119f6`  
		Last Modified: Wed, 16 Dec 2026 03:11:04 GMT  
		Size: 12.5 KB (12515 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-24.04` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:ab5af310015fdbff2c465c4a1af1885998020fc64f34b61843040b2bd5c88dea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.3 MB (174328147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9de0b99e025d5ec95e6ce7c6c46b18d754b7428ec0cd60acc55bf79d7b4f3098`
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
# Wed, 02 Dec 2026 06:27:45 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:27:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:27:45 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18b94ff3652cb61411ee0f00bd66f8c798a2ff2dd1ae8736814cb5e6d3b81454`  
		Last Modified: Wed, 02 Dec 2026 06:28:28 GMT  
		Size: 139.9 MB (139918362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-24.04` - unknown; unknown

```console
$ docker pull sapmachine@sha256:fbbe06f7888c3224c300fea26dc38b0ea37cc7675f6566333e041d1fd6533866
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2312511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39fa69e7d94637288b4552bebbd1eb1c8e748b28c77361dbb5b115365acfad55`

```dockerfile
```

-	Layers:
	-	`sha256:5b74b794206d5e9dea178c9990e6a11f3f553c929d78d52bf1ebf80f65bf4051`  
		Last Modified: Wed, 02 Dec 2026 06:28:25 GMT  
		Size: 2.3 MB (2300104 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34f964381de594e5807c02ffa1acd77ee763d15d0d463aae3d225ab71487af10`  
		Last Modified: Wed, 02 Dec 2026 06:28:25 GMT  
		Size: 12.4 KB (12407 bytes)  
		MIME: application/vnd.in-toto+json
