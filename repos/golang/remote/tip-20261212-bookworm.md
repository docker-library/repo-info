## `golang:tip-20261212-bookworm`

```console
$ docker pull golang@sha256:2ce636688c5b8470e3b1bb1ca59552617b6d7193fa6986f647bb74e8096008fd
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

### `golang:tip-20261212-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:bca10533411b6984c01c77f4b3bd0f8dcf5e46b513fa1db70d04b0f385ebff51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.8 MB (346767733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9522fbcd7c66f5d01e599707cb65250b37fc535507324a15a529a07da4df46fa`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:44:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:45:05 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:45:05 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:45:05 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:45:05 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:45:08 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:45:08 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1d5603818e4025d8c8e4b5578914535e7e3466d860768e69f957f49fc5fac8`  
		Last Modified: Tue, 24 Nov 2026 05:21:02 GMT  
		Size: 64.4 MB (64432507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc560e62b17cab6e1336048e41214381e215fc321d2cef6aab50b6d2d7aa21f4`  
		Last Modified: Mon, 14 Dec 2026 21:45:34 GMT  
		Size: 99.2 MB (99172709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df3b6da0530090b4e2622533d34bbda0ca467fb80a10565e0c07ae0f19ce9e7a`  
		Last Modified: Mon, 14 Dec 2026 21:45:32 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:52f8f33cff002c200312a47bb1c635e84d6014a548c121d34810480e9ad837e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10522491 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71605d804d8f3223836c742248a4bedcefbefdd4e3aa60b4023e37b09e629fb2`

```dockerfile
```

-	Layers:
	-	`sha256:72c819aa86b2e41ebd8007de18c1323267d8426461a603986a30bcc78ccdfbda`  
		Last Modified: Mon, 14 Dec 2026 21:45:32 GMT  
		Size: 10.5 MB (10494396 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9034acb8070d1ede98831e44ac66bb20164d24c940b66c037554b8556d0c8a07`  
		Last Modified: Mon, 14 Dec 2026 21:45:32 GMT  
		Size: 28.1 KB (28095 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:f0bdbafc58b1fb114f2f071fc5c7708f364ced8eb507927347e2bcabc3e1a7de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **303.7 MB (303728108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b011be2c11ffe6250225bba946b26ababcc9ad1722e29a7817e086bdfc53e3d8`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:40:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:41:57 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:41:57 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:41:57 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:57 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:01 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:01 GMT
WORKDIR /go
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
	-	`sha256:22aecb817db0f9e40c6e19edcff5610744501481756bfd0fbc3b3cfe54d407ef`  
		Last Modified: Tue, 24 Nov 2026 06:42:14 GMT  
		Size: 59.7 MB (59697363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2c36cb62bba3f368d3166dea353e7ab3979074680165ad10ebfb0b928ec1dd3`  
		Last Modified: Mon, 14 Dec 2026 21:42:27 GMT  
		Size: 71.6 MB (71608377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db9a300786510557f6cf12adc8b426712b2caaff5b7594906157b2e01a2e80d1`  
		Last Modified: Mon, 14 Dec 2026 21:42:25 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:70ee56f30da464e81d2ce473948586c66180960099d0e93b3ce482c1c6cf2e79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.3 MB (10329300 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b1bc80b24b20b329a5043959724f978a2c621b2591423884233a38e48fc3a0a`

```dockerfile
```

-	Layers:
	-	`sha256:9e416d8a72d3ff5798d40ecb043c26013ee1f15aad111860b48c38b4ac47787b`  
		Last Modified: Mon, 14 Dec 2026 21:42:25 GMT  
		Size: 10.3 MB (10301093 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa0a250a1ad4993004a9e346c0d404bee79c919627c0158e2f44287d1acb2c3c`  
		Last Modified: Mon, 14 Dec 2026 21:42:25 GMT  
		Size: 28.2 KB (28207 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:61bfdf1fd185b2564b3cf8586411045143d05dcf67be81bab20d7aa083894293
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.5 MB (334504982 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9d724674fc483ae847c2177f4bbd99510402272c7a5b5432926d11bbb586699`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:43:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:44:07 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:07 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:07 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:07 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:44:10 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:44:10 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d528de4b5383d96c1d03b858675d089f6dffcb1103cda3766265f17482fda`  
		Last Modified: Tue, 24 Nov 2026 05:32:20 GMT  
		Size: 64.5 MB (64528539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46658b58db92d0555e82a6f0dba6e5cba2db9ecc04fd267a140c2e5f19423791`  
		Last Modified: Mon, 14 Dec 2026 21:44:38 GMT  
		Size: 93.2 MB (93241450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db37bfd09fd2c787dfab88e323ea69223ee37f8eb85f81a4b9e018f945c6d4d6`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:2b65d1d5e432e34c972ac151672682de122cbedcef4dc98573d6ec2b4b97e0f3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10550452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:737fc4d9cfa5173be60ffefd6918a786f3c7cc200d89abc9f3dfc35f2c02949b`

```dockerfile
```

-	Layers:
	-	`sha256:9338f6234f35ba541084c519e4df87bc1fdaf49563b2e77c9405107d33ffe358`  
		Last Modified: Mon, 14 Dec 2026 21:44:35 GMT  
		Size: 10.5 MB (10522221 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de4831e7b52784ce085071d2d2fa1b42c90e2c669eff5bc212f87952d31b88cb`  
		Last Modified: Mon, 14 Dec 2026 21:44:34 GMT  
		Size: 28.2 KB (28231 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; 386

```console
$ docker pull golang@sha256:b6c78b1782658f2917c1157bd9aa597e2ee1c0bf0f0e1b473ffb015ce596f2b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.2 MB (345173915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e0dbed1220981d22027db38ad89573841f68687162cc56745c3f2dcfa32cabb`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:39:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:38:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:38:43 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:41:11 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:41:11 GMT
WORKDIR /go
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
	-	`sha256:76dab45eed6abc8d2bffa7ecbd77476aa63bebb9085d90a9465823b63c72419c`  
		Last Modified: Tue, 24 Nov 2026 05:24:37 GMT  
		Size: 66.3 MB (66278926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b506cca2caacfaf1d8fa1e6eb968fa9473745950e44f77daac98b9c35b7cfcab`  
		Last Modified: Mon, 14 Dec 2026 21:41:36 GMT  
		Size: 96.2 MB (96195658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7233b8d67767016a331b0d4d02c761aa2f75416a404ebfad43f6f998fc65d88`  
		Last Modified: Mon, 14 Dec 2026 21:41:33 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:1ee0fa8a225ff3687a3ba5d67c0930fbeaf7f4128e34dcc866f4bb469fc9458a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10502040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2ae73604e3ee18c635777efd7bbad09aac9d4407f8827192d1a8590d4576755`

```dockerfile
```

-	Layers:
	-	`sha256:d770106e4e2e31c89361813f7e122319e73779cac149bf10d38b3551dc503931`  
		Last Modified: Mon, 14 Dec 2026 21:41:34 GMT  
		Size: 10.5 MB (10473978 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0cc3670eefc3dbb1ee69d47e3007d8a7d985500b0d4a3b05f0425ef70e9795e7`  
		Last Modified: Mon, 14 Dec 2026 21:41:33 GMT  
		Size: 28.1 KB (28062 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:732b673cff33234a4019c77f178c7a396fc23a48c209c0496f7c31142a1dce9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.7 MB (352748733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3660904a4b6e33843197bd6b218a646270d63d319ad42b9c049c4352fcbf69f`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 14:03:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:50:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:52:15 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:52:16 GMT
WORKDIR /go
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
	-	`sha256:2f8a075a611c950b5418ef5c183f5c32939050bc2f1b43d9f568986900fa9b4b`  
		Last Modified: Tue, 24 Nov 2026 14:03:43 GMT  
		Size: 69.9 MB (69899368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a224e8d99d5af66586fb9953b30d91d4d8066c21b03bb576284c0650646c139c`  
		Last Modified: Mon, 14 Dec 2026 21:53:19 GMT  
		Size: 98.0 MB (98037899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9817737cf215787831376f6f2c428f2213710090a894b1767b396de1140b60d`  
		Last Modified: Mon, 14 Dec 2026 21:53:16 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:0f09dde9d3b6e5036075287ce7550de84c4d47ae4a52d1ac5a9f1b70b13d2632
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10494847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a72244f0f262c524a03ea72bbe735fd49ae95e4868afff0bbabff18eed709dfe`

```dockerfile
```

-	Layers:
	-	`sha256:1345225a16d82a683a9b3b88e2b4308db13745baabebfd44d182590e8ad5c9fc`  
		Last Modified: Mon, 14 Dec 2026 21:53:16 GMT  
		Size: 10.5 MB (10466880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4accca348c629fff57285df18aee33e2ae2e09ed6c00b6770fc70cd7d0d5f52`  
		Last Modified: Mon, 14 Dec 2026 21:53:16 GMT  
		Size: 28.0 KB (27967 bytes)  
		MIME: application/vnd.in-toto+json
