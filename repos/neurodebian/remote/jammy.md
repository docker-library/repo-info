## `neurodebian:jammy`

```console
$ docker pull neurodebian@sha256:8511b50169f84e9df5d7216a1136c556d8b6b914e366e0e91a0e94226c647706
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:jammy` - linux; amd64

```console
$ docker pull neurodebian@sha256:b29ea3849f0b4f2a80906c104ed86735d0a803f7c90fbc4951fc88a6a875b1ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e3e4fb52d30016ab7a106567e1fb0107a482090a76b1f68243938236419d77`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:57 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:02 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1703cf51f6ae2fa244e53dd757a0b072e1adf38412d166fac7df0524eb70466f`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 3.6 MB (3626050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4db25a8234fb9dafbe7c28f12707dd67c1fff57170288e645a57c1209f86b7e`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 111.9 KB (111919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e22f2261a5de8b83275572ca7f5f97905f580d8c2efd4348aff2d2824f2bafc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:919b07488193f504eb1a9919d66a2f82abb730fc19e59d2c5527f9c40503fec9`

```dockerfile
```

-	Layers:
	-	`sha256:634e8cec89d4c4939f74481fe89f293241f72ff8022ad02358f663212f3d6da5`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 2.2 MB (2227167 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad75423bf893cddd121ddde3fe6b3b17584854122fa33a4b2d99c4966e9d57bb`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:jammy` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:3029c99d3dc653d4a9a02319c2ae097b48c97f6f2c9dd4e74c74939fadb6a26a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d82ff782d6bdd9b15eb4b6f165baa230edda785a1d975a08a0bb8e50d662de3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:05 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:11 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3261fecbc9612e1e41826035e6101bf3284a9837c749f8073f95b4116b31a26`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 3.6 MB (3611894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:049ed69dbc782a51f29688260ea4a319b1a03c989a7b012a4073670846672f95`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb406e016e0cab3c61f21aec532082471d00772251c37aea8e6f97b21b4d30ea`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dd7bc37bbbc04e00712fa22852c410ce26a5c7d152df1dc759b7e498ef0236`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 111.8 KB (111789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4f442d821f817f1fbfe8196d49d5f30e2555c59880729e55343716ecf065de6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95604cc20eaac8b54fcbe2c9deac39818b6ab79d5fd79cf33fa99f2e5b519be6`

```dockerfile
```

-	Layers:
	-	`sha256:0924c7a9a2804fb1801f1cd513af006c84f38742dc665e488fc9ebaf0bae8246`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 2.2 MB (2227427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77b2c92f96c071f5871ad4f396f96492c228616096566a3be83e663b2332e1bb`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json
