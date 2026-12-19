## `neurodebian:trixie-non-free`

```console
$ docker pull neurodebian@sha256:17a1678e42ddc404766652245b91f496b84325e8c2678463e45a6482421a19be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:trixie-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:a842652760c5e4b50d88d7afc88835991a1cd2ce589256b19603713a508201a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32850832704809a2e663db1af75dea16d1c767caac485bdb7cbcd3a9f34ed4e1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:07 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef68b504e2cad05dcf8e1212ba856cb47fbe79243189e1ac257c9e3a64564d8e`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 10.3 MB (10294168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:858920d8fcf51bca5577a96722df83ef1c941b1a9790bac0b6118d685c8c3917`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 90.4 KB (90370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f221a8f7205cbb7b5666e2f358fb6f767c5224cca85a88757f073225b8d79c`  
		Last Modified: Sat, 19 Dec 2026 02:44:15 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:db01c3ea63ab41eba8f4f6c1abdcdef2f2bd423bc57a9c52d12385166441d1a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3659923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99326dc175fc9d53b8b63332a1d8418d7f6629e8e299eccac51f5bed881e5d6d`

```dockerfile
```

-	Layers:
	-	`sha256:00ac51ace6b25f7a664c6f42a947f670fcc18a2645461cc7626961e301579015`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 3.6 MB (3643641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178f03094df764597d3e8e49d86eea00c93525f30dfd2bae771314a04058224f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 16.3 KB (16282 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cd041e2387f8a482a6dc45cd6185512f4ed8fb4efb82cbcbf72a5b8caea40ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60041407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07344cd9d5c77cc27027de993601374414979725af461f70aa8d212ee4fcc88c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6daa2f0af5d9f6315ab9210bc49670feef5d054cf37d58fad6c57e4def7c6500`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 10.1 MB (10078943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2749c7687374302afb1af77138fd2f5311226a7d9e940923b8326c6a60483dc1`  
		Last Modified: Sat, 19 Dec 2026 02:48:30 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5ce9420457b783ba4e863fc3bbff0582f5353b0863a6543c11e766c2349c83`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef1245f6d89f974cd74eaa76aba412d2e3bb2a4d54319e3502685019e34d352`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 91.0 KB (91048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ed03d95b5321299b5ae6a152b90869c09c47cfe8537847e9cc5241eac17d23`  
		Last Modified: Sat, 19 Dec 2026 02:48:32 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:1cd93d6bd5dae1818e11ecc682d806aa3e1b735a73b3a4ac53af8e413f559257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d19161b02c4a53314622d4478575c26c777e743c9ada4f3f85a806c610750d`

```dockerfile
```

-	Layers:
	-	`sha256:a91a044a3ef43b885ce97b1593c16b51e2e2ff2e28888a17fccda275c7b18963`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 3.6 MB (3644559 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5151f5eff86daa672d68c205cf8b7206b001ab92fe6165d3ed0bb4bb528767e7`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:fedaec4d816b697862206b20fb5dc0dc26fa20d1c418daf7536c57548882648e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56d47fbec0a32691cc682f39d760bc70adef04bbc73cde38a75e1a688de256b8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb7b1a9b6f0e894b670091fa4d3fbed6efd85dfb8e3a17a3178f5726fed5854`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 10.5 MB (10468265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c24488cb67975390ccba693d799f676a0f5f793a559e3cf9dff60630019ac9a`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 90.7 KB (90748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23c7cd018b1dbdcb8f9d1266dada53bb9b16d4a67c8ca78598e2b3bdfab87092`  
		Last Modified: Sat, 19 Dec 2026 02:44:17 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:01d430dedcfc76197f1020e2c4f8e961fee90b78a7bebab2afa2f05732d63bc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f520e974c67e8048ff26342332d6d61a2a1aa404eba9a94f519f75da635ad6f2`

```dockerfile
```

-	Layers:
	-	`sha256:5877a9fbf334f36799b9d25a011918cfabac91b2565e4e78c4fecbb81efb01e7`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 3.6 MB (3641490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5eae976123ba92a3343b8639f323275693a8b176950050cebf5668ca0a17e78f`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 16.2 KB (16247 bytes)  
		MIME: application/vnd.in-toto+json
