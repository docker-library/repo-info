## `buildpack-deps:oldstable-curl`

```console
$ docker pull buildpack-deps@sha256:cd11f7acb225fde8cc209fcd43d870a61a0a77cddaa7928c7f8a849ebf1c6387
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
$ docker pull buildpack-deps@sha256:4e712571540221a8579a7421ae4a198847bdf4c15d83654792ff9f4e34494ef4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.0 MB (66011302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a80e964d4376180c1836bc37b13c73253cc851695d2638e90e4edf72c2439bcf`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:afe0a7c71a90e99a59830682fc8420ecc336838b3fa4bc711e422630e4293681
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4553937 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7998399d39bf53dd088fce743c9a70de0ea4e946bf5e72b39ccc86a58db8e6e`

```dockerfile
```

-	Layers:
	-	`sha256:2817aea49fb93a279d9cb9b34f5030a945afcf8ebf7290284b45dbc9f4bde2d8`  
		Last Modified: Sat, 19 Dec 2026 03:19:00 GMT  
		Size: 4.5 MB (4547056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a4b173ec842c78fa34443d006c0a6e8dbb8779476ae58b285479e48eee08031`  
		Last Modified: Sat, 19 Dec 2026 03:19:00 GMT  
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
$ docker pull buildpack-deps@sha256:fe555a3096426025accdbe40406b528c8c57518bef9009c18920ab5488a7d178
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.2 MB (74219721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:105a78055172556226ab19ee0184e8e98ca7193c86247b94616650b836c6cb39`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:b8d1b4070a10ac0b23561d28994c6e10006f0b6de9e9a86428df8be2446e9aeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.5 MB (4548561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecf5735086a5c5cb06a1435ddb4b03f7683a955230cdd6aee69a7c8e8011b78e`

```dockerfile
```

-	Layers:
	-	`sha256:7be91aa457189afac66c1bec1bd22bcbef720f2fa47bed767a811754ad5f1f82`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 4.5 MB (4541766 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c471c61328bbbe13e5b6c57b34f2b09332b5ea30bab4cfa5575ce788c3e477da`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 6.8 KB (6795 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:oldstable-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:60f720803e07fa2bda59116ecf20850bcd816b1c938121457f342dcb0a246c37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.9 MB (77881881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:867b7bffafbfdb55790a3b525ce7fb4ebb531e85469960e32d1150d3e0ca86bc`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d6e59720e7322a93fdc426ed7c88aeb531c55caa57fbd5b42cc982872246`  
		Last Modified: Sat, 19 Dec 2026 04:47:17 GMT  
		Size: 25.5 MB (25515085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:oldstable-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:a1a0ae00e52b107ddc570c80e89d9ade5733aff76010e84973af1f0205c5b502
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.6 MB (4556482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ac33fd50357d44b951e0156bc6b37e75ea19bb940af745dd8fb97432efdac32`

```dockerfile
```

-	Layers:
	-	`sha256:1fdb2b7c0ce13b383ac54ccced1fa0022c8ad352682148ed992aef1e91b35a6b`  
		Last Modified: Sat, 19 Dec 2026 04:47:16 GMT  
		Size: 4.5 MB (4549633 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2246cd07d8088ad83ece697fd4fbad07caf2bca3e71481eed985eae1c7d97f5`  
		Last Modified: Sat, 19 Dec 2026 04:47:16 GMT  
		Size: 6.8 KB (6849 bytes)  
		MIME: application/vnd.in-toto+json
