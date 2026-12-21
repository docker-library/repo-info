## `debian:rc-buggy`

```console
$ docker pull debian@sha256:0753424f4df814f26d8d21b443d9299ff6c8607877b13f8676d8b334b50819bd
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
$ docker pull debian@sha256:5ded674012415dd60f7a765bd23828eb4a93e18912e7b29d6f57d484a214908c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.8 MB (48810334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cba9273ea64b55a63b9ab0d1101a18f21def2dd20e4eba4070d319a915b9997`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:13:04 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:642d476496107101bda6442502806f1c2144664d095e239a31b1b004dae83a87`  
		Last Modified: Sat, 19 Dec 2026 01:15:18 GMT  
		Size: 48.8 MB (48810108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f05bf5ea64a43a5e2fdd5c3b309bc75a61195ef9bf71ac251e65f101bb1e1779`  
		Last Modified: Sat, 19 Dec 2026 02:13:10 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:a0cb58a7452d30d5f2b9ffc970c9d3dcf43f95f73b279f62aefc2babb005e549
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3352043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d80c5471f1a9662017e7bdb298c2fc14e378367be7682b07d8a5fa0fb574a55c`

```dockerfile
```

-	Layers:
	-	`sha256:7c9651f056ecc11ae95437ee589e82941dd2bc84267f471705601a1786c69982`  
		Last Modified: Sat, 19 Dec 2026 02:13:10 GMT  
		Size: 3.3 MB (3345923 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7be2da7e47cffd0155b51d9c6f91de5ba542f8fe7f69bce4ce205c551d5f0d7c`  
		Last Modified: Sat, 19 Dec 2026 02:13:10 GMT  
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
$ docker pull debian@sha256:241adaa1929bfa309fb5d4206cd359c577687c62e990869cc31872b0a641aa17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.2 MB (54160555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9de5c286f747e3c81667c903d71c213c890cf213f8d60aeed53f1c356ea7d3b5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:13:22 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88f4b05f02369034e1a73d16fabc9ebd18057c41f4cee565111122599b710ff0`  
		Last Modified: Sat, 19 Dec 2026 02:13:28 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:fb5823e3f403062c1d4bf59ed8e29e0f072346a146a8511103fdd47230c44f75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3345678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d021cd38e4ce6550bce22b47673819fb96ecfbad03cb14f908ff6d009e544200`

```dockerfile
```

-	Layers:
	-	`sha256:5d34bdbde00cdeca8a389c9a4817daccf2f0739aed48c0a5130b6a1ef76691b9`  
		Last Modified: Sat, 19 Dec 2026 02:13:28 GMT  
		Size: 3.3 MB (3339644 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fd5666d18f66f8327bba8c297078b8ebb250cadc35355778d0072ddad3a6e2f`  
		Last Modified: Sat, 19 Dec 2026 02:13:28 GMT  
		Size: 6.0 KB (6034 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; ppc64le

```console
$ docker pull debian@sha256:79f5fe727e21c558b063eb51bb229189a00ee28978d6059a9c3c189d788fbd8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.7 MB (57698652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d214de24ea78c51a6ac8525b248cc976e1285d1940e78b2f319e00809478858b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:12:48 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:1b60dd4ffbf02490e5caf77d9dd532d481414a1ba7cda55c5fe232a8d7e918ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:52 GMT  
		Size: 57.7 MB (57698426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:167fcf22795150cc84da847ae523627ffa20ceff7107da9b1e3b73de6befdc59`  
		Last Modified: Sat, 19 Dec 2026 02:13:00 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:0a67c2f6337eae9b9ae6d6af71c046465918cd2a7461991a3f8a265da51afe38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3354462 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65f3cf96721acf8556e993b2d39da9f354d0580b6083e0573d5abfd73494608e`

```dockerfile
```

-	Layers:
	-	`sha256:83febe2d929258f6d5cc44fc5afe97676afd2bbb44eb2d7f42ad5e1a517b6551`  
		Last Modified: Sat, 19 Dec 2026 02:13:00 GMT  
		Size: 3.3 MB (3348374 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad0143f90f2e36493be4be674a2139487aa1912c4a1dded813c34a2679ddbbc`  
		Last Modified: Sat, 19 Dec 2026 02:12:59 GMT  
		Size: 6.1 KB (6088 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; riscv64

```console
$ docker pull debian@sha256:53c580d6fdeb51213a60d1715f3649b2a7242ce752c65cb7d5bab50a8adf7a24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50217558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1958c03c4e5ec67bd9edea712081d0578e1478a27e51e5cd7ee240c07f4ce14a`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'sid' '@1797552000'
# Mon, 21 Dec 2026 11:54:11 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:bc083f7ebd614d31ad3afcd8685e1698ffe7af77654428c0a33a920d1316c249`  
		Last Modified: Sun, 20 Dec 2026 18:54:30 GMT  
		Size: 50.2 MB (50217329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9635a7a0f66e1720df4f803f9bc9f1bb5a744f0c3fc2cda0982b479fce31cf27`  
		Last Modified: Mon, 21 Dec 2026 11:55:08 GMT  
		Size: 229.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:8c806f382f232fffa1c07207d09560aecffe5c1754d692ed17986ec9f8f512e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3341682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52092b0e6ba12dcd0285a2961816677168546642646911f44183602220c39a74`

```dockerfile
```

-	Layers:
	-	`sha256:d100707f0aaf89549e2c39db760ac9ce59e94f9a0e4f310489f3256fd8eedf8a`  
		Last Modified: Mon, 21 Dec 2026 11:55:09 GMT  
		Size: 3.3 MB (3335594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be4a697f4ae29e86f00a1df35cc005d5ca157e9e95fec0fac8542f2b18ab5256`  
		Last Modified: Mon, 21 Dec 2026 11:55:08 GMT  
		Size: 6.1 KB (6088 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:rc-buggy` - linux; s390x

```console
$ docker pull debian@sha256:d597a279e2a84b0199bf7be47b25a04c7465ca2570f61e51424d1a5bdada160a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (51994591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59d1fbda5c891b2ff241649e218bdc4e8cdf191e79baf1d5335cd36f55fe2ffd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:12:18 GMT
RUN echo 'deb http://deb.debian.org/debian rc-buggy main' > /etc/apt/sources.list.d/experimental.list # buildkit
```

-	Layers:
	-	`sha256:691f32aa7306594d93ec2d5a7839ab2ffea01f06a825a78e3631e47188540d1d`  
		Last Modified: Sat, 19 Dec 2026 01:15:34 GMT  
		Size: 52.0 MB (51994365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b474a843c709942e605d7774cbcf7283164efde8bdb55fd72fcd5b31f4e1c7f9`  
		Last Modified: Sat, 19 Dec 2026 02:12:28 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:rc-buggy` - unknown; unknown

```console
$ docker pull debian@sha256:2c126b87790727c2ca338126eacc67bec25b54f0a5ea05f7d3b8e6644e49c7bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3350101 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec67fccfa9c7e8d95e108e60f12727b8059bf1990607453f1873371baefa2be0`

```dockerfile
```

-	Layers:
	-	`sha256:602633979c7c7cc24432d83f20923d7512a04b63e88b600fb990212171280da1`  
		Last Modified: Sat, 19 Dec 2026 02:12:28 GMT  
		Size: 3.3 MB (3344045 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b0128d63d272bada00b415280899fdf46a70f518d5a6135b34fdf19c734618f`  
		Last Modified: Sat, 19 Dec 2026 02:12:28 GMT  
		Size: 6.1 KB (6056 bytes)  
		MIME: application/vnd.in-toto+json
