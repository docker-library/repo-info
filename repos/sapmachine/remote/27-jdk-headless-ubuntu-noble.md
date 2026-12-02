## `sapmachine:27-jdk-headless-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:accd671595bb5fe00aaf1668668ea33f614da45bd56c2bcb44bf197d49a276d1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; amd64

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

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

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

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:46b2cdd929c8aa35100500095062ada8da5dc88a6530a9c40a2232714482bf21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.5 MB (168499739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2075b8c7a134de64f05282950eefae439ddbaef0f83d8df724ffab4ed54219de`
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
# Wed, 02 Dec 2026 05:22:53 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jdk-headless=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:53 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eb13a59626df10992f49ab2bdc61d60be1382d31d7382bb7121dbc9b28dd888`  
		Last Modified: Wed, 02 Dec 2026 05:23:12 GMT  
		Size: 139.5 MB (139535360 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:c522b2710e2ee7fe6d825be4ce67318a472e25ab35e38859fe6b37d5b10574fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2314360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:362c4136fae4731e253e676b00e823a7bc6ba7f563c212f730b48bd45f8d912b`

```dockerfile
```

-	Layers:
	-	`sha256:c2eb4725d2510505dc714e4cf87277ad75b532678ba5174ec03e3524ce8ab04c`  
		Last Modified: Wed, 02 Dec 2026 05:23:09 GMT  
		Size: 2.3 MB (2301845 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac549590d0469a4a30f7c6d65182f4efbbe55c3680d53e57bf2846236d3ee6fc`  
		Last Modified: Wed, 02 Dec 2026 05:23:09 GMT  
		Size: 12.5 KB (12515 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jdk-headless-ubuntu-noble` - linux; ppc64le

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

### `sapmachine:27-jdk-headless-ubuntu-noble` - unknown; unknown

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
