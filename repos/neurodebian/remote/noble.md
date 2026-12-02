## `neurodebian:noble`

```console
$ docker pull neurodebian@sha256:6e5fba58008eab674a558d5c208ce74f74f76fb82986da16a7f7ac2cc0fa3584
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble` - linux; amd64

```console
$ docker pull neurodebian@sha256:dec8dc21e2955f98dc85e0fc58f902331008c78f5c23dcb9bb92902d7ad934d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33467847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baa17d06e91f9a2939f4144c98a99715045a614e749b65b36baf00620adbad74`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 02 Dec 2026 05:17:34 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:34 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 05:17:34 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 02 Dec 2026 05:17:38 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:765b95a9bc4b3162f023c6e28e73ee2e7d00cc269648650a070761879b2f6c22`  
		Last Modified: Wed, 02 Dec 2026 05:17:45 GMT  
		Size: 3.6 MB (3566144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7370582a797f297f7f33c584df44428a1fbc10c28305f615e5f31115255f3d58`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 2.6 KB (2634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:015b3adb7248bbba820192cd75e492c4946191e3b6d92cfe44e1323dbaf262e6`  
		Last Modified: Wed, 02 Dec 2026 05:17:44 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03fcc555e40b8cda3546178403a958aa0e826631e00df99a9ccc0ae4354bd636`  
		Last Modified: Wed, 02 Dec 2026 05:17:45 GMT  
		Size: 105.0 KB (104976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:bbcf562eded2afb316dc2b1f4d7364a00efb6da24249a1feb9c845ad32f82603
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2135510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd93dceb6b0fbced00a05850d229f62f5b183bee75a7488884732839955987b1`

```dockerfile
```

-	Layers:
	-	`sha256:87d29491e21b789decdfb94713cd353d138c3c531b853694da2ffaedc4496ef2`  
		Last Modified: Wed, 02 Dec 2026 05:17:45 GMT  
		Size: 2.1 MB (2121577 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:119e9ea30e381e743cb5e4a96c7a6f248293eff3cb276fd8afe5abc5550a3259`  
		Last Modified: Wed, 02 Dec 2026 05:17:45 GMT  
		Size: 13.9 KB (13933 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:27d56672d853d988e1588b962d7adbebfcc3efe5d6c290a04acd50a267a5c061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32636842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de1bb96e5d9cba56c7e342fc5260f7c9cb1ae7f24fa5cba4e2b94ca479388314`
-	Default Command: `["\/bin\/bash"]`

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
# Wed, 02 Dec 2026 05:17:20 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 02 Dec 2026 05:17:21 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 02 Dec 2026 05:17:25 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7b8a47a1cf2f7af6f63d8e7cc6463962b949cc3caf7d8bb8f020d804c4e91a6`  
		Last Modified: Wed, 02 Dec 2026 05:17:32 GMT  
		Size: 3.6 MB (3563657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:879779fe0b715699fc4d72d0cfe43f0c3cd2acde6ba8a4392e57f95c00b8264f`  
		Last Modified: Wed, 02 Dec 2026 05:17:31 GMT  
		Size: 2.6 KB (2639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab9c559bb7de988a025e0a4e544a8ed3929ffea6172dfb29496f8f43df88787f`  
		Last Modified: Wed, 02 Dec 2026 05:17:31 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fa697db9e1c1daf882b0876db95cdabe400981b769ba8241fe50b540236d5d8`  
		Last Modified: Wed, 02 Dec 2026 05:17:31 GMT  
		Size: 105.9 KB (105894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e682bc1f67e06fcc049e73e25a2de0f834b6aac3d282735164d994225767c835
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2136680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f637d617bbbd110a42f5357b546d9b37f319ca0a9a6813eac9387087cec5ed43`

```dockerfile
```

-	Layers:
	-	`sha256:09fd5b615350af8de44dac615ccf29f4b7f1e109105f03b9645307fc0dc8e00e`  
		Last Modified: Wed, 02 Dec 2026 05:17:32 GMT  
		Size: 2.1 MB (2122622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0eefc228ac8315f93f853dfa8617e454865bb6010108a06dc8d98e2d4a706e80`  
		Last Modified: Wed, 02 Dec 2026 05:17:31 GMT  
		Size: 14.1 KB (14058 bytes)  
		MIME: application/vnd.in-toto+json
