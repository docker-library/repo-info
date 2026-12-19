## `debian:oldstable-backports`

```console
$ docker pull debian@sha256:3d8fba8701ca471e23e0ff2f7f15bd9969fddeb0933f910b623fa640dcc65211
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
$ docker pull debian@sha256:7e79b59e71d8e23e595497fa395e90406378a4fa88bcc0a5c0e93ae2d106f98e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44241867 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d03574bb939ce15917b456b3c1154e67527d4dc5ce540358b4025dcb7a11185e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'oldstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:25 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:2a1adf0ab7a5e282d9bb6553036726112682443841e00f1dd3c8799351fcc45a`  
		Last Modified: Sat, 19 Dec 2026 01:15:26 GMT  
		Size: 44.2 MB (44241642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0e60623c8cf1fc5f34cbac8bb4fe283d48ee2ed5a543a0e04299e68a7364575`  
		Last Modified: Sat, 19 Dec 2026 02:13:31 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:9a0752fd7c4cdb3477b792fc932659ac19bef9c04651c53fc43143e88c370afd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3752025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47f9d693d50bcd814ef9d7073c72b1a8497434d8e6f96ee7e9489b23d495b3a3`

```dockerfile
```

-	Layers:
	-	`sha256:86c3b379bf2e7e9a39a362e1b4fb0d2182ebb0b090b959bc9a6b7bf777c8b0c3`  
		Last Modified: Sat, 19 Dec 2026 02:13:31 GMT  
		Size: 3.7 MB (3746159 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1101737acaceadd4f7a9dcb9a98ea27c5fd39a4c5827890f10f86b7c8b8f4305`  
		Last Modified: Sat, 19 Dec 2026 02:13:31 GMT  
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
$ docker pull debian@sha256:bea15831d19a844e7c2f84e7aa31a4e8d077dace54a005cbf48d15a208476454
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49515967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a65bb4fad746df123f9e633e912457fe9c643b83aeaaa61735d41bc0f0e07a2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'oldstable' '@1797552000'
# Sat, 19 Dec 2026 02:13:15 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:2eaf2b908f32a7ca71230176dcc7586f04bc87838f2a122c8d9c9beb61807939`  
		Last Modified: Sat, 19 Dec 2026 01:16:51 GMT  
		Size: 49.5 MB (49515742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0124ed83c1ba586791077e76a7cf9a2adb9b7e851ca1e7ade6344e5e90ce4ae`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:21c325184727856de2fc19ed311e297a5c3ecd55d98885a619a15d3b161d1e2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3746883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4560c0590212299e5723c3e82cb60e285a4371ba902c520184e95ff6cf1217ea`

```dockerfile
```

-	Layers:
	-	`sha256:78cd9abb536a0b4ae2e95d4aa86b050a39e385d3519358d862dce43169c3f1d8`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 3.7 MB (3741090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dac57db56a6bfabadd26955c09e6c5ca80399f4a6601e670ac0183bce07f64e9`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 5.8 KB (5793 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:oldstable-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:415a416a5d557919d05c0924ce50a664aada375581bb61514bdf0dfbdf088f52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52367024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55ca101b988b9f63715c18ee7f6de648e0bb800a3c626a6063e9cbfc90443367`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'oldstable' '@1797552000'
# Sat, 19 Dec 2026 02:11:48 GMT
RUN echo 'deb http://deb.debian.org/debian oldstable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:3f459ed80aba3d2c7f7d599843d9483933666babd91c1df55db599f27d739d2d`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 52.4 MB (52366799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d470fcf550557ce0272bd543f4912ebf0152b6c443990a5328ed819706ac576`  
		Last Modified: Sat, 19 Dec 2026 02:12:00 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:oldstable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:ae60d4d7d2ec6a4749e48b7e01ee9388c65a84f0991fe10d81eb20da56f8d39a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3754346 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99e308db840327c60fee76fe465228b8f5217a9f969ac5001db8e9251e726101`

```dockerfile
```

-	Layers:
	-	`sha256:56e3f6dc87bb3e3fd729e47ed327be6014fe4d1ea00cc856b532d89722047053`  
		Last Modified: Sat, 19 Dec 2026 02:12:00 GMT  
		Size: 3.7 MB (3748510 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae7b2629eb187833d70229d1df6ea40b42c61127dc93d6a1a91a9b662f1fcc5f`  
		Last Modified: Sat, 19 Dec 2026 02:12:00 GMT  
		Size: 5.8 KB (5836 bytes)  
		MIME: application/vnd.in-toto+json
