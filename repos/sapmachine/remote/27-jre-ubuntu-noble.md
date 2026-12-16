## `sapmachine:27-jre-ubuntu-noble`

```console
$ docker pull sapmachine@sha256:65180ef04d663884c30d06213b772c647ec60011d5a2e301611bb5d0312fe34d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `sapmachine:27-jre-ubuntu-noble` - linux; amd64

```console
$ docker pull sapmachine@sha256:7003a5a30fd6b470ef8601ab08a1e6efc1648697eaeb2d0472c8145fd1d0afb4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **93.1 MB (93110993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4cdd51a8b40c48060861e6d7a0a34ef5b92acc260df0cda9c89ac99656c391f`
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
# Wed, 02 Dec 2026 05:22:34 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:22:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 05:22:34 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4736051b295484a5331694498d0cfc08b64b2c8335107b2c67da0c1b002657d`  
		Last Modified: Wed, 02 Dec 2026 05:22:49 GMT  
		Size: 63.3 MB (63317172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:1b1699fbadb2fed4ed8461b23e554c99d44c1c3e81e65f62bfc9d04569419984
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2539030 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8143584382da03d493477596e3d22215ff0d914fa99de84b94743db6c85f24fa`

```dockerfile
```

-	Layers:
	-	`sha256:fd4e96e98057a1138321ee78f7fa1c6458253434403912ce90929014c5961a2e`  
		Last Modified: Wed, 02 Dec 2026 05:22:47 GMT  
		Size: 2.5 MB (2526971 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06f6d1b6831e5e1a3a4269e4951c9be944ed712f216118891b09d3f23b06bbfd`  
		Last Modified: Wed, 02 Dec 2026 05:22:47 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-noble` - linux; arm64 variant v8

```console
$ docker pull sapmachine@sha256:e5baf6923dbe4275a93221bd29a029d006683daeae363ec08a40a848c93a9f76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **88.9 MB (88920440 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ab78ca31750f0bfb3fb60978dbf14596d612f91a7dde082ea1f18f71cc1af63`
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
# Wed, 16 Dec 2026 03:10:06 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:10:06 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 16 Dec 2026 03:10:06 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1abeb80a40c49b2ca9e7a6cbcf423a80948dc76e0db701d6aea8f827a533875a`  
		Last Modified: Wed, 16 Dec 2026 03:11:02 GMT  
		Size: 60.0 MB (59952724 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:8b20bf6ed818010c4b0b0c691d51b46aeec17d6da2b0204d2bb22a3b7bafd675
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2552651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c40f50a6e04b36cf0f242572ca196b5cb341939ebcea354862f19a524309a07f`

```dockerfile
```

-	Layers:
	-	`sha256:cb691346710cb91b81a6fde44ce8dcfd32651f91696c2450c7463d1e0934c86e`  
		Last Modified: Wed, 16 Dec 2026 03:11:01 GMT  
		Size: 2.5 MB (2540392 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aeedf5cbeb2939f679b3e76fab72d8cc93e97b0899328a7c0143cd56f2de40b6`  
		Last Modified: Wed, 16 Dec 2026 03:11:01 GMT  
		Size: 12.3 KB (12259 bytes)  
		MIME: application/vnd.in-toto+json

### `sapmachine:27-jre-ubuntu-noble` - linux; ppc64le

```console
$ docker pull sapmachine@sha256:080af882e2fe60ed92390f9e0e28e23e76dad610d960901d54d4ea0181029c32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **97.3 MB (97341823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbda91e612be955f2a39e419d1c7d62b8df6c0f92c7b9412a59dc8d4a505f319`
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
# Wed, 02 Dec 2026 06:26:07 GMT
RUN apt-get update &&     apt-get -y --no-install-recommends install ca-certificates gnupg &&     export GNUPGHOME="$(mktemp -d)" &&     gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/sapmachine.gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys CACB9FE09150307D1D22D82962754C3B3ABCFE23 &&     chmod 644 /usr/share/keyrings/sapmachine.gpg &&     {         echo 'Types: deb';         echo 'URIs: https://dist.sapmachine.io/debian';         echo 'Suites: stable';         echo 'Components: main';         echo 'Architectures: amd64 arm64 ppc64el';         echo 'Signed-By: /usr/share/keyrings/sapmachine.gpg';     } > /etc/apt/sources.list.d/sapmachine.sources &&     apt-get update &&     apt-get -y --no-install-recommends install sapmachine-27-jre=27.0.1.1 &&     apt-get remove -y --purge --autoremove ca-certificates gnupg &&     rm -rf "$GNUPGHOME" /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 06:26:07 GMT
ENV JAVA_HOME=/usr/lib/jvm/sapmachine-27
# Wed, 02 Dec 2026 06:26:07 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:994df2e5399bf3d16040c2ec84303fb0aa3a2a907c15336fc6848a8463b2055a`  
		Last Modified: Wed, 02 Dec 2026 06:26:35 GMT  
		Size: 62.9 MB (62932038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `sapmachine:27-jre-ubuntu-noble` - unknown; unknown

```console
$ docker pull sapmachine@sha256:dd7cf6d79b7f59c9d7dfc774fd877ee2a3afa3f436ff67632273b84d708a0fbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 MB (2538013 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2aaafd03c1229291eea110295d7b2581ef7b7a8142b762942e457720d666f40d`

```dockerfile
```

-	Layers:
	-	`sha256:bd7f0112aa7500e684545e8ddd3842a5692e676423095ad1fb3823449311157d`  
		Last Modified: Wed, 02 Dec 2026 06:26:34 GMT  
		Size: 2.5 MB (2525863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50a98e8a4b6f29b00ddc434abf041c143ac60f71dd04bef90f0dea775795e406`  
		Last Modified: Wed, 02 Dec 2026 06:26:33 GMT  
		Size: 12.2 KB (12150 bytes)  
		MIME: application/vnd.in-toto+json
