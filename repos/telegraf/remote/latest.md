## `telegraf:latest`

```console
$ docker pull telegraf@sha256:ac787d975a93b4f0cb8d3d80ebe589286f3451496c86f1a744caa244f86ca203
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `telegraf:latest` - linux; amd64

```console
$ docker pull telegraf@sha256:d73b9899290b2c229ac4c932f6ca82a368c98d331375ed0e9c003ef0f4cf9588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **185.6 MB (185638691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe30cbc2a88ca31e4896e1bf10adc21a94df945831aa7a5f48b6907c8cb5c9ee`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:36 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:37 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:43 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:43 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:43 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:43 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:43 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:43 GMT
CMD ["telegraf"]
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
	-	`sha256:c7dd0192be08db287c128b31bd90b228093a1ff4090cf74f5ab810588a2025f9`  
		Last Modified: Tue, 15 Dec 2026 18:18:03 GMT  
		Size: 19.3 MB (19290672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b2fd724d5b5d781c15416bc00c4cf3367568054646ef4195f5918a4b528f45`  
		Last Modified: Tue, 15 Dec 2026 18:18:02 GMT  
		Size: 5.1 KB (5068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afd89fd9f8fd7c76b62ae6a23518d996373c10b87e9311a67f03f8fb93560351`  
		Last Modified: Tue, 15 Dec 2026 18:18:05 GMT  
		Size: 93.9 MB (93942680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b652f3a84de5eae78fcd90cc7122368a79126d3fc871ab548aa0fa04ce3e0c41`  
		Last Modified: Tue, 15 Dec 2026 18:18:02 GMT  
		Size: 639.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:a787053a3c47b938f1879529714be6bd21db931e630087cd587bb0caa56cd1c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6705524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566f6c2aa2f7beb09ef2613e349b79e2647e2d224e9e9f9d471333883a471429`

```dockerfile
```

-	Layers:
	-	`sha256:5824724632c0c4f50420bd8e9d1b235bbb2c0eef6947792ea4d333794515d8ed`  
		Last Modified: Tue, 15 Dec 2026 18:18:03 GMT  
		Size: 6.7 MB (6690754 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f5e6008cd75257674365e0f4e0371ddb2af94d4c9887cc6b6773104a35f210a`  
		Last Modified: Tue, 15 Dec 2026 18:18:02 GMT  
		Size: 14.8 KB (14770 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm variant v7

```console
$ docker pull telegraf@sha256:3ee454003d89dc39a249b4bc0253346442d70e896c159b7a9d9345076c42ec97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171382310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22ccd887f24bc61ef51fc9d8be8ee08b16ca245d216b6e3186e5223dad04263`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:46 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:53 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:53 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:53 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:53 GMT
CMD ["telegraf"]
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
	-	`sha256:3413120486b222b4408ebd2900fb130203b9a60fa6a0f9991f02e6c186e4c1eb`  
		Last Modified: Tue, 15 Dec 2026 18:18:13 GMT  
		Size: 18.0 MB (17961291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2952ca3b2d61c3ab10b4ff10ab7eee168c0eaa4c8d3edac79857c46d88c36217`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 5.1 KB (5053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10d457864d464b1d15b428a3902782881757a2197908340f6caed04ba20f3de5`  
		Last Modified: Tue, 15 Dec 2026 18:18:14 GMT  
		Size: 87.4 MB (87422677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:945ae2ab8d5e0457dd792707b991d8b11757ea4aa7d52e6026da4fe60f33dbb4`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:7764ae169fda18bc1889a69c59d6872d1b6ee2457bc69eab6da4c0e688f39bcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6701032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ac1445f137044b784c033bb9ab3a6a8b1edeaf9320c412f4aaad843c093711a`

```dockerfile
```

-	Layers:
	-	`sha256:3e68a09864692228bd9dcaa572027d30059366760ebeb831de5dc4dcc07d71a8`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 6.7 MB (6686164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dae597738480a66bd278519c330564cc21dce099c4e0af6a8f0f054f5cd0446a`  
		Last Modified: Tue, 15 Dec 2026 18:18:12 GMT  
		Size: 14.9 KB (14868 bytes)  
		MIME: application/vnd.in-toto+json

### `telegraf:latest` - linux; arm64 variant v8

```console
$ docker pull telegraf@sha256:fbc40c27bbb48b43b9700b308362227c9b0a44f34f79f2f9bd8bd061f4236dd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.9 MB (174923350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27c2ef96d368a8a81dc838c0f51455b400fd6290ac7fd40edb7d6719c5dfc647`
-	Entrypoint: `["\/usr\/bin\/tini","--","\/entrypoint.sh"]`
-	Default Command: `["telegraf"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:44 GMT
RUN DEBIAN_FRONTEND=noninteractive apt-get update &&     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends iputils-ping snmp procps lm-sensors libcap2-bin tini &&     rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 18:17:44 GMT
RUN set -ex &&     mkdir ~/.gnupg;     echo "disable-ipv6" >> ~/.gnupg/dirmngr.conf;     for key in         24C975CBA61A024EE1B631787C3D57159FC2F927 ;     do         gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys "$key" ;     done # buildkit
# Tue, 15 Dec 2026 18:17:49 GMT
ENV TELEGRAF_VERSION=1.41.0
# Tue, 15 Dec 2026 18:17:49 GMT
RUN ARCH= && dpkgArch="$(dpkg --print-architecture)" &&     case "${dpkgArch##*-}" in       amd64) ARCH='amd64';;       arm64) ARCH='arm64';;       armhf) ARCH='armhf';;       armel) ARCH='armel';;       *)     echo "Unsupported architecture: ${dpkgArch}"; exit 1;;     esac &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc &&     wget --no-verbose https://dl.influxdata.com/telegraf/releases/telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     gpg --batch --verify telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb.asc telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     dpkg -i telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb &&     rm -f telegraf_${TELEGRAF_VERSION}-1_${ARCH}.deb* # buildkit
# Tue, 15 Dec 2026 18:17:49 GMT
EXPOSE map[8092/udp:{} 8094/tcp:{} 8125/udp:{}]
# Tue, 15 Dec 2026 18:17:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Tue, 15 Dec 2026 18:17:49 GMT
ENTRYPOINT ["/usr/bin/tini" "--" "/entrypoint.sh"]
# Tue, 15 Dec 2026 18:17:49 GMT
CMD ["telegraf"]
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
	-	`sha256:2902e0a15675318bcabda949497159c8e42c4510a13c3ed3669a2bb943ed5f5a`  
		Last Modified: Tue, 15 Dec 2026 18:18:09 GMT  
		Size: 19.2 MB (19194027 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:156524e5fa4bf59f132f5d9816ff9b4529a1ec77a187c3337620f1786548fd2c`  
		Last Modified: Tue, 15 Dec 2026 18:18:08 GMT  
		Size: 5.1 KB (5055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e50757070499957376c548dae07ffc91d15ef721bd8a4264961d98cc4afa69`  
		Last Modified: Tue, 15 Dec 2026 18:18:11 GMT  
		Size: 83.9 MB (83870987 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd807a129abbb8f272a527dc5320ad2fa8121aaf912ba0cce55c26c27d8113a9`  
		Last Modified: Tue, 15 Dec 2026 18:18:08 GMT  
		Size: 641.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `telegraf:latest` - unknown; unknown

```console
$ docker pull telegraf@sha256:10640c6ab5df6dfdcc18103a93c989c6b6d8f2b335f343a3a4dc7661c7100925
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6706333 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c9292a125954d83027e12ed1ca5e1801d6ddf3da960b94120867a71c5f77b38`

```dockerfile
```

-	Layers:
	-	`sha256:ac6ad50eced57784b6211c64c8fa7a534c29056a76dc5273ae53046e79a98c9b`  
		Last Modified: Tue, 15 Dec 2026 18:18:09 GMT  
		Size: 6.7 MB (6691442 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ce9d7bffb5de3db6ebe06dbb8d4d8db35fc10fb71cc67d37e84528adac5cf09`  
		Last Modified: Tue, 15 Dec 2026 18:18:08 GMT  
		Size: 14.9 KB (14891 bytes)  
		MIME: application/vnd.in-toto+json
