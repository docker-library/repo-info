## `neurodebian:bookworm`

```console
$ docker pull neurodebian@sha256:4155b17702ae41054d3d76f9e3aaf88b5475c4a91f86e6533b7267edcffd072d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:bookworm` - linux; amd64

```console
$ docker pull neurodebian@sha256:aeeffedb1a82db22593528962d62be37f314d966fa7a2f450fee8559ea14cbfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59903097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:688d5993724d6247d979d01a0e0d05d52bea8c0418bb03b942aec4161b39a5a9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:41 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4337feb71f171b4a49f0d3f89121e198d78cf97233e1190774c4e8949f37de73`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 11.3 MB (11273703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:627e0c09e13b84f7ea2b968c47f804c7161a0086c44ad897cdc6173c6873bb0e`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1d92a53728691774c84ec641d160e2e1573383d163cb8ce7649fd225e7bac3`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0f2fa9c249c5e30f7d3fb9bbe5ea8c82b8f851a48c11399540550d0ce2062d7`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 93.4 KB (93447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:08e98e56099efbf5b5773c964287c60ae099dcc6f6ff7aaae5453548a6f7f481
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f0a300db38a0aa8b55a250b600b7a436efb8d79a879cad48dd107ef2a47ef20`

```dockerfile
```

-	Layers:
	-	`sha256:16cdd7069f50ae4464f1ad3393568d0369e454a75d1ea1218858046987369bb8`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 4.1 MB (4102372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac21cb0afd6354f60e12f48cc57e1d8df0547ac02749b287ed15ae3a03fc038`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 14.0 KB (13965 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:152e1eb1ef89d3bc88c2cbba10452fff757174d6ce943cbadece43e2075dd8bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59780116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2983be4f6c3c33287e411a532814a58acffb929733407eb8c850b682b96b98b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:47:51 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:47:55 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b125efe6e64803db0a5f5533833a7f1010aa9dcdee86656b410ccedef65c10`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 11.3 MB (11253012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df00aa3810d8c37a52585c63be9b03f1c3817067e25e15358a629de71943e14`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 1.9 KB (1901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb38c4419db53ee20ab8d69890796397eaf16b3636392332dcec34e586c1809a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45663f3eecc92d2985d4fdfc45f19c7f9f8503536e1ae19f6f7d87c1ec6fbb4a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 93.6 KB (93595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:5b195830f8f4e58db12576dd76fbd61cb9dbd8fcd30ed6e2a930f1ace66b551c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48db4cdcd5eecb7b30ad07dd45d79097ca22ec808091242030e863cee99f234f`

```dockerfile
```

-	Layers:
	-	`sha256:990b0c9cedd8aa043208b6a7ab62cf619340c7f6ed5c8eef292d608ce016ba5c`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 4.1 MB (4102614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:862eec4352b36ca8814b27b02241f53070736f5556fb9230af8b807a9ce26ae9`  
		Last Modified: Sat, 19 Dec 2026 02:48:05 GMT  
		Size: 14.1 KB (14090 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm` - linux; 386

```console
$ docker pull neurodebian@sha256:72c96a3aac480efa2b57bd3d0571030172479e460d0006f7c56f7bdd15763a11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5d5abee26b15f0d375aba6fe3a4044f7d8636e65b4cbeee9ccd4c8723113571`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:47 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:41:48 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 24 Nov 2026 04:41:48 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 24 Nov 2026 04:41:50 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdf9031ee15c1aa5df2dc8b6fe9966a623d475a4edf95bcf024ac46f86ccfa97`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 11.7 MB (11694098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc9e16d211008e8c7d96563224b69b8d1a7435789d5a72b77b846cd3a1adfbe`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0ae9d6a020bef5e2acbe773448eec5e1465288cfbd7b01a92ff7c9aaef44b23`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0244c02d2afbe77ee5ff2bdcee7dbd0e3daad8c80edd77d9f56c8f6f88e6d43c`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 93.4 KB (93441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:3ec53fa4485e5ef9bd3ec2ffb44b92a0e4694767eda16193d9a87023e6206b7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4087944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7b337f5b83b9bf9f17406373d14867ceca4e935d5c5b844be221d55e36439c1`

```dockerfile
```

-	Layers:
	-	`sha256:cc27c910644f72ba62101cb1ca78bc5b0eefa8eac58a97d40dea10a72672823a`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 4.1 MB (4074008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4d44bcd3e24e3c64ca0c27ef5d6b2d769dd80ecbb399db312f8175c53d1e47db`  
		Last Modified: Tue, 24 Nov 2026 04:41:58 GMT  
		Size: 13.9 KB (13936 bytes)  
		MIME: application/vnd.in-toto+json
