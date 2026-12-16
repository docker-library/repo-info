## `neurodebian:jammy-non-free`

```console
$ docker pull neurodebian@sha256:d2e2d6167e7f9d7faffaeea2305bbbaea92799173ceef995b20e036a3b13dd33
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:jammy-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:340a685c88fabbfa04e1caafd873277746cc8ee1d3d7e4329670a4fb806c47d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818ed2cedb8b4c8551e400fe574d3ffaf334ce49d72c1cf108ae1595f605dd56`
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
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c26ea78d705708af6025a0bccd0ad4002ccfb49556916fd80482ab91f5131b`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3626082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2251c9e75ebd5d19bffef718fff68933c5b5f69c7b3c68d90cad2a3d9b8773`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 112.0 KB (111950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a453dd737d3ddb88c1e261da96d67931949b95f64df1c5fdeb1e6af288b8343`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0171fdebca306dfb642682811aa0769c14cd9aab8770551cffec12edd519bee3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d89f59617193347d956d33dd3760351062fa9b93a32fb67a7769c5c9f98d814`

```dockerfile
```

-	Layers:
	-	`sha256:9a469f7a1cab8cf3faa68ef220fde8488abd1626584b9a8702dcb8ed3154db1e`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.2 MB (2227203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae5cdc766baa9763fdd4dab11ef803eccfbc3e3490e5af621676c3dff7b75911`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16163 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:jammy-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:41c2f84ba13bf90adec74d01498808e76bca54f743b2a50ef7f23a87cc5cb061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f68203110d1e884deb00ae85f380539853e0bd6c9b26480452e9b64a92e5e5ef`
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
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a17c0951650f48b06b53fb98a1aec209d7c0f6c2af8e73d853c33c7a59989af`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 3.6 MB (3611941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f81781e1b394b378f47451117b4d2bee8866442a5887e0853642b115bd99e342`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 1.9 KB (1903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d788d8739e916c6503324a05c3a6b0056746ba016d7b7fc2dd325fe58a66babf`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4519b9518d573c67cc2b23bc8e6133587f0e2ff5b5e77fb5123de4b16f2240a2`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 111.8 KB (111781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed90c92044df1333aa85f7dbc23b3da26abc7d9a18c7a0261e3a1cc235fdf3a`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:6b08b46905b350a47e0067169177ff6e1a837d21befa8e88c04740ad2fb349fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04836958a72879137174af0b640ec7921c2ea3e7920396399b7589a51e41eec4`

```dockerfile
```

-	Layers:
	-	`sha256:512787edb17ca9c14c8c1ea58ea632100c9b724ee48b2491d1b5ac3ff0a9f451`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 2.2 MB (2227463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c319d1b142e2e88fe0921dd6a0e5e7949680f0eb63ecbe0c6f1f8e0919bc665`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 16.3 KB (16303 bytes)  
		MIME: application/vnd.in-toto+json
