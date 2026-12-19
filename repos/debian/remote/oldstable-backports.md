## `debian:oldstable-backports`

```console
$ docker pull debian@sha256:a6b13067db6c61d477c1e770f533106f73f5da1b14430ed461433e90e1e28998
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

### `debian:oldstable-backports` - linux; amd64

```console
$ docker pull debian@sha256:2a917d809d1fa1cf29b6fcef9a74cc807061df7729a52ce92da0a91a19906c1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.5 MB (48534003 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:373d47828d4c965ee37d7a9419c22a199426bc29e7ebaf750b0100e915aff729`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'oldstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:13 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:95b55db3456cd2a3401c48b00e1f94583d3aa54c156c6b2888c9d5ac6a23451b`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 48.5 MB (48533779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff559fe400f150de541c2014598314e84ca81818374ec938918df810128edbbe`  
		Last Modified: Sat, 19 Dec 2026 02:13:20 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:8390cce8d7b7852887ec1a3f374eee0a9c67849810a47be9d65a84fcc4ff530d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3749790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c23b296fbee586b787b19b2d163e7ef8dafbd1ad0b49336e5d018984fa1a678c`

```dockerfile
```

-	Layers:
	-	`sha256:a3713725a90aeab2d662c7caea679967e11fb5cdbb01dd36672e13d28a4ffb56`  
		Last Modified: Sat, 19 Dec 2026 02:13:20 GMT  
		Size: 3.7 MB (3743980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:343f85adc2e69b26054676ccaa78067b7f60482f40c2e856b9bfbc36a48656a5`  
		Last Modified: Sat, 19 Dec 2026 02:13:20 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:oldstable-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:d584731353f0c13b61eeef3b0e921c83a1da41240a57a85ac9cd9354f3253bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44223433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb3084e7bd5046912ea2581c74269d7d493e79441c15ddf7d46f6f993825813d`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'oldstable' '@1795392000'
# Tue, 24 Nov 2026 04:13:28 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:28bb8af6d0004364dbb544adbbba4d2e2d9ca8fee7fe664c2091751f6d52f582`  
		Last Modified: Tue, 24 Nov 2026 03:40:38 GMT  
		Size: 44.2 MB (44223208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3190bee3f69235907523f4a44b1c2846f0efd66bdab7c1c6eb4ae9d795e72fc4`  
		Last Modified: Tue, 24 Nov 2026 04:13:34 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:a2e571aecfb803b9e21792a43a1767d9596185711f7c7a6210d1c541bef0857e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3742229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c4e906db0885bdbdedcdea4dc3afef77bcbf5d62e3aaf1fbfd8e88468b66d0b`

```dockerfile
```

-	Layers:
	-	`sha256:7f4ac4afa518f2c92441213fb7d49205011adaa495adb6f1c2c4a4e048f71089`  
		Last Modified: Tue, 24 Nov 2026 04:13:34 GMT  
		Size: 3.7 MB (3736363 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:203a7f083d7e1dbcbe85291e30996ab1e3405c78ef4cdaedc15d90db3455a80d`  
		Last Modified: Tue, 24 Nov 2026 04:13:34 GMT  
		Size: 5.9 KB (5866 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:oldstable-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:620d6ecc1c2209e9a5de0d4f491424b26086f2879c1ff1e3237271890ce9ab89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.4 MB (48431564 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ba061f0fe0a63d0b38f97ad6c326daeca0ae56e067cc811ebb72d5fd3c6142f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'oldstable' '@1797552000'
# Sat, 19 Dec 2026 02:12:46 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:066e8eeeca44ee9eacf67528e346bee58f4757a068b1f89ba72be3cee4699c66`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 48.4 MB (48431342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2abeb0c726d36ad543c1a5225814d50363bbde46054b17c215402ba45b05a147`  
		Last Modified: Sat, 19 Dec 2026 02:12:52 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:3e03e581617c1ea13e5d39f70d569e54190263f75e104114366fad75b61af095
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3750073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:baafb37e1e953433a7259d3faab555fd1a3e122e13772ac1e7489a75d6356a69`

```dockerfile
```

-	Layers:
	-	`sha256:c5b8aac2049ef619fbdfc7ed8edfcc5c782b9f1d57c988bc31c554059d0bf5af`  
		Last Modified: Sat, 19 Dec 2026 02:12:52 GMT  
		Size: 3.7 MB (3744195 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab727aaebf7149d01a3f24573aff9437dcd6bcadf2fa6bfebcf673b50b11cb0d`  
		Last Modified: Sat, 19 Dec 2026 02:12:53 GMT  
		Size: 5.9 KB (5878 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:oldstable-backports` - linux; 386

```console
$ docker pull debian@sha256:88f995d92f9611f69a7d08df648a9a59899d4dce64fb1f9e2b12910a634aa399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49515764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70f2bc66004d717693f07cc69d1a8d37d3a2f6bb57c99e280e4f3aa67efdd50a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'oldstable' '@1795392000'
# Tue, 24 Nov 2026 04:13:14 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:3cf889d7a1140c0bbb0e1f222c7cf18380ce134e60f060c1ed711f8a4d1eadb4`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 49.5 MB (49515539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6011d67519130adf7c90cc0c0262a2b2e3010053e728067ab58af898bf08481c`  
		Last Modified: Tue, 24 Nov 2026 04:13:21 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:c7be8afaae2bce4d94a766ef503f6cc3f7f665f873c3b16e3ff190e238a9c8de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3737173 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bad5235632b554a1ac7a742d8c14ae58f1bcd367a55113719f69bd57e5725f76`

```dockerfile
```

-	Layers:
	-	`sha256:7bf74aa28603e8bcbe1ef435f61d10443cfd1c7c724151d7b481947c1bd424a0`  
		Last Modified: Tue, 24 Nov 2026 04:13:21 GMT  
		Size: 3.7 MB (3731380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e1fa7e32939a93c3859ff8efcb21fcbb1acdfcf0a1fa6ec0a3bba502cf9b94a`  
		Last Modified: Tue, 24 Nov 2026 04:13:21 GMT  
		Size: 5.8 KB (5793 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:oldstable-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:3fc809eb0d33ee7077abba04abdeb4b5dcb7b036522d5c9803888ddb959894ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52368728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1cad9f728a7d393c236b74b2c7a4e13b664b34a54d4854f4a362f5266224b4c`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'oldstable' '@1795392000'
# Tue, 24 Nov 2026 04:12:27 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:e8c9b7323739eb87f7249384bd5a61a6248c866a3624265bcb964cb579b90c06`  
		Last Modified: Tue, 24 Nov 2026 03:40:35 GMT  
		Size: 52.4 MB (52368503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a38ec01efdab385e7844fec781caff64240ba914c180db692ccfcf1e4bde2885`  
		Last Modified: Tue, 24 Nov 2026 04:12:55 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:a55841a2ca2168d04ea4950abc4a483aaf3570bd31d17f9ee37017a20508c131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3744378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:152e8ce3c587a5db35f5b85f505e47f493d828f1e371b441345677d2d45febf2`

```dockerfile
```

-	Layers:
	-	`sha256:034bd51fd893c227aecc7443dafba8ce838f8fb7d0686174947f2c22ab39a454`  
		Last Modified: Tue, 24 Nov 2026 04:12:56 GMT  
		Size: 3.7 MB (3738542 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a85e0950016dfbc603dd07dee999feaf206b9f690f1f5c4f74a54d2e49901047`  
		Last Modified: Tue, 24 Nov 2026 04:12:55 GMT  
		Size: 5.8 KB (5836 bytes)  
		MIME: application/vnd.in-toto+json
