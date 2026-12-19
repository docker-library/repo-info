## `golang:tip-20261212-bookworm`

```console
$ docker pull golang@sha256:522d7f42d59cf625e4a7efca40bc3c1438c9b5baba17009d567909661f91e8b6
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
$ docker pull golang@sha256:417c31354a48f04c451c174fc6c24837a5e2c3d79961fef48059c97ddc5dfdf3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.4 MB (340376891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33a6e54e8130096558676b48f687f2c5ef5c2b918823b5897062a63fe1e55feb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:16:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:17:20 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:17:20 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:17:20 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:17:20 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:17:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:17:23 GMT
WORKDIR /go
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
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9de6d30a69fdfa16d10999ec8e7d84fd4e4fa0b3a358b889047e80106ece4a52`  
		Last Modified: Sat, 19 Dec 2026 05:17:49 GMT  
		Size: 92.8 MB (92774397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:433c9fd77c00087bbf03946bca85b6d0068ff0d28a8fc4fa5bad7fc4038d8863`  
		Last Modified: Sat, 19 Dec 2026 05:17:47 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:0d4f41271b2ad2ed76c3266e84ab3c42da1919330c45ed6fa6733848e7391485
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10624836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b6730f1f195ca57cd73849a13b06398983de013577747f0eb474f4604d22eb2`

```dockerfile
```

-	Layers:
	-	`sha256:6d26dfc8ccf12a9e15634dffe6031f3d672ee1209a50a538eefac605da3b85dc`  
		Last Modified: Sat, 19 Dec 2026 05:17:47 GMT  
		Size: 10.6 MB (10596741 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e469e2242811cc451c1354241c17a577f0d40cab5b9f5d5c825cef08d4bc82af`  
		Last Modified: Sat, 19 Dec 2026 05:17:46 GMT  
		Size: 28.1 KB (28095 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:7c945f90af3dfcc915a97bdc84b01a9820332cc9ee69d237a71408524a06aa42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.8 MB (298777853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c27d82dc7053a3c5f60565ce1d8e074453e90f432702edfffe97eeb34a33f47`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 06:14:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 06:16:29 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 06:16:29 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 06:16:29 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 06:16:29 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 06:16:33 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 06:16:33 GMT
WORKDIR /go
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
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db9c2ba6272d3a5b911e20466bcd3fef71c45146c271e874f15aa554b21c45d0`  
		Last Modified: Sat, 19 Dec 2026 06:16:59 GMT  
		Size: 66.6 MB (66639617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a099cfa6f243f335baf51e973307543ab9b20891aa23692c55e0a4491ac5db1`  
		Last Modified: Sat, 19 Dec 2026 06:16:57 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:5b13c054c57a12d304171793b131342442c07a6f1efd965c88bc9aea92f03105
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 MB (10423752 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90e143a1dc750b7353adf1bdd7c4dc4390cd016c8d6238b2a4bdcab1221f1b0`

```dockerfile
```

-	Layers:
	-	`sha256:593b52446fb5855e273fd3f8f651d0b87038241bc4db9b34fee79592fec1687c`  
		Last Modified: Sat, 19 Dec 2026 06:16:58 GMT  
		Size: 10.4 MB (10395546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:380b3eb713d2db2d51c647cd76a326509943054e277025961c27b111b635a914`  
		Last Modified: Sat, 19 Dec 2026 06:16:57 GMT  
		Size: 28.2 KB (28206 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:68f6971af0b7a01ac396e139e0680da384b44d5e2ba1ab19eee2d34928252d31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **328.1 MB (328138792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b34ac3708e0609fc784651d8300241cfd9dee22116663903ccc99dd73491883f`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:16:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:17:18 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:17:18 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:17:18 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:17:18 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:17:21 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:17:21 GMT
WORKDIR /go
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
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a68ddeadfac0f7da9540575e84e905974750225cd8f1bc22db1d233a393348b`  
		Last Modified: Sat, 19 Dec 2026 05:17:47 GMT  
		Size: 86.9 MB (86856505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ec0c6c9fb2e041b65d107195b8f82755625453f63cfda46f27e1b07438f2fe`  
		Last Modified: Sat, 19 Dec 2026 05:17:45 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:0c8737800079959a704a64e5d40661cff3c70759a93a5d9ecac06c5149ea92fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.7 MB (10652797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4542e31f076e0b12924913055b45fef0dac682cc82ca69ebf527c7ff8d676f6c`

```dockerfile
```

-	Layers:
	-	`sha256:425e06d12b5efc0daeffc1c2a12ecef448abdad8c7773ad2403c74edc4a5a857`  
		Last Modified: Sat, 19 Dec 2026 05:17:45 GMT  
		Size: 10.6 MB (10624566 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b86dcf4e504d2661b4178214dea3e0cf78b904921d3ead316d506619d108c2e`  
		Last Modified: Sat, 19 Dec 2026 05:17:45 GMT  
		Size: 28.2 KB (28231 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; 386

```console
$ docker pull golang@sha256:e4465f0c6c7fec4ca9cf66a3a47ac2b2132d7a6623a17d7f1c14d7f4ffc1e04c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.2 MB (339180138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cd9f4bc8a8189b68fae3ae2a71b29c0ce8f7a294600367bab54cf3335d1314c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:12:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:14:11 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:14:11 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:14:11 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:14:11 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:14:14 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:14:14 GMT
WORKDIR /go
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
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d68eb5500375903810dfbcd7ce6e4429fb2af93c8456a5b129b2ab3232c54f7`  
		Last Modified: Sat, 19 Dec 2026 05:14:40 GMT  
		Size: 90.2 MB (90201595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e575f5b3060c12f0e8cc578102057081cb76640c101151aae7ba34865dd556a8`  
		Last Modified: Sat, 19 Dec 2026 05:14:38 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:6edbb50af6f0a7d9c8df9a5d4a72efc87e38341fa10ca882dcde095c7a603cdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10600986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb5b41ebdcb0a021705ceb77272de3239e11e5f271c3340f495b9db430b0477c`

```dockerfile
```

-	Layers:
	-	`sha256:49abbed4788f50cb8173dff1c6806ac1d01b91790b6eae909a80ac91a814d2aa`  
		Last Modified: Sat, 19 Dec 2026 05:14:38 GMT  
		Size: 10.6 MB (10572925 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:34e965f1f1f2daea8c38874990a1ad7f285d51410172bd5af6713b8dbee78712`  
		Last Modified: Sat, 19 Dec 2026 05:14:38 GMT  
		Size: 28.1 KB (28061 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:ba03fd462d888209e72eb41df538135125f4831182ad417d63f82b62379e38a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.5 MB (345478948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32bcc82556b43459657ab6903071fb3d1099cb581104413ef5dd942b790fc3aa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:48:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 14:54:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 15:55:43 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 15:55:43 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 15:55:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 15:55:43 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 16:00:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 16:00:04 GMT
WORKDIR /go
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
	-	`sha256:be248a8c16616a725bd3acf7c722e13f9a426c08d6de018ff91820b5ee2bbde9`  
		Last Modified: Sat, 19 Dec 2026 11:48:58 GMT  
		Size: 69.9 MB (69899420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c2a5a702f680529dcc0963e9b3568406c896edc0596dd5bcb6a3c41bb3a4fb`  
		Last Modified: Sat, 19 Dec 2026 14:55:46 GMT  
		Size: 90.8 MB (90769865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf0cfbebfcdf9b75ae4e4bafc8b15a3fdd5ad32ead3370e14640f42ef875dd8`  
		Last Modified: Sat, 19 Dec 2026 16:00:45 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:f98b4350305dca7a556de7627d2e90929616dcd12053a973bd013aa834ef6a78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10596273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ebc37670e88930b87d3337438ad61454d08283d91f9b4caaa5de69806ae7e7c`

```dockerfile
```

-	Layers:
	-	`sha256:59f1a8ec3e511dcc236b2f3ac061d66c0f004e99dcaf44c0f18d77633b109c0b`  
		Last Modified: Sat, 19 Dec 2026 16:00:46 GMT  
		Size: 10.6 MB (10568133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40ad6862f8d0405057e2a1844e1c820bc15a60d6ede282d7fdaaa372fa99463f`  
		Last Modified: Sat, 19 Dec 2026 16:00:45 GMT  
		Size: 28.1 KB (28140 bytes)  
		MIME: application/vnd.in-toto+json
