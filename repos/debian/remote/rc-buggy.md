## `debian:rc-buggy`

```console
$ docker pull debian@sha256:20560592d115d14cffc1e72c56bf277aa83fa190a87582a0aabebf8ad59d7dbb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `debian:rc-buggy` - linux; amd64

```console
$ docker pull debian@sha256:c38ab97d627c46670541ae1baafdcb854ae6dcabdaa7870ecf8ab3bb34ec26ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (53040437 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3761c0c94d3a2e6ccc302ccfcfd6f984fd62907f379833ed2c745f30826b06f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:12:59 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5bb8a51b7ed1c38a1c9b6676e51faf87a17e6e2b0ca93d3f0bdaf67f9b95101`  
		Last Modified: Sat, 19 Dec 2026 02:13:05 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:c79a2b2c917064eca543909b0f5c7879531ab9dcdc7b15527ba74e6c4288d606
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3348725 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54117d76c76671c1901d4ccd2424ea17401a29f39c4178041a27ba31acf5209b`

```dockerfile
```

-	Layers:
	-	`sha256:3ff3bd140a81215fad1ddc48017b8fc0796fa2c91b103f70bf48d9b7df22e08a`  
		Last Modified: Sat, 19 Dec 2026 02:13:06 GMT  
		Size: 3.3 MB (3342670 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fbfbc8fe8679c41ae99408d8b8a7fe54ba99a454a9e82f8cd0015cc981783c8d`  
		Last Modified: Sat, 19 Dec 2026 02:13:06 GMT  
		Size: 6.1 KB (6055 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; arm variant v7

```console
$ docker pull debian@sha256:5af9a5ab78518eb1689d724a5c3b8c9e0ac5371e71de7b2f70d4d07c024a9e09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.9 MB (46858276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c29cc5d4bc74a66addad554541d3c36778d8cab68a1e9fcba77d9316bd7a5b3`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:14:09 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:15f7d8845a2966c0d4009c970edb646e84bf944f70c55d612c7ab26026dc690c`  
		Last Modified: Tue, 24 Nov 2026 03:40:39 GMT  
		Size: 46.9 MB (46858051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3dafaedb9bf24612c5ac14183350fcef398312f84522b990dd9e756635f967`  
		Last Modified: Tue, 24 Nov 2026 04:14:16 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:baaa63036f827b352611b7b417b1634de7baa784c77eea52c6b9931182c7e401
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3204183 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d301ba4ba4add27ebb6b7fe2452b73c004a206be881422cc85869758a743433e`

```dockerfile
```

-	Layers:
	-	`sha256:828d739bcd9c82aa66bdc0735cbfdb72434a79cfffb929757564ad0d81b00f34`  
		Last Modified: Tue, 24 Nov 2026 04:14:16 GMT  
		Size: 3.2 MB (3198063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a50ef0d6eba8baadd741ec504240344a3a2cb312d080808b68d33d65ae6e7577`  
		Last Modified: Tue, 24 Nov 2026 04:14:15 GMT  
		Size: 6.1 KB (6120 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:cd5038ecd75994dde6fbfe123da475a45c01d37c79b20880bc2051557c387324
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.1 MB (52108520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26ba5ae740e9a2f089a32182c8912fa900924bb38a8d2c6a79c6cfdd62aeaaad`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:13:00 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e22733d7464ac80c82ac654c24ff52119fa8a4fa848f04e00f09615480c0ce`  
		Last Modified: Sat, 19 Dec 2026 02:13:07 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:5ba6515a9516b75a6d139744714661f84ae86069adfead7ee2e394fb50b2849a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3351778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff3ca166afc33f1067ba8393806040d9d425abf80645de139395378ceeb7278c`

```dockerfile
```

-	Layers:
	-	`sha256:f3fda38e9fbf72c889fb943671f7095fd204b9c8a695762999debf28ae4cf3a5`  
		Last Modified: Sat, 19 Dec 2026 02:13:07 GMT  
		Size: 3.3 MB (3345643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aa1b2da50a09d39d0fb4b8691e930f08d87a7592505169934040afd5d5b471b8`  
		Last Modified: Sat, 19 Dec 2026 02:13:07 GMT  
		Size: 6.1 KB (6135 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; 386

```console
$ docker pull debian@sha256:ed43f326c410bc9dbcfe98e41d7bebb73bab1cbfde5ac76da8a5f76d158393ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (52015240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ed447f97fb11529509753497dd3fe99ca9db84892a71c8e4d8bd481a2808c57`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:13:46 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:95b9c91a07cce4096de861d03d4aee07ac0ec481852d0a91ee07530ac54eac64`  
		Last Modified: Tue, 24 Nov 2026 03:40:42 GMT  
		Size: 52.0 MB (52015015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4197f8d1a69d1f88ece9a9a3ec1a8f1a9ee4734e52ebabce7ff9be91fe50d80`  
		Last Modified: Tue, 24 Nov 2026 04:13:52 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:cf40d5e660f4d4d612569846b46371cab9a1a26b659b5a02f5a990f6f8b0b0df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3199580 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f6994f1015a07f168546611460da4fb2783ce6650cc6b52672c5006ac2f9847`

```dockerfile
```

-	Layers:
	-	`sha256:59d58cc8ff5a86dd5c5116cc36ffa14dfe0867df7936e388356140dfd3265825`  
		Last Modified: Tue, 24 Nov 2026 04:13:52 GMT  
		Size: 3.2 MB (3193546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:82152d61d92b047bf711410fc20a9e547b9f8a60f0e67693c57219f504fecbfd`  
		Last Modified: Tue, 24 Nov 2026 04:13:52 GMT  
		Size: 6.0 KB (6034 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; ppc64le

```console
$ docker pull debian@sha256:39d80936f39354afcbfbb01fc4cd5e60e81577b1ade519c4a3e61f6777c01cb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55543433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28e55d2d03d0eef3f7982fe0a880fcfc689ba91a6cea6c7dbe1bc14c1b5a8e5e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:14:20 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:4ebf0fbcdccc51c74cfbde249b871cea750097c0d83a090f6131b12b826a125c`  
		Last Modified: Tue, 24 Nov 2026 03:41:07 GMT  
		Size: 55.5 MB (55543208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29fb7507010f8f07a68b475e3fb785e1f25deae7ed1437da6212a3eff6026a5f`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:a0354f60809092891f6ca56c577940ea05e39e0eb223a189034d882f47b654bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3206420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eafa373686d654b3ba8909b32449327733e9b7d9f85c789945b21671a74de5c3`

```dockerfile
```

-	Layers:
	-	`sha256:850e028cfed9ffbc4e26d3a9a2e2fb1e4ffde36304052d1dc333e5bf08bd30b8`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 3.2 MB (3200332 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3955c168186db274c006df3a1bc218f3fac8febe404dade84905f5efbdc17507`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 6.1 KB (6088 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; riscv64

```console
$ docker pull debian@sha256:c96561840d64abaca8e5a1e8df250247ec19cd09495028661fc161890ab2f5db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.2 MB (48208722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d60f9e33f22e2e9db846ca86c4dfe3a4cdd5e0fa17372bd1e5af483c6052c82f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 23:34:15 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:a678bb71c66f6195cc7b0918da06d9de5b82cfe46a857c9e08763de761fea92e`  
		Last Modified: Tue, 24 Nov 2026 03:44:44 GMT  
		Size: 48.2 MB (48208497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3262a543d8809d8da3bd6216214717723e7dda31c3f6394288008e17e8dd3a2`  
		Last Modified: Tue, 24 Nov 2026 23:35:11 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:b4579b61362cae527fd9155db82efb71702476332ee52f38fdce331dfcab6d52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3195747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00c4ee69d8a0e4d25731c318620346554a5392fa21467083b3dd95ecb4329088`

```dockerfile
```

-	Layers:
	-	`sha256:17055583d8a08c58a94e43f59cfd322d64fee066fd2da2ab20ba3f3016b1bae7`  
		Last Modified: Tue, 24 Nov 2026 23:35:11 GMT  
		Size: 3.2 MB (3189659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8f0c21bf865253b6bf56b44cea4e02fafc7d8697815e582a00efc80ff2e6b63`  
		Last Modified: Tue, 24 Nov 2026 23:35:11 GMT  
		Size: 6.1 KB (6088 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; s390x

```console
$ docker pull debian@sha256:eb3bfa93ef1124a12b793217c9b7311fde3ebc6344579ea146b3e2daaf25b4ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (49961559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb5c3fabea51ecc70d39eb413fdbb4a9430297b77a00f94034b549a106140ba1`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1795392000'
# Tue, 24 Nov 2026 04:12:18 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:91e68e6c1616381c30fc94dbb11d38e18f243cca44e507b1722a83aafb5cd542`  
		Last Modified: Tue, 24 Nov 2026 03:39:08 GMT  
		Size: 50.0 MB (49961333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877615b6017c6b2ae069a96a634022ac044b3ef51da1cb8f0554bec007b37893`  
		Last Modified: Tue, 24 Nov 2026 04:12:27 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:b998b2c5cf6f1d30283541e21c6556267f789b79c1b6d8eb3df958ed4a13c872
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3204733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b6516db0d074ea6612e7ecdd48a7cc1f8c473d38bf0eecb79a532792aab2780`

```dockerfile
```

-	Layers:
	-	`sha256:d243ddf04ac3f2f4fb362d373071cc37781ab750f8ec3a6c97f33bcc32cd688b`  
		Last Modified: Tue, 24 Nov 2026 04:12:28 GMT  
		Size: 3.2 MB (3198677 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c87f98fdcf1bc13a95dceb5e99580af68400308fac916d75883fc37ce8ad0a39`  
		Last Modified: Tue, 24 Nov 2026 04:12:28 GMT  
		Size: 6.1 KB (6056 bytes)  
		MIME: application/vnd.in-toto+json
