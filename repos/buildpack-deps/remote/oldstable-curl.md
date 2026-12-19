## `buildpack-deps:oldstable-curl`

```console
$ docker pull buildpack-deps@sha256:a2ef286d5f96854b812dacb7a044fa0f7c773bc03d1a490d436d3d4faa3bb4d5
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

### `buildpack-deps:oldstable-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:b1d39bf198981718c83dfda02769a2c6797a98179373bf66f1483602551ae201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.4 MB (72407090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dda491f6580ee4fbf261588b17f350aba98bf2b8870933f648659d8b3bb34540`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:116943a27930e6844504998f90120e9d6916a8f02027e779fe5a36870dbefa11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4551584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b62b52d07884f8b02934e6ebdee965de5a081c5e88353c1fa3f64f961c808f76`

```dockerfile
```

-	Layers:
	-	`sha256:8ddbb1882ba9d8ce38c7e93a529005264f2047d775403ab8b25be2d55ad9024d`  
		Last Modified: Sat, 19 Dec 2026 02:40:50 GMT  
		Size: 4.5 MB (4544767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6b8fe975e8b214b8218eaf4bfc55250746891383acff7beb12cf286e25a7056`  
		Last Modified: Sat, 19 Dec 2026 02:40:50 GMT  
		Size: 6.8 KB (6817 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:e931285eea3bd09ba8bf56b61ecc681d28efc7155668f39692c6153a308603aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.0 MB (65992648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bcc9d725856fcf5335858c079a398a3a59e9b93d83fe9e3cf9ea9479746e39a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:4fe65fb61c022a086ae1667b517b7c65bee4e6c796df36b493791ee593694bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4526023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45bb94586c0a3d941b399d90afa0cb2ce7e560de6667527e691f6684a9a48fbb`

```dockerfile
```

-	Layers:
	-	`sha256:90d75f8205cf32abfc776b19588d6e1534e458d551c67efd5414883a185be18e`  
		Last Modified: Tue, 24 Nov 2026 05:16:05 GMT  
		Size: 4.5 MB (4519142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c6160215e24386c51ce9dfff8d37f4e4ee1a6a7a7c7e554be9e9386f7a2ebe0`  
		Last Modified: Tue, 24 Nov 2026 05:16:05 GMT  
		Size: 6.9 KB (6881 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:15b95314ea2bd14799b1b99c4141702a07c2ef0dbdf0d6ae1f7d7cbaf2383e23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.9 MB (71871760 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25b80f229e00c58472bc8f177f00cd4dd8271c3fbd02d186b87282dbe5fcb012`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b17f4a755e62012305800a3fedc58c555284ddcd5fd1e35ff0b16ae541b83829
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4551925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9400f60bab051be55b7625385979eef626ca54c57e9dfcc24e18595d91d42114`

```dockerfile
```

-	Layers:
	-	`sha256:d23e05274980289f1f20b067914a10bf4dfefadde3a81182e1a3575c970d93b5`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 4.5 MB (4545028 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc7a99bc31ab805ad6148742a0c819154ab41c3e229e62b72e990e6721a65beb`  
		Last Modified: Sat, 19 Dec 2026 02:45:04 GMT  
		Size: 6.9 KB (6897 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-curl` - linux; 386

```console
$ docker pull buildpack-deps@sha256:0bb4eb240e282baf6f67e465a5ff507b20f325fbec756fd6ac041bb151842e88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.2 MB (74219320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b399a2a3d12e9b4b2668c401a00a363a3933308d161b797aee1e4f7c16adb47f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88783f32aad09b5608dad8e3ae3a279d819927fdfd70306f643bde0f0d4fee0c`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 24.7 MB (24703788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:c9e51c4a95d57bdec64801d986a2f1209692baa876c2f40c8b3ac8838db4386e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4520769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c90b5d144cfc645fde943c6ca6f57f9aec76dfe6803b3b04ef102ff49c5e4261`

```dockerfile
```

-	Layers:
	-	`sha256:dc9ffcc4bbb32ecb62310d055bf915a45caf5332211770750ddb313c4d800788`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 4.5 MB (4513974 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:777d13cfe6a95735514640c70901916160c4e85467f5cffd497953e941f303f9`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 6.8 KB (6795 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:90405ba938f05f23dd3e893f1142bce0cf5b1e539918fd4977517ce384a5c5be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.9 MB (77883684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2445c08673c1aa28ffa52f1cf8f4a120eeec710bab2c785787f6fbafb3f8772`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b7ed8c49f58d7cef751e5a8d933be1e5cbede20189d3feec192fcca8c63783a`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 25.5 MB (25515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:99be6fb02b72e3b246a29cc072ffc256e7b8bd5693b99adaee5d60fd744c0fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4528324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a461247717e01d9c78b66389b90798b79fda63d8daac8a0141bf65d6b9346a83`

```dockerfile
```

-	Layers:
	-	`sha256:7f074a52013b57d9d1d184b661d6d78473c1a41a86ce622381d2863f0b572c63`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 4.5 MB (4521475 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03655955871f0ae1ba30d8f79de5f7a956c9992214948cc1d2b8589475c500a8`  
		Last Modified: Tue, 24 Nov 2026 06:51:00 GMT  
		Size: 6.8 KB (6849 bytes)  
		MIME: application/vnd.in-toto+json
