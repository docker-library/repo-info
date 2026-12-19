## `debian:bookworm-backports`

```console
$ docker pull debian@sha256:e2a1978d90097081af20f2fbe5e3e77a0793602118d9c50e9fe5a1ad350ca0e6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `debian:bookworm-backports` - linux; amd64

```console
$ docker pull debian@sha256:7bd41b97790a162176d3027eccb6a313e33947270c95bcfc544a0769fea8a17d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.5 MB (48533999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e7020a4bfece02a471f051a33ffa2aa46844c190690569adc13dc1b93c2e493`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:29 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32ba098be73452db53a83770e62d2831b56aa23a96432b09d1f852cedf5178c`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:76f157c7a6eba1c80ab71b9761a9d7b5abe5f49f0e4cc987eb14143bcc6301b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3749782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a747c8bb5931f7df47d75df82f1e7338f25f942cea33d1a52ba3bf422b97507f`

```dockerfile
```

-	Layers:
	-	`sha256:278fa402e11bfaac0cfdade4f1dd9855127f934ddfa199584f2c1c796146511f`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 3.7 MB (3743978 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eccd9f95a4c9d87a160adbfd84904432dae6653096c94923f6e16c64a204570e`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 5.8 KB (5804 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:1aba36fbff4c063ba3ac09c791c671111dea999881c83baa29866cb23ac7a677
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44223426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27d1cfa66f4f4beeabfe9996c189db329c06094ff955420153cfab74262d3272`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:13:23 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa3259fd2396208e8c9573c23f42f9ee208d7ee19c6e1d107d5748330be6619`  
		Last Modified: Tue, 24 Nov 2026 04:13:30 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:cc4edb53de7e53d45045c025c36047037887189c58e95846e766bbcab2e8ba4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3742221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59591c9097e9e8cf45ac88517c69063f72d4ac34b7a1f1d6449748b99157d177`

```dockerfile
```

-	Layers:
	-	`sha256:c39f5dac341724a02f9a7e743d2fe2159f80fc6cffc59cc8a034784506487e76`  
		Last Modified: Tue, 24 Nov 2026 04:13:30 GMT  
		Size: 3.7 MB (3736361 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f11eda491ce107644e45b034b301e52fe76a116ae9bb75a78def2be8f651e31`  
		Last Modified: Tue, 24 Nov 2026 04:13:30 GMT  
		Size: 5.9 KB (5860 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:5a812cf3fc8aa714779cb3cdefeeeab5e215326cc14efb8e28834c94612ef1c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.4 MB (48431560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ab70ff387cc3228d7d7675810b85cd876c59963d4c118a94183938c8be5671`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:12:29 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32ba098be73452db53a83770e62d2831b56aa23a96432b09d1f852cedf5178c`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:678b0c3772ed23f13326a5a9213843d7692d1ccdf4a5d0f0f88dd2118ae30401
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3750065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85ca2de0ec7505c98de295a59d14512aa36fcde1f55ad31ba9b71fbd90698096`

```dockerfile
```

-	Layers:
	-	`sha256:d9ba8ba2731907549de7dac1e469b3b675dbe876d16a46b906fabc4c9d6f5c90`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 3.7 MB (3744193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6cb8859da7338bfdecc75faa46ec5686fe4c93b353d55a8e4f14f3144107f3c6`  
		Last Modified: Sat, 19 Dec 2026 02:12:35 GMT  
		Size: 5.9 KB (5872 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; 386

```console
$ docker pull debian@sha256:6759478f504c77b9bbade74f8df6735547787a70ad084a58836f122218b8fc7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49515756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6b62d9b3546719cfca43fef54b5c32c96a1918227f3f4fa92159e662befba33`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:12:46 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50007ff42d7ba08ab1f0ceecab57fdb5eafd4f9116aa7d9670a2b7409303a047`  
		Last Modified: Tue, 24 Nov 2026 04:12:53 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:786e9299ed4a1b11b48c95fd4a33697ba959c70e4a265d587ef71fd932a4c9ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3737165 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4d0e3a1edae99e9f94294cf55ef1afc4c4442703b3acbafde9ab31138dec49b`

```dockerfile
```

-	Layers:
	-	`sha256:0dbc5edbd02b42571c569f1a2b2e89021fa703fea63dbdf04173dc9111135f55`  
		Last Modified: Tue, 24 Nov 2026 04:12:53 GMT  
		Size: 3.7 MB (3731378 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9abd6e78100b77e7263eda3cd30609d4341b6e0318f79dd4481e6065b1bc584b`  
		Last Modified: Tue, 24 Nov 2026 04:12:53 GMT  
		Size: 5.8 KB (5787 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:bookworm-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:df71f0486e31f46ec087804535c4220cdfe33ede966e532b52718e2a1bdf5235
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52368727 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8444a156add9fc0fb9677fb9f972ba7fd8ab249af31655c26a7df8b1a026846b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:11:53 GMT
RUN echo 'deb http://deb.debian.org/debian bookworm-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c23b5be164364fed7a82ffe72f21fff14724a256ff1768d3da8c384a382d00ee`  
		Last Modified: Tue, 24 Nov 2026 04:12:09 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:bookworm-backports` - unknown; unknown

```console
$ docker pull debian@sha256:2d3b066a2abe0477cbfef5424dafe9aa6ba3fddfce102fceaf612285c596a992
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3744370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abd1d1f6f36b01e4cfa4913e3ebcfbd1ad50a9385daf55a9e77d406f2cbd96fc`

```dockerfile
```

-	Layers:
	-	`sha256:082c126384cf4806b8e6142c73f97f500ddb13cc59e1231aadabed0a0867374f`  
		Last Modified: Tue, 24 Nov 2026 04:12:09 GMT  
		Size: 3.7 MB (3738540 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97f826ef798a23bee6dffbe6ed8d162399dae2615604a2c99adeec45d7f32953`  
		Last Modified: Tue, 24 Nov 2026 04:12:09 GMT  
		Size: 5.8 KB (5830 bytes)  
		MIME: application/vnd.in-toto+json
