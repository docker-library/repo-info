## `buildpack-deps:testing-curl`

```console
$ docker pull buildpack-deps@sha256:f80d20201356f3967c6cd31063631226c0f65f5db7b4b6896b0218273800a9b1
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

### `buildpack-deps:testing-curl` - linux; amd64

```console
$ docker pull buildpack-deps@sha256:a1c8caa396f17bd9620320f81aea3a009039512c4f8ce51e05160f79a0588e31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.9 MB (79872833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c024c6e5da877acd4ac095a94bc95101ea9c07b7baa2b0d7510053e6e8eab93`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:40:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed490c30714c9931e2a8fb277da08c3f13414f7cd87b2f46b389c26d5f7b6d3f`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 28.8 MB (28780945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:908991512aa360ebf8996e91ce68378e4383a30c219088ed78c5699866c41be5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4124356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:943dc9f1d1defd585f4fea3c5bea883fdd7aa1a606a509a040789eaa026e05f0`

```dockerfile
```

-	Layers:
	-	`sha256:7ebb25a006af5884cbdfc3b0a14ed68472e9427f85ae871fe2c841e6014e6b14`  
		Last Modified: Sat, 19 Dec 2026 02:41:00 GMT  
		Size: 4.1 MB (4117583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c9cc126f568153f8fd7129c30dd1931f442a799547c60bd80fa6cec882f73bf`  
		Last Modified: Sat, 19 Dec 2026 02:40:59 GMT  
		Size: 6.8 KB (6773 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; arm variant v7

```console
$ docker pull buildpack-deps@sha256:c1fece733903e46a05784358717c01ac526a709af74670f9c3beee8c0acfff30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.4 MB (72413634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b618f1048582f0ac52d564c7d51ae4c4191abc8836d055466e2556dee6467739`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 05:16:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:ad15e1ccf6667f0b5d63e5965cca3e5ec1c04c4e3f2c41af33d31b007d744dcd`  
		Last Modified: Tue, 24 Nov 2026 03:39:59 GMT  
		Size: 46.8 MB (46761292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1143882d9322f3f9a5e283934cdafa1116ddb376b1373be2859f35ccd6fc0594`  
		Last Modified: Tue, 24 Nov 2026 05:16:16 GMT  
		Size: 25.7 MB (25652342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:819a2e059f8f9eb1da76994ed4da435722b28f72455d22baab7bbdc8ebb6c313
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4094190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6608c86c71820da6143d94a6092efb43f07f6c0f029b6c91805d5c00ab96262`

```dockerfile
```

-	Layers:
	-	`sha256:c08ac6b0f6401eaebce6eddc736943d3869a78853a01d7276476e6ebf8dad8ef`  
		Last Modified: Tue, 24 Nov 2026 05:16:15 GMT  
		Size: 4.1 MB (4087353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ab5b98499f3613d44d3f21f12125fe817007b6dcfaccef6f52f0e5151b21fc2`  
		Last Modified: Tue, 24 Nov 2026 05:16:15 GMT  
		Size: 6.8 KB (6837 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; arm64 variant v8

```console
$ docker pull buildpack-deps@sha256:9b5d1bcd924a645fe03b4c1857bd9c8fa9be901c83d16a3c831745426f1c31fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.7 MB (77740339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88023b0fbeefd2b9db645a8e93ab2590f9463ba2be01f689111fb2bdf0c62076`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b379ca71c44e75d687c61266cb0c05304451274d39a92898ea8f9421e541495b`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 27.6 MB (27556729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:14a2658b7c4f91132df76d2f3f0145fb3bdb72edfbb77f58df04984605474ffb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4127443 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e3875e4eabe73b6c0676d42b834b6c2ba80ff079b552899f2643e2e79490ecb`

```dockerfile
```

-	Layers:
	-	`sha256:54f4f481d63901c61f202e77627272697efd34f52abd5428d287d1111bc6e485`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 4.1 MB (4120590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c599517146edf8886808848b19bb236871eded549b975c7c0e884c399211258e`  
		Last Modified: Sat, 19 Dec 2026 02:45:06 GMT  
		Size: 6.9 KB (6853 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; 386

```console
$ docker pull buildpack-deps@sha256:d93820689cf16938fcf50577a5d67ee9591b7ae4192cab5c3de4cefaa9738ecf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **81.5 MB (81545669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00f763f78c2fcfb5b652ddff6ee1df3f085f221604bd91ef5bc3e618fcaaff4b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:41:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:ad24eb7477cf6ec6782c9a4f3e0669cb79bb950b4d715dd6243dfd2cc7f5069c`  
		Last Modified: Tue, 24 Nov 2026 03:40:12 GMT  
		Size: 51.9 MB (51898500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781446897aa3758123b6f39af00768eaca22b2b0844b2ee8e80b24cfa21f2438`  
		Last Modified: Tue, 24 Nov 2026 04:41:17 GMT  
		Size: 29.6 MB (29647169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:9facc49f65ecc6b84773408e5723cec76e5b4ea65215c044450d329e980a583d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4089384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd756402270bce66e7d598cffcdf3982f11d18354c2f4339141bf6acd9eac68a`

```dockerfile
```

-	Layers:
	-	`sha256:f13b899cd0393606e8176012551d6bf2ce067be461235fb44948d4639062cac1`  
		Last Modified: Tue, 24 Nov 2026 04:41:16 GMT  
		Size: 4.1 MB (4082634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad67290dbd0ccf8b97491eaaa2d0dbcadbc06d4984c90c1ca8f24cc73f2d3e91`  
		Last Modified: Tue, 24 Nov 2026 04:41:16 GMT  
		Size: 6.8 KB (6750 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; ppc64le

```console
$ docker pull buildpack-deps@sha256:ceff5a95ed27b3927eb91bc3ae94c81b08f5c18df693fae7f14bf44f9c7463ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **86.0 MB (85970601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b866661651afb536c35d005c4821151edf2103c9322ac6c4ec1db644025e8d3d`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 06:51:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:8c9c871a59639f586eab4e27a4e6dde32d5de918c3c725dcf429285aa24641a4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 55.4 MB (55430740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e972f99456c6523626c70628380eebc3727e7c065093bd8b6cf7ac8785b35726`  
		Last Modified: Tue, 24 Nov 2026 06:52:08 GMT  
		Size: 30.5 MB (30539861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:475cc7541c8cfb3976ef5478f30f40d75446fd71bd1ddfbbffaf7462bc38543a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4096643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818cc3214f3233796de6826dfa5c9d680bc5bdc3340848b0f68cb5bd71fab15d`

```dockerfile
```

-	Layers:
	-	`sha256:005e87f154f7a2a865e1a90978f7e67d9ad9423c79392c13981cb6d2f98d17b5`  
		Last Modified: Tue, 24 Nov 2026 06:52:08 GMT  
		Size: 4.1 MB (4089838 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fa4ca92c286a2e5237eea7e43a45f51f593e0ea7123c27718afa624f92f5a4c`  
		Last Modified: Tue, 24 Nov 2026 06:52:07 GMT  
		Size: 6.8 KB (6805 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; riscv64

```console
$ docker pull buildpack-deps@sha256:5f60a14a4a5b7903ca7cf2f5a80c21cae051f95da95046ee89821e67806f7221
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.6 MB (75632320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57d8417f57dfef9e4668edf7abdf593206effba94245981f8e39e145f9997956`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'forky' '@1795392000'
# Fri, 27 Nov 2026 01:23:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:9ae642270aa4f1e1f8d23fee33eeb561a6e80628179606cfd2f855c39e24bc7d`  
		Last Modified: Tue, 24 Nov 2026 03:41:07 GMT  
		Size: 48.1 MB (48100548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e29622b526a2e1f142ff6b2ac965c08f0897435165cb85f1b793c3afdcc62f5`  
		Last Modified: Fri, 27 Nov 2026 01:25:30 GMT  
		Size: 27.5 MB (27531772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:767fd03a045b5ce5cb56650e4b4425c99fefe338ee6b18982e556dbac5e3063a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4084202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed491a4094d8489db6de7a7bed08d491fa9e9affb9d5026b92336c1a542ab577`

```dockerfile
```

-	Layers:
	-	`sha256:8e4d7034d37f288c0a505a0d249189d88d2e549ea72e13af88bb0efd6350b7a0`  
		Last Modified: Fri, 27 Nov 2026 01:25:27 GMT  
		Size: 4.1 MB (4077397 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f123941b148bed118e4df5402e3805898a01a1cc175724fc1eb6eda8bce41bf`  
		Last Modified: Fri, 27 Nov 2026 01:25:25 GMT  
		Size: 6.8 KB (6805 bytes)  
		MIME: application/vnd.in-toto+json

### `buildpack-deps:testing-curl` - linux; s390x

```console
$ docker pull buildpack-deps@sha256:1b793e91487bb21a6d97c662d4a00f7bf78f59ff57182a1d92cdf4723a8fa403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **77.6 MB (77638534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83c453e2c7508542d6f6a3cfd5e2434614697e3e87bbdb5e8fa29eaf57ada6c6`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'forky' '@1795392000'
# Tue, 24 Nov 2026 04:52:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
```

-	Layers:
	-	`sha256:a1c5eacac2275bcace23e821f0eb1d47f962bdcf22d863bf28709cb8b3953b7e`  
		Last Modified: Tue, 24 Nov 2026 03:39:06 GMT  
		Size: 49.9 MB (49863272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4df43e56d4aaaa7b350b094f3202a2410c8a7766c010d1e11839c68a7bf90eb`  
		Last Modified: Tue, 24 Nov 2026 04:53:11 GMT  
		Size: 27.8 MB (27775262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `buildpack-deps:testing-curl` - unknown; unknown

```console
$ docker pull buildpack-deps@sha256:0f4a3931488c3231c933bd57a0e3dfcf23c92938c433c6b9e96b0a9d0e63724c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4093771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c17178b7fa170d051360255aeaeb447d70a32a5cf1dd945b469fe5f25ea3d1f7`

```dockerfile
```

-	Layers:
	-	`sha256:0bdf42f27e017f3560994e6b81ae1168066b0e444a28ed912154a2e7b896b838`  
		Last Modified: Tue, 24 Nov 2026 04:53:10 GMT  
		Size: 4.1 MB (4086998 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86fe2b2660f88bfc7f79e8e04a3b7ee101d62582b8a423134ce61af0c23bb002`  
		Last Modified: Tue, 24 Nov 2026 04:53:10 GMT  
		Size: 6.8 KB (6773 bytes)  
		MIME: application/vnd.in-toto+json
