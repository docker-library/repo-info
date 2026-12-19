## `neurodebian:nd140-non-free`

```console
$ docker pull neurodebian@sha256:8f22e37f09d661cc7d7677d5a05dc275ed83db7c6e2079718d36b691f54b3a09
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd140-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:75749f2efd6e15564c62f3d9a753adc3ce4eb3b13e0420d3dbcc3187a45562cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47076711ce7c7b41f92177e8b2324c99e110821178609680eb644e905d6395e4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78870d4369244712fc426d2d74fad2f87f68a97a61adda159fea0d0df9fa79ab`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 12.0 MB (11972351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c2cc1fd1e6635ea9d64c59ad7616323ea5f125a4053b14a43484e811c26e95`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:101c561610e647eadf3d817a1671e1bd0b71906857c924c5caeabe337bab8082`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a87d5591f2543f93433daf792b332b57ee6b443e7ce7abff0b4177b34b8c03e`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 91.0 KB (91004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160af14ee5660d3c42f888a8c7e6278e92e75c137f4de32f0b94a7920c38837c`  
		Last Modified: Sat, 19 Dec 2026 02:44:39 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ed8796b089437e8ad269d8701281a609099fec3d19795ac5f4d8ae7365890594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3646940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370126475f805a30fa69d86aa820b697600e2efec6ecc73153242c4b3b9c5f4c`

```dockerfile
```

-	Layers:
	-	`sha256:73894d94b292dece84bbec6447f1e428097a255f36535b2f9eb33eddc0ae3297`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 3.6 MB (3630981 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87df94672a113ad10a04e7beca90beedc9317e065067d6b65301a32eb4450d59`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:9ba4244cf3f5729f4990424c806b2affc115c59047dcd69a6bafb81eddb8f588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c70829199190c2ae7c242d036b289f2a620d57b3e828b7850cc16f9e0bde3634`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ee14042128745472093ad10d03cc7818479a99909cce5219e87885220a772d`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 11.4 MB (11376374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90fc6cdfd7a3f509d26f7b4949a5ae59a69c99c67ebc5cd71918efeb7899f77a`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10170c7c4e894d003758d92e8bab100389bee7b3f40fe132524f8a8a683bf6e`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebfd55786e0605122584e64ee84ff38924e1514ef9816bc0a533ed2891c1ccca`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 91.5 KB (91450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed9ccffae4b3029d4f6831dba423b4bcef00e3c135074f1a16ca95085fea94b7`  
		Last Modified: Sat, 19 Dec 2026 02:48:44 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4e8809388ec35fc728b27d9f5dc2379e1b61a9ec9f158f3a30c1cc8d834d5666
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3650071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b50e2887aa434cd48d75ba998796d4bb0ea1e1141578482e7fec81733ab77182`

```dockerfile
```

-	Layers:
	-	`sha256:10650153dc0802ee23731f1df2ce6b4071cf8d4715e2566d841a0943ce778677`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 3.6 MB (3633972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ad4ddc036dc3080b924c57de8773be885e4f29219feb437a22a2d4a59fc1191`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 16.1 KB (16099 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:f6817b11b401fe35845fb9b3aeee7df93132a8af079a39b6ae75afd41a86ab69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64377605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d727f9095a71c3a85ebf10e3bced685a9e2cfc80f98fab2932d36c8bf9f1bd3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adb1e92cfa5b77a485796424e7db93e974685f5f8813787184d84fa837efe439`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 12.1 MB (12135363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be736b4729e29a7d649a3bdc5c43f4307ba0cc86776f7437fa4df22be5a76a90`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bba84689f0f55e2450290f48fd4ac0e17eb31d9846bec89462b714b816f7e6df`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061a62fa17336e4cc49d6082b661775968d6b530869e80227f7187a511ea8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 91.3 KB (91338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8440bb3981d5c955b7119d4cd3659111eec4e9c9d08d68d4cb01625619a4ff3`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:27240277f80dfc4bd2a533acc59733b7c477046031469206e6b12df6938c7421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01f9e0da7f61b6a66331bc465e6b2dc0579d6ba45275d4facf1da5f26206bfd6`

```dockerfile
```

-	Layers:
	-	`sha256:3c0b2a8c6efe0562231d37ffd99908743e8947ef6e52de5a41569fdd1d2c3973`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 3.6 MB (3628699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfe4918546b51a44b54ddd17dc897d98f124629e9b8ff57cde1d739158caaa63`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 15.9 KB (15929 bytes)  
		MIME: application/vnd.in-toto+json
