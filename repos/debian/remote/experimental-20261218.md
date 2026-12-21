## `debian:experimental-20261218`

```console
$ docker pull debian@sha256:c0273bb296a7f44de4967bd5c5cb6b0035d9b68d2390d5ef7b18944bef619a08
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

### `debian:experimental-20261218` - linux; amd64

```console
$ docker pull debian@sha256:ccb80e663917e10ee72f17ff9b25709ff8b936e4aaa102333d7b8b49a83a7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.0 MB (53040429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:866ad2ef2380b3dda03459705508fe0fe3a5fac8076c662ae90c5ca742c319dd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:32 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:239035266c15be5fa240b297f66c2e2fa8e81718cbf0f245ef0fc5e1d9330ade`  
		Last Modified: Sat, 19 Dec 2026 01:16:42 GMT  
		Size: 53.0 MB (53040209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:497232bd27cf43dc8aafaacfe3983bf157b33b2feb9ac5928a5ce8c49fc0047e`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:d8d88a9dfb4de27900755830fc1bf0858632e9ebad88e5238fa9745a6031c06d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3348787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e9bf1813cddbd1037ba3c02cc82488107d1995ec09942cb72abfb41bc334e0f`

```dockerfile
```

-	Layers:
	-	`sha256:818cc1200ba394fdd77d2ad0a0e59272daaf52bd07d743b6db222e398fd21b3f`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 3.3 MB (3342686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a3df226cfe597e8eccbd2825443cf6c9b00e1f23b748a16313aa1860a56a6451`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 6.1 KB (6101 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; arm variant v7

```console
$ docker pull debian@sha256:80f9b69f2b56e382db4f55fce2e4a50cec5c644fa1e48fca1bd64ac113abcca7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.8 MB (48810331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c41900a9d8e3797c3c0c2044fc945c2574998a315ddf04e4373b3ad6742cb2fe`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:14:28 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:1ce09556e525f8b4f9d3dcfd36b12c598387f70745ba5f30caa03277eb6f842e`  
		Last Modified: Sat, 19 Dec 2026 01:15:48 GMT  
		Size: 48.8 MB (48810110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd58270909228fe0d6e95a5c5962a37c375fb3c91babc6c3f5947d4c6d260e80`  
		Last Modified: Sat, 19 Dec 2026 02:14:34 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:5c9277b2e85e260ab5d2e60d568b077e23702821639cdb523ee18d8119aa47cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3352103 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f53492d47ef15154a17bb5f231964fc80e4aac2f61f8e3d1c2347066c01bfef`

```dockerfile
```

-	Layers:
	-	`sha256:922fafd340fb49e0fc44cebb0b6043355a939507c9dad09faa01ffaf04a1ed60`  
		Last Modified: Sat, 19 Dec 2026 02:14:34 GMT  
		Size: 3.3 MB (3345939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:864678ff77501daffa4b824c2f92bc59a78cbc6f9f53e98e9fc8fc698d281003`  
		Last Modified: Sat, 19 Dec 2026 02:14:34 GMT  
		Size: 6.2 KB (6164 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:16a164a9acfada1e8aaaa443e93d4ad385527435d9400e6e490777dee6386ac7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.1 MB (52108514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63c6afd552f27007fd64b111b287499f76c82691219eb060d6e4bc95378ffca4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:12:56 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:b282b35d54a56d06629309a324c2864324856a862585a87cbb75a0951415b246`  
		Last Modified: Sat, 19 Dec 2026 01:16:31 GMT  
		Size: 52.1 MB (52108293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014ab3f59211807a304bd8722077644da96ffba978a89524919365ff949aa9db`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:02311f82d161071ea7b37e045d9dfa3a88cc6b0f03ea01fa152f27b7a9f4a98c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3351840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a03adbd500a40addfe7f67e155e56f1799e9c69e42da9afc81164a8ebca970b`

```dockerfile
```

-	Layers:
	-	`sha256:f36f6ed8aeb4d8f2d41983d4f28be519c127543ab1318ea881838fb08de046b4`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 3.3 MB (3345659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d118ff7b562e147ed262db8be52de4e29886a4d7d81d839c8b47333c91b54da`  
		Last Modified: Sat, 19 Dec 2026 02:13:02 GMT  
		Size: 6.2 KB (6181 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; 386

```console
$ docker pull debian@sha256:08101ec561e572e4a21ceb9930c371cd4dae67306d1282a85339de0b02bcfdd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.2 MB (54160551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee3dd43d4f2515834b898575bfab2fbaccf179fefb48ba4277bc1533bdd151f2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:17 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:95128f3134f83a0d5a1922d18e5709b21bf56148e1190a21882357b63d98810d`  
		Last Modified: Sat, 19 Dec 2026 01:16:52 GMT  
		Size: 54.2 MB (54160331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2526e035eb333160ea60925bcc3033c31fa7cfaad015795f112a09f0bcf0bd6f`  
		Last Modified: Sat, 19 Dec 2026 02:13:23 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:7be13347fafffe602baa8c9bb63b25118f52705ce258f70b012d3c9069480db4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3345739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2a4f92af00ddb44475606590d39eb84d202c18d5ee38358c65760ba01aec6e0`

```dockerfile
```

-	Layers:
	-	`sha256:a1d21152a2fa275a473a7687876f8ade0f3d87697f8c1b8e1f4b8a1e76844bc7`  
		Last Modified: Sat, 19 Dec 2026 02:13:23 GMT  
		Size: 3.3 MB (3339660 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77589fe488ad1acbbe1725540b8da2f112c86301fede98ee4c2dfea373bc7781`  
		Last Modified: Sat, 19 Dec 2026 02:13:23 GMT  
		Size: 6.1 KB (6079 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; ppc64le

```console
$ docker pull debian@sha256:45689ac3021b30e42e7907b105ebebdde6a4e5a5f0e68070c0ec09ab813b79f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.7 MB (57698646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:260199f208d22ef8cc0323585c0333aa51fb2f43e8e07e6f83b45d2db83dc430`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:12:42 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:4bb818765ad19dd7af5b9b430f78aa6baae9bd3ce5705559b30e6365b6284856`  
		Last Modified: Sat, 19 Dec 2026 01:18:27 GMT  
		Size: 57.7 MB (57698426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:413eacb0604fbfe3d9172aa3faebedbd7f2c0fb77c1a458bdd3af32ac07ed17c`  
		Last Modified: Sat, 19 Dec 2026 02:12:54 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:51a25666789f03e160152019629497f3b61d26d0397137c70071d1dd0d97c6a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3354523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d2dfadca72804e6b0e5f572ff84569e4ac14b90b234291e730971ea66e66b78`

```dockerfile
```

-	Layers:
	-	`sha256:d5d9ddc0080baf7aecdeba9114cf1991e2d184d6ec572b4d5075b485cd0c2b19`  
		Last Modified: Sat, 19 Dec 2026 02:12:54 GMT  
		Size: 3.3 MB (3348390 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28e1777e3e54b358c3cbcd25a585114a7f035ca8aedfd95ca1f94b29c854c8df`  
		Last Modified: Sat, 19 Dec 2026 02:12:54 GMT  
		Size: 6.1 KB (6133 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; riscv64

```console
$ docker pull debian@sha256:96aca3630a2214e5ea4f8d076a7b73a75b74842a60211d851f8bf3bf960ff377
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50217544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa4aa6a599693559a8075faec37907f330182c288475276bcc37d6bccf0e46d7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'unstable' '@1797552000'
# Mon, 21 Dec 2026 11:52:22 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:86e718a23635027becdffbb060348aefa88abcf5ff32b76d57178ee0bc012d84`  
		Last Modified: Sun, 20 Dec 2026 19:09:34 GMT  
		Size: 50.2 MB (50217325 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16b34bf279bf5d74f1a14aba99a8e1673259d790595fd98017175c1b0b7aae6`  
		Last Modified: Mon, 21 Dec 2026 11:53:19 GMT  
		Size: 219.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:15621359649f12cd9f346bd629e3d76d50a97de416fd84505a2069af32ba3df6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3341743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3eea6875649a029fe2affcf96ed55d497dfd28501009ca877cf9efe913563c5`

```dockerfile
```

-	Layers:
	-	`sha256:41b98cafea9b4b55c001587d1bd6643ba904e11714f82e02935cb3193865ef8e`  
		Last Modified: Mon, 21 Dec 2026 11:53:19 GMT  
		Size: 3.3 MB (3335610 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:068ce12567bc6b9146600a07f8e05c1f3ae394fdc991160353718b13a982a364`  
		Last Modified: Mon, 21 Dec 2026 11:53:19 GMT  
		Size: 6.1 KB (6133 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental-20261218` - linux; s390x

```console
$ docker pull debian@sha256:e033e61fa11cba7f1320a6453c19f95eaa47bd3627c9338d2a98972d02642f2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (51994577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38abdff71a12c2b937e7c9ec68ad5702ef0df227e7658ae70289a24d8777b8a3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'unstable' '@1797552000'
# Sat, 19 Dec 2026 02:12:16 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:c32512a5c845cd5bc0952c415c85429ade9745127f1f00b84c717be4cec417ae`  
		Last Modified: Sat, 19 Dec 2026 01:16:33 GMT  
		Size: 52.0 MB (51994361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25952fffa0d405a3285ca026e7a3d9b685310d6cc62b853de21c3139d256d216`  
		Last Modified: Sat, 19 Dec 2026 02:12:27 GMT  
		Size: 216.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental-20261218` - unknown; unknown

```console
$ docker pull debian@sha256:384b56e985060c389c709ee970b6b705718376f0c24c76e2c9377c1514c0f110
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3350162 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f2b86e10bfab83ee94a55053029c5168782882aff36ce7c738b4d8e473a9916`

```dockerfile
```

-	Layers:
	-	`sha256:438ab914952a4a21b43963580662d0219bd704c975ace6ef56bc85298f0be826`  
		Last Modified: Sat, 19 Dec 2026 02:12:27 GMT  
		Size: 3.3 MB (3344061 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1f301ca968973d421b388d96b3232b654bc607a322afedfacbceec8c3344259f`  
		Last Modified: Sat, 19 Dec 2026 02:12:27 GMT  
		Size: 6.1 KB (6101 bytes)  
		MIME: application/vnd.in-toto+json
