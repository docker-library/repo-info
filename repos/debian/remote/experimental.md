## `debian:experimental`

```console
$ docker pull debian@sha256:87eca658a7b6885ff311586b9c08c6ab74a670c06cd78d78a177012a34c886a5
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

### `debian:experimental` - linux; amd64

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

### `debian:experimental` - unknown; unknown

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

### `debian:experimental` - linux; arm variant v7

```console
$ docker pull debian@sha256:8ec671503446eb0f0d25315f31b9ff3a7976476dd538868611edfa97c15d59ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **46.9 MB (46858274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b265dfe5b74280fe15c721bffe363787b9644881c1a12832143feb04b2472703`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'unstable' '@1795392000'
# Tue, 24 Nov 2026 04:13:53 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:f459cfa9a19c4023ccb0fdb0b4bd0232420b438bbd61425b5f7e6f7c2645100e`  
		Last Modified: Tue, 24 Nov 2026 03:40:51 GMT  
		Size: 46.9 MB (46858054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e883e05d227f4b88dd36ed2b7fa1a4077fe081a84d1957f750cd37776c65c558`  
		Last Modified: Tue, 24 Nov 2026 04:14:00 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental` - unknown; unknown

```console
$ docker pull debian@sha256:5f5120137eaf945ce2e067865f1ff43f965f7900ef4d8d261a43b8048d9585a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3204244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbcacd1e16c214a83b9ab70f8d15423b90ba851812a32c83ac66083ce524090b`

```dockerfile
```

-	Layers:
	-	`sha256:56dbbfdc54509f270106b03309405fafbcec7e2ea53213920bdc0955e1631845`  
		Last Modified: Tue, 24 Nov 2026 04:14:00 GMT  
		Size: 3.2 MB (3198079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44df1c435cd8e05d0bb8961536644c98d52dc0bb3b6ea6897bcb74f4c86807cb`  
		Last Modified: Tue, 24 Nov 2026 04:14:00 GMT  
		Size: 6.2 KB (6165 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental` - linux; arm64 variant v8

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

### `debian:experimental` - unknown; unknown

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

### `debian:experimental` - linux; 386

```console
$ docker pull debian@sha256:02b03f6319364f48e134cc89c6d4fc2cd1b9e1609506a343f67b45eb68dffb8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (52015238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f845bc9cd7d8f9fe7669cb294aa9fa858aab8d22ea97ab96d1294f08667504e4`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'unstable' '@1795392000'
# Tue, 24 Nov 2026 04:13:02 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:59e7702f0ac4f476c54781d5465f15e05b19ce99421dc4c7464541f4114f8314`  
		Last Modified: Tue, 24 Nov 2026 03:40:34 GMT  
		Size: 52.0 MB (52015018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f595fc1364d33c9841163c3f2252c14839f4cd70cb026336b4b46fd2a150dedc`  
		Last Modified: Tue, 24 Nov 2026 04:13:08 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental` - unknown; unknown

```console
$ docker pull debian@sha256:5f0d6916e890b77d2a6f688b345dab364141023626a7e5ab48be10064e6dca94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3199641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be0eb942ac72fbfaf546059d83e7c029c093a0979094c675e61bc86c588cacd9`

```dockerfile
```

-	Layers:
	-	`sha256:335b457018f0a885a6508c764e49a36fa0abd2289d347a32ab20e972e321e22e`  
		Last Modified: Tue, 24 Nov 2026 04:13:09 GMT  
		Size: 3.2 MB (3193562 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c07f10f2bab91f644c29a9aed0346b0635751f27f3f9ed3228c3a81049e77de3`  
		Last Modified: Tue, 24 Nov 2026 04:13:09 GMT  
		Size: 6.1 KB (6079 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental` - linux; ppc64le

```console
$ docker pull debian@sha256:0e0e35409bfefb80b11d03fb9c85ec4e02de2e1b560509521b6d450e8b3d52f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55543432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:038326d8575168454e6fee901d05ff9d52586f72e9a75081b04818d8d11c21c5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'unstable' '@1795392000'
# Tue, 24 Nov 2026 04:14:20 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:bc1330b757c6f9c7ea86f843d03ca1dabf65032d269722a6bf9fbe4d156a612e`  
		Last Modified: Tue, 24 Nov 2026 03:43:12 GMT  
		Size: 55.5 MB (55543211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4765376fdc0e023cc1d16557f7fa23acedb8659ab9f8e62fa4aa73692ca4e154`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental` - unknown; unknown

```console
$ docker pull debian@sha256:7ea31572bda458a60a227d0dd3cb16c9e25f6e62f2fbf768cf519dae43226b91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3206481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64b024e6a60ceba747c2211e5a5811b199ff55733844d54770f3ce5864f607b8`

```dockerfile
```

-	Layers:
	-	`sha256:c8cee700e6c7a485462833a40aca7afee9bbd4526b4a2dd95d9ec6ddc1d6afe2`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 3.2 MB (3200348 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87a87e464263567c4e96848617fb6ad59583add60432d2f2c12a8123eae8d3cf`  
		Last Modified: Tue, 24 Nov 2026 04:14:37 GMT  
		Size: 6.1 KB (6133 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental` - linux; riscv64

```console
$ docker pull debian@sha256:483e9673fe54f9f516a2d3fb2b916ca58c69c09eaa2d555c3d56847f0a32c7c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.2 MB (48208721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6035b863a187470bc791d2e654bf0e9a59680c0cfe4bc98118d066c037811126`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'unstable' '@1795392000'
# Tue, 24 Nov 2026 23:32:27 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:cbd807ed4cc3ea662d21eb438dd9620f2fb5be0616ccad271400bffe9710e46d`  
		Last Modified: Tue, 24 Nov 2026 03:59:19 GMT  
		Size: 48.2 MB (48208500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1d50e072dadb851179cf19fba2a5d67ba1503a6bb7a35128ab75c528dd34874`  
		Last Modified: Tue, 24 Nov 2026 23:33:23 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental` - unknown; unknown

```console
$ docker pull debian@sha256:c8f8247ea18589c703a28f4aaa37ae0d040c4aa49750329c67f67a5da63e9af9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3195808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c006ddc7a0fcfb1e6e7741d7ecc7201b2f4c86bab3f5d93b223221a75e65b92b`

```dockerfile
```

-	Layers:
	-	`sha256:c7f6529c020ed800e5b3eeb6ab808b1eb7451b16c2194beef1cf480e3ab5f9ec`  
		Last Modified: Tue, 24 Nov 2026 23:33:23 GMT  
		Size: 3.2 MB (3189675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7779324d44428fdaac13e734ddd54e9241c9310d6ab73a674352a3e4a5a2f227`  
		Last Modified: Tue, 24 Nov 2026 23:33:23 GMT  
		Size: 6.1 KB (6133 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:experimental` - linux; s390x

```console
$ docker pull debian@sha256:d8c7444f8a7402f95ca4077d651524df8361dc95b02aa1f8c8dd0a1ed8120ef0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (49961560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea00f0b52df858eb996e50de096f282d5c1fdf73608bcfa1f23f7b044a9a4bf5`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'unstable' '@1795392000'
# Tue, 24 Nov 2026 04:12:18 GMT
RUN echo 'deb http://deb.debian.org/debian experimental main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:8eacc32012345d96a3c9d87943b71f3fd1dbe92bb659a98f6dedc01b8c6c664f`  
		Last Modified: Tue, 24 Nov 2026 03:40:02 GMT  
		Size: 50.0 MB (49961336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4de9787d614d5fd310f366c3faba850342e0ed6a3d5607ee6a4071a8a5f4674`  
		Last Modified: Tue, 24 Nov 2026 04:12:27 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:experimental` - unknown; unknown

```console
$ docker pull debian@sha256:136ab1d78d51cc52b820ce629f3bcb514ac36b3534fb3c68ab22c5bd3096d1a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3204794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:681a3200e53d8898a0f782547d4d1995855e08e4e003fa81ed64d23fba159a12`

```dockerfile
```

-	Layers:
	-	`sha256:f8ecde194281cda20cba62492f90cbb9a201d9cefc847e8e8a77e4890e3efdd8`  
		Last Modified: Tue, 24 Nov 2026 04:12:27 GMT  
		Size: 3.2 MB (3198693 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87c4c0f09a7bd8031d860614f7bb869c0476e062d9617ef49640e60180f8be7c`  
		Last Modified: Tue, 24 Nov 2026 04:12:27 GMT  
		Size: 6.1 KB (6101 bytes)  
		MIME: application/vnd.in-toto+json
