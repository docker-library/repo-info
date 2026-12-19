## `debian:forky-backports`

```console
$ docker pull debian@sha256:fb49a590ba95ffd6c4be27ff850f408c0ec05cd37ece6eb688de78a395847681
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

### `debian:forky-backports` - linux; amd64

```console
$ docker pull debian@sha256:8b331415ac219aaa497da61cb9c6eef5004bd45f64fcc11909e42c60586842e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51092112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:153fb54b6a082cbcc251f5ebb2ff6c397b3f3a01018f10124bad093bf42ae596`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:12:47 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6c4489d55af3a9653c22a35ea5f59b02ec9b75e80940fbc84af5ec46386b6ed`  
		Last Modified: Sat, 19 Dec 2026 02:12:53 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:da4b044d896753dac243b35939ed063eb6c33a7622e369a645d1564e6a524b5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3212389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2e01980a23f52968c88f041c3259ce4b7a9313b2bbfc6705d6a49dbeb3e19d9`

```dockerfile
```

-	Layers:
	-	`sha256:5464df97aac1b40d5b1283258b0fdfa10d603e5931fe28f2cc753d041b894c9d`  
		Last Modified: Sat, 19 Dec 2026 02:12:54 GMT  
		Size: 3.2 MB (3206611 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e811c7cc4b377567b29950e380ac45abf6d9311a0ef088ecd5a6cba03733758d`  
		Last Modified: Sat, 19 Dec 2026 02:12:53 GMT  
		Size: 5.8 KB (5778 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:922304274327d013e4676ca8d3bd645774c1f1d9d7a6bff9c1022122377099ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.0 MB (46976524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a831fe7d0696e37b855bd5a0522fb22c9501cd8e6e97ddeb2174de7a22031e8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:13:10 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7d24d6f4fd86115e4da03ff5e2aef7a7158cd2dbb54e98e35564576e83b70fa9`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 47.0 MB (46976302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:107c520bc08a1a7481e186618f4b12795f17475bc43c9121f4d73a5b3f766980`  
		Last Modified: Sat, 19 Dec 2026 02:13:16 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:3298653b1abf9c5a785fe90d3459588d035fb8a8d1a5e2c7e554c4d3104e026d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3214017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5f8419a609315df99942f1faa7821873a168bd86b5c4fc011bc30889d7645e6`

```dockerfile
```

-	Layers:
	-	`sha256:5300b37d75fd3012e5f50c70675ba4e0e7b67fe773b01818bdc85fc14b6701e0`  
		Last Modified: Sat, 19 Dec 2026 02:13:16 GMT  
		Size: 3.2 MB (3208183 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b29ed994c41f97479c89b6dba01fdf69aa5e1e3e2240ed0fbac43200c3cd1008`  
		Last Modified: Sat, 19 Dec 2026 02:13:16 GMT  
		Size: 5.8 KB (5834 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:aafa72e4c2bd99a0357033747470b9ece3aec0dc24480fa01cedb1d20c20c249
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50183834 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e065386eadb0b690bbad8b31eec62da1bc727783b3c13b65cafabfb1aef704ab`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:12:39 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0a9785584df9482ef17ebfff0ef9ba7f5a980ae6ebd9ed118458d5a3427b43c`  
		Last Modified: Sat, 19 Dec 2026 02:12:46 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:66ee153621628198eb30576ffde3f27cc2fcbd536667d01b6bf65eec3f49aa35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3215412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5d5855dd6cf70b7e28404276b15b27d9200ce978e56c45097e5aab921871a34`

```dockerfile
```

-	Layers:
	-	`sha256:1162554ff375c54ede17bacddf7321f1b97d0a1c3f2ad82bc7822dbddee03036`  
		Last Modified: Sat, 19 Dec 2026 02:12:47 GMT  
		Size: 3.2 MB (3209566 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14c88682efce98196c81e9b8c55616c35110a207c0c574d47294c7fe4b467a51`  
		Last Modified: Sat, 19 Dec 2026 02:12:46 GMT  
		Size: 5.8 KB (5846 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; 386

```console
$ docker pull debian@sha256:6e7b3e802cb6b0cf5d656a23f56dcb0996511636febc655485c7a6fb94f0292d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.1 MB (52147778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8212732005af186c140961cc8ee02638cf43cf8a98061aee76dd463ecff51b0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:13:01 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d937733e7f4e08643b0f1fbe5924f7bf24d7f945243b4e17af789a21f2c5f10`  
		Last Modified: Sat, 19 Dec 2026 02:13:07 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:06e64a9b5f260a71ef1d4ae9adf7ad4f777d59b44bc16d991b6e1c03d28797a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3209365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98b1df0b606264717ce4bca7689489aabf5c3322a5ea0651e9dbe467271c5098`

```dockerfile
```

-	Layers:
	-	`sha256:6ec2389a2d222fcbcb4ae85c6d1c3cdf7a4090c159ad55a35ac602c166746d46`  
		Last Modified: Sat, 19 Dec 2026 02:13:08 GMT  
		Size: 3.2 MB (3203604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:818e631678dda8cab187c9c5be85eea16f9617434dc0bdb5a10b8193449d6a4e`  
		Last Modified: Sat, 19 Dec 2026 02:13:07 GMT  
		Size: 5.8 KB (5761 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:6ff4f1d4d62348a7bdd49a98257fefa69b2f5b49ce27cea71a637b212661dea2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.7 MB (55659932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d19c856303d458251a5d2ac35c289889b34e8a735436e3bda2f96344e8df1012`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:11:22 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:e5183be5e72b19e5d43747f5975a0258dccac0d98ca02e1a7d1f93f0106f8061`  
		Last Modified: Sat, 19 Dec 2026 01:15:53 GMT  
		Size: 55.7 MB (55659708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919862eb2ce37d4a8136441119963150de02df34a2013991648188afb908c523`  
		Last Modified: Sat, 19 Dec 2026 02:11:34 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:459a0fdc227beb189fce95b6ecfa065b4029461700ed39bdd75a6f1c75a111a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3216408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c7bff9b11261809f0c86a2ee838e7b8afae215cca22950394afeb1e13715bf7`

```dockerfile
```

-	Layers:
	-	`sha256:2f307c08aca7f7eb51b1cf67ba4555521cf5852c171aebef9f27cfd4143fbc6b`  
		Last Modified: Sat, 19 Dec 2026 02:11:35 GMT  
		Size: 3.2 MB (3210604 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3bbea6c6a3531990ebbd407d0e354f3ddcbc08ee8fa0e38d2c95d0256bf95fdf`  
		Last Modified: Sat, 19 Dec 2026 02:11:34 GMT  
		Size: 5.8 KB (5804 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; riscv64

```console
$ docker pull debian@sha256:0463ddb97c51d5503bc5ca045e42f50ea38e1d70dbb4655b3c660f43aa8e7750
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.1 MB (48100770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae17500e4a7bd4fa7ff0a5334fee24cf78672fb8b2fa23a39627e1a1785fe348`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1795392000'
# Wed, 25 Nov 2026 17:22:02 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:9ae642270aa4f1e1f8d23fee33eeb561a6e80628179606cfd2f855c39e24bc7d`  
		Last Modified: Tue, 24 Nov 2026 03:41:07 GMT  
		Size: 48.1 MB (48100548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab39ac77e329970bc8042d456afb8b534893b3b63bd630ac93976d731166e5ed`  
		Last Modified: Wed, 25 Nov 2026 17:23:14 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:8c23c3232a5356b3aac2d918d81c4d4351fbfc4a1d1a7b8d73d9808b9342c8b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3190119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56ca01c1b3dda4d6be9431de39ccd06e1539c6abbea12822d9dccef04fb607d6`

```dockerfile
```

-	Layers:
	-	`sha256:a09ba2fe6e06be1c655d7072e942052c92cf18a6b68c1f41f5c9160530a71fb3`  
		Last Modified: Wed, 25 Nov 2026 17:23:15 GMT  
		Size: 3.2 MB (3184315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fc245f8c0ff94d13e30420d4f44a6e6de24deae2a53d695d019506033081f99`  
		Last Modified: Wed, 25 Nov 2026 17:23:14 GMT  
		Size: 5.8 KB (5804 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:forky-backports` - linux; s390x

```console
$ docker pull debian@sha256:be2f9e99fb2fd5abd294ada5859ae30b7e0afa4cc70b10a7a5f367d9bc6194c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50095075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3745017dfaedcfb2703d66f393cfa065a01709a38bc9c83043fb8d54909e777e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:11:43 GMT
RUN echo 'deb http://deb.debian.org/debian forky-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:29658e6e5dc61d7d5fb7280362ce86133b2d0a1edfd621630ec249e73eb53c35`  
		Last Modified: Sat, 19 Dec 2026 01:15:30 GMT  
		Size: 50.1 MB (50094852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7687cea7fec022cf5ea54441c80240529e9008e4b9b606f3f8bec6aa75d155b`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:forky-backports` - unknown; unknown

```console
$ docker pull debian@sha256:f1a10c1bb9f27f6f755229554dfc724efb841e89d7e84c1a817860c7d77376fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3213769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8cd6d3cf742d8851f5da86d4cbfa4378bf25c3b31d1d8c762d8213154b91bc6`

```dockerfile
```

-	Layers:
	-	`sha256:8757ca1ec4a3fb544a5824f86b7697beb5cd49d010b89fc0f9d4c7adb51dd3e3`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 3.2 MB (3207992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b8f98f54230b901340d007c506441d5ee8395c386b051c488d64044c56c5659f`  
		Last Modified: Sat, 19 Dec 2026 02:11:56 GMT  
		Size: 5.8 KB (5777 bytes)  
		MIME: application/vnd.in-toto+json
