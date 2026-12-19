## `neurodebian:sid`

```console
$ docker pull neurodebian@sha256:52e20e63e16e0e86bd6a70cc241f4f264725039613056f53fa8b467da38bb2e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:sid` - linux; amd64

```console
$ docker pull neurodebian@sha256:ee03b62b57f105af52397073aae1406e7bcf325b2628458a9de8d57944c36999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64970705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e16c2af80de76bb10af7324d25b64317feaf54a97dcf70bf10564fc5764f22d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:26 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:346457a389ddd5860faa783e2571b12785e74f731fa8f3cf8e78452080dd7052`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 11.8 MB (11835347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a7391a9b8a7809fdedee929fef3d423e4352511a9136e8ac5aab02f0d78cccf`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aab3d249d24650b374e5bcd9ffc259585579deca9d54a38b28320c3c89a5a92b`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebc0f9a6faa0a025573af0b0d104bb33d445e659c11fe3c52c5cad510737622`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 92.2 KB (92241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:950cb0bc28abd60d92dbfb93482ea37c77ef788a94ebc4a105117eceb61997d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd929296980145ffc8c754de26b91c370d9f3111e5ff269a1328276cd55a5bf3`

```dockerfile
```

-	Layers:
	-	`sha256:99b81f78dba7342134bc58f94fcd7dca705985fb45587b973a02043a7090fc80`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 3.8 MB (3758707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1ecc53a0345dc5db51405d6820b20d7e5008dd2064ec4b5e29fc7a49b38a5ea`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:aa4482f8c6f2da3183a7b6d91deabf1b8dced9248179c870c1abcad4b8c4636c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63427721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bea45304259c56b6bfbd54687ff93067c7cf6c8b87e468ba8b1a68feaffd5c20`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:41 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eccee3823b9a62dc328a7c3a589831727e2dc9fc6276c0f854457d338dbcbfa4`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 11.2 MB (11223870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b28d8a32ac97838025aa43ae2fdad4b72c2fdf8fda99b74eb6c45e9f4122d9c`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83f4939c80634d1e8cff538921d2f9afef8d15120c6299348711d982b5fe6425`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:942e25a526230c61e39ab4c3126c1ede35356c5ca58b69553f58e21c27030e88`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 92.7 KB (92651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:69a450321270f68a8641b4861fffa234fe9587836a73960997a44203252f04a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3775728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d062acb4ea6971d16080070a2893b6b8983318636c9e253078dc11dcd7f06dc1`

```dockerfile
```

-	Layers:
	-	`sha256:f08bd1b0568b9b67f4693a628fd8a6bfd2420d1d2b18524d25e1ff9201ebab8a`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 3.8 MB (3761700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a1321fbedad860892e7e4abc54845ade225bdf59dd2f195f4b8e7354f03617`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 14.0 KB (14028 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid` - linux; 386

```console
$ docker pull neurodebian@sha256:6b9a25077ba37ab2616b125fce2048d6166d4070e45f323363775cd61b20cbd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66224891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:873346d7c4b8a8907ca528e3e1060e534b4a044e8e483782e41e9c0858b1a838`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:19 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c31fe0206b47e7d6ff6cfff02d30b962614f0b50d2790dd86fe72610a1e8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 12.0 MB (11969198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd9fe0bd1dff1672475b9dca9e4c4b395adb38515d58b1a8c6eedd31247d51db`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 2.6 KB (2633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad1d7402736b0c30727a9b90453a2d994caf7fefa6ea45f2dc492da566f63c03`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7accd83eb0329efbb1d3bbcf0b2d04c49281cf62c9d56c2840b482381eea039`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 92.5 KB (92462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:093fa51cb2572b947ec5c97e76f0a6238be03766ad3ef69d0fa20424af13243f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3770296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971379fba0a0aff49a1000bee3a3812e8f63f0a9005f477b638e200c9d30f332`

```dockerfile
```

-	Layers:
	-	`sha256:fbf381232ec6d1b83028b617a40b598f04854538e4789174cc3b22996a9c1b81`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 3.8 MB (3756420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a087323de78a20058378734b36a422f0cbd2df7acee81b4cd9450d513157ec9f`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 13.9 KB (13876 bytes)  
		MIME: application/vnd.in-toto+json
