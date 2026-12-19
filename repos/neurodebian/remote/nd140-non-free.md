## `neurodebian:nd140-non-free`

```console
$ docker pull neurodebian@sha256:12da1f81922a3d600c692ffc15d09c5145ed2b147577bf7f6d36ad66c9f631ec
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
$ docker pull neurodebian@sha256:960d0cc2b57bae1de24daa789b748eb4d5142b43bfff8151fb432503accd634c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.9 MB (63917674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6d0bd928e378f246405af4af35116dbff114a6270dc220078cd45424da7ba7b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:42:16 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:42:17 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 24 Nov 2026 04:42:17 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 24 Nov 2026 04:42:21 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:42:21 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:ad24eb7477cf6ec6782c9a4f3e0669cb79bb950b4d715dd6243dfd2cc7f5069c`  
		Last Modified: Tue, 24 Nov 2026 03:40:12 GMT  
		Size: 51.9 MB (51898500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67f5ce881250056b9d3061a938c5aa48cff1d70441f84519c89cbf3e4ab085bb`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 11.9 MB (11925058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7408ca7ea5353e62a0c62b4ae2f017aa7f338635eef068b1f62a219b44781003`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 2.6 KB (2633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f77ba7ba68248cfd3661774ab10b63c2f7c79f82e0cf59f39d3762905996a772`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da7d889d740b59902cb3e2fd928a34f4851a16961a1eadc3c27f1e4cbaaea2bd`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 90.8 KB (90765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71bd0adbb3c8a37335c4bc6097fc95b5b0efd9a507247bf85adbb298788a45ca`  
		Last Modified: Tue, 24 Nov 2026 04:42:29 GMT  
		Size: 447.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0bf531886ed125281c680e585df5837159c09c989a532f9ab8b38eab4710bae3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3613698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18d1e46da1d0af249490b6b0b87c0c2da2ed63401bc0aa40f895eb60174ee28d`

```dockerfile
```

-	Layers:
	-	`sha256:51ebfab3ef579c0d30b02114e1aed54d0acb11c89e373a3f991912277a05685b`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 3.6 MB (3597770 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d71b71c94b270bb4127a0851261394dc2d671adef1203e61098dcc8eb407fa4`  
		Last Modified: Tue, 24 Nov 2026 04:42:28 GMT  
		Size: 15.9 KB (15928 bytes)  
		MIME: application/vnd.in-toto+json
