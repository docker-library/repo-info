## `debian:testing-backports`

```console
$ docker pull debian@sha256:f903868e26d53bbfd2bdb48992a26989b7553652ef5cb1f49ace2c7e20b1d4fe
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

### `debian:testing-backports` - linux; amd64

```console
$ docker pull debian@sha256:54743c276d2a75aa8ef9e5f41f158c5279e8336b967c44b9b8897d8038726ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.1 MB (51092109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65ded7e7b41816c2b64741bad28f221359b9cd9d97a6f053642d592ca7eefc7`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:55b9d059d5f22708d7c975d3968ba2b8ee6d7b556301c59032c3f7c95bd8c09b`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:561e09641be3e5487f13de8147e5e25b662cdfef4c7795582c50ac41b32ceeaa`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:75abad66dda585145c9b3251ceaaf93f3778e279edafd4e1379807a54bca6719
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3212409 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8500952db7d001a1e558615a8766944c010c4999d80eb8e139868a2e7c6b1a9`

```dockerfile
```

-	Layers:
	-	`sha256:9d783cf3631388440ea34cd46fcd73863e93728bde036c5f206ebf98a2b291ce`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 3.2 MB (3206615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:16812f305f5d148c5cb99b5af0f8baa43a930bff3eb77f59a1381949392dc3e1`  
		Last Modified: Sat, 19 Dec 2026 02:13:18 GMT  
		Size: 5.8 KB (5794 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:38eb7a136d3dbc8b8634c3bbaba4e1bca765249bc8ba6a450806475b67467cd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.0 MB (46976516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1a826181a8e25daa57962f066882cb5015f59d93e97a713e9ec8d5866ff2d28`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:14:05 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b2cdcdcd2e43628e5daa87d825abd6b5fc0754eb4a0853873258b2a25891c89f`  
		Last Modified: Sat, 19 Dec 2026 01:15:37 GMT  
		Size: 47.0 MB (46976295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8966bdb17732080a5c11b8a98949c56a5146879ac522c79ea4aedbba7f07885`  
		Last Modified: Sat, 19 Dec 2026 02:14:11 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:42b432b63aec3bcc650e86f18f111b80f4df237765541309a3e1612220ef731b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3214037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc8d272b92db98a09843a1d46194695349ecf3973adf9372c564b5f5f37f0b93`

```dockerfile
```

-	Layers:
	-	`sha256:28c6942f368a4b7376ad54fe468ae15d6eb4fdfe595a7043f81f59c2677bd01b`  
		Last Modified: Sat, 19 Dec 2026 02:14:11 GMT  
		Size: 3.2 MB (3208187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93230a079d361b5c76601aef174c12b155ddad380025395734713bd7d0851070`  
		Last Modified: Sat, 19 Dec 2026 02:14:11 GMT  
		Size: 5.8 KB (5850 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:8d06e4a6bf2166cd614b3a34721060d4e6a180225aa618da71222124cad2446d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50183826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7364f91de1a6c3dd34351d8568ce92fabd8bce90555da0d1407d13d0c022ca6b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:eccb57d130b36345664d47d9d0d5fa29118c8cc540ed128f1d263204c6595d6f`  
		Last Modified: Sat, 19 Dec 2026 01:17:36 GMT  
		Size: 50.2 MB (50183603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d732006c3199f6b60dbc95976d32e2d23e14dcc1dc0194b2b5e365a3d3bd5b99`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:5be239f5e2da92fac772ebf57b1b42bd9c93b997c3f83f7be3cb271f26cd33d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3215432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd7e5b60edc0db0b1e3102cc557ebd3ad1dbb9434ea8b99b5da4b6865d84e492`

```dockerfile
```

-	Layers:
	-	`sha256:616d4202148c30aebace95c03cfb7b7da2b7f8c55f2e4b8980717e87bb900eab`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 3.2 MB (3209570 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff7549d5199fdad765cd6dd81b75b790cfc275ec3c387c633610f4e279b183ae`  
		Last Modified: Sat, 19 Dec 2026 02:13:17 GMT  
		Size: 5.9 KB (5862 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; 386

```console
$ docker pull debian@sha256:ceeabf3d53306ddf80ff16485644bd34bee0a5e55a8a1ea5a6785074e62e89ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.1 MB (52147774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a160ffd9d3c101ebeedf456c017f999374d0f7dee3396a58db79efa867531f03`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:13:26 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:93db5e7044b3c90d224b6d91792a94dc8b846f8da1cc43c1632c96998dbaa1d6`  
		Last Modified: Sat, 19 Dec 2026 01:16:36 GMT  
		Size: 52.1 MB (52147553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2fff8246bf814690a0bd6980e953fc1b411ca05a6f99d7f192f3a880586b419`  
		Last Modified: Sat, 19 Dec 2026 02:13:32 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:4c4d52fecc226e85e3ecacfe823d9704cdaa22494f2c4eefbc346c49059a566b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3209385 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c448f661a86167457488f6db7d0fc561c308fcfb52763fd1ea2c9761ebf5359`

```dockerfile
```

-	Layers:
	-	`sha256:7cada7a02bccf0e1d3217f69f0dc6b95bf8c65c485f6d49b002180f00d49c082`  
		Last Modified: Sat, 19 Dec 2026 02:13:33 GMT  
		Size: 3.2 MB (3203608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8d5e88254357ddca2b150dd1364011456152592e05a946465c15fd3d3daf891`  
		Last Modified: Sat, 19 Dec 2026 02:13:33 GMT  
		Size: 5.8 KB (5777 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:45d15c2ba5fc510433ccb6e654bc7e61fb1a5219221033b61ba3cc1a0db2734c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.7 MB (55659920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c872770a4ac015bd62a9b189f5b37f18408b72fba715741c99ee1d52c99ec07d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:12:16 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:e0eccda9cf5d840a8fd9f0df0cd2582f2cd7abc1b5a574cb95d63a4d459fa3bb`  
		Last Modified: Sat, 19 Dec 2026 01:17:55 GMT  
		Size: 55.7 MB (55659700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4999c575968cae20726f7f36abe6d0590aed4cefe4a576bc93619814c36829dc`  
		Last Modified: Sat, 19 Dec 2026 02:12:29 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:c983b01c0289adfab5021feb6b12b71c71cc968c41707683641a8838b7fcf8cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3216428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc746ff02f73b9de506d3125bafde4ee22f826747686d3b8cfb7b57d647abc06`

```dockerfile
```

-	Layers:
	-	`sha256:55f10efd7641ea5179eac2b123cd947569fbbf5852ed54b4ee1c74357f9aa1e2`  
		Last Modified: Sat, 19 Dec 2026 02:12:29 GMT  
		Size: 3.2 MB (3210608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5d7548126ea507eb3c711cdb649107998a2ac6042428a910edf8cc7ee943b3d`  
		Last Modified: Sat, 19 Dec 2026 02:12:29 GMT  
		Size: 5.8 KB (5820 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; riscv64

```console
$ docker pull debian@sha256:51cfe8c90db3e930ed1f56413c328d9859f063d5112d6652723e88605f7d0573
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.3 MB (48328476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73a77fbd6643e0e0869834d41c6ec926415fcd6de9ccf4a3feb61a4c594f6203`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'testing' '@1797552000'
# Mon, 21 Dec 2026 11:48:45 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:a2325e51e62128192bbdb395de72e0c9b20df67c37b95bceed1a13176b3656d4`  
		Last Modified: Sun, 20 Dec 2026 19:01:57 GMT  
		Size: 48.3 MB (48328252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2ca028d6a81bd9a4a39c50b7f5e0e084fbc914e42e4611a4676e29bde3995b`  
		Last Modified: Mon, 21 Dec 2026 11:49:41 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:648ec9eb5b11f8a13b690ac74ce43a4dfe731cb0fe2dcc6d600ab4803960baa6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3205223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcd0709d492e7f98fc18b1970897d6388f46e6fef00898a9b7f3017c5ccc13e2`

```dockerfile
```

-	Layers:
	-	`sha256:eb45f4c98fbd4a928a4bbb6fd9271e8195ed2aeb136014ce41f8befc72d7251a`  
		Last Modified: Mon, 21 Dec 2026 11:49:42 GMT  
		Size: 3.2 MB (3199403 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:75d6a65f2a2acd8ed0496528856198ba00f2cb5c4cbf3ace0e4bb19b5f1ec712`  
		Last Modified: Mon, 21 Dec 2026 11:49:41 GMT  
		Size: 5.8 KB (5820 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:testing-backports` - linux; s390x

```console
$ docker pull debian@sha256:4c1e3be96312164e2306179b4494c5c83791a5d57a538b63c2a54392ef4df1e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50095065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e746ff47cee7028d6b2611bd24904c3f7acc8ef12e7d63186326501d5bc3738c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'testing' '@1797552000'
# Sat, 19 Dec 2026 02:11:47 GMT
RUN echo 'deb http://deb.debian.org/debian testing-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:747d5be95c340f8241b2c9adbe41abf54cf359c6bf644847527f7f33c80f5205`  
		Last Modified: Sat, 19 Dec 2026 01:16:03 GMT  
		Size: 50.1 MB (50094844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60b45bdf8dec4d6d27a9034c90890731e1cca46d437428fc9ebfe2693b2e7d9f`  
		Last Modified: Sat, 19 Dec 2026 02:11:58 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:testing-backports` - unknown; unknown

```console
$ docker pull debian@sha256:bf6e85291a4f7d0cbfe10b92f75ae76d74c57ab6f1146290677700cd029587c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3213790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56b67b19ff376f5f308dc5ef97c0ca3710d48b8468a588c20b4062bece1f2ab1`

```dockerfile
```

-	Layers:
	-	`sha256:38828fdb7fe0a8f9ea2018e94d1194c398b1bbf4e517ad4d77ed9c0f50b9ccfa`  
		Last Modified: Sat, 19 Dec 2026 02:11:58 GMT  
		Size: 3.2 MB (3207996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a5ef32682f46cbe7bb8ac02f851220bca3ec9675bf1a29f8bc615bbb9fdae5f8`  
		Last Modified: Sat, 19 Dec 2026 02:11:58 GMT  
		Size: 5.8 KB (5794 bytes)  
		MIME: application/vnd.in-toto+json
