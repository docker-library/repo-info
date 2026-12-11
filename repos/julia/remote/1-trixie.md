## `julia:1-trixie`

```console
$ docker pull julia@sha256:a3e5e489040e66658cbd27708daeefc0643274fa8524d925540708b35156bc54
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `julia:1-trixie` - linux; amd64

```console
$ docker pull julia@sha256:e5899a24788439e403c3ee9ce96565b1f176711148e71cbc1a615083270f0d0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.5 MB (345523114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfa54081e664ebfcdb6336e966ffe08f33896f12252464f4b7ebf2de7fe7d12e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 23:39:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:39:44 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:39:44 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:39:44 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:39:44 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:39:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:39:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:39:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:39:44 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c75029ab167747c60eb259b50bff3cda39f0d1962ace5d3f1f98cdb595c0a48b`  
		Last Modified: Thu, 10 Dec 2026 23:40:28 GMT  
		Size: 9.2 MB (9223046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e33effc1622b2ec312b90287e3ff7f6bc97e92941e691cb338d4b0014521fb2`  
		Last Modified: Thu, 10 Dec 2026 23:40:34 GMT  
		Size: 306.5 MB (306457514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1c633881350ec97723a23cb10cb97793177603b1783c9a6e0243015b86e70ed`  
		Last Modified: Thu, 10 Dec 2026 23:40:28 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:36e5d3a0689ad22ad89ddd89160c9d89fb191094cc1c395f54a1611d380c7f2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2264119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8b56ab1ee1919809925333a3bf0e32b22b4fc1a7bcd1da406ed439fbc3eff30`

```dockerfile
```

-	Layers:
	-	`sha256:945fc1af67193a5b470b97f3c8a6b92ed91df3e139606d0c5abc123311f9952e`  
		Last Modified: Thu, 10 Dec 2026 23:40:28 GMT  
		Size: 2.2 MB (2246418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb4a09a439e02d94ef79ba8fbf9cb25af59112ca9cbdc379d37eae8c71f7b266`  
		Last Modified: Thu, 10 Dec 2026 23:40:28 GMT  
		Size: 17.7 KB (17701 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-trixie` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:62869ed8f0f31aa33d94aa986cb66d8a78e3ea1a0a4bf579be4b958a98340a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **369.7 MB (369653031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faca93f2508fd6dedcaeab5e233e71f5dd2ede68582756a360eed7ecfc848c81`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 23:39:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:39:57 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:39:57 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:39:57 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:39:57 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:39:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:39:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:39:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:39:57 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcd0c663f50c599965aa004766dddf5e1c6556f2540af2f331e468ae4f5a7add`  
		Last Modified: Thu, 10 Dec 2026 23:40:44 GMT  
		Size: 9.5 MB (9492443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df59ae7a9fd953543313ad5c82fa2641dd68e2ce616b0c150dc9c3567cc40b3d`  
		Last Modified: Thu, 10 Dec 2026 23:40:50 GMT  
		Size: 330.0 MB (329962182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cef263794078062aafa275a6fe0c903dd946a421a678e165a9077d19ab09a21`  
		Last Modified: Thu, 10 Dec 2026 23:40:44 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:39f560ffb14c6ca530bc588592160a13ca570664a268a9209ceb0aad8bf15323
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2264610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9e62f00f77ddf26911a2ddac48820802783ee3b32148279ad810565de90f3b2`

```dockerfile
```

-	Layers:
	-	`sha256:e463486362dadccb5658a191aab144016a7f16aa21a770002decad6e42ab35af`  
		Last Modified: Thu, 10 Dec 2026 23:40:44 GMT  
		Size: 2.2 MB (2246742 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b9e9921547c17be120d26fbc582518658317ab5f7acaf9a93fee97316fdfd80`  
		Last Modified: Thu, 10 Dec 2026 23:40:44 GMT  
		Size: 17.9 KB (17868 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-trixie` - linux; 386

```console
$ docker pull julia@sha256:b30b5e05593c30a85b1d1fdf21676f819d353deefdec0e7cb5014401519eef5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **284.9 MB (284929673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb065431b2f510f04fb6ea728109e1d182337ce5e000cdbd150db58a889be809`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Thu, 10 Dec 2026 23:39:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:39:45 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:39:45 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:39:45 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:39:45 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:39:45 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:39:45 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:39:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:39:45 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aff2258c68c4f2aa170f7cff9d390cd9efbdfb884997ca583a32cdfcc52021ca`  
		Last Modified: Thu, 10 Dec 2026 23:40:20 GMT  
		Size: 9.3 MB (9337107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a00dda1be3aafa7a1b9327b2ad6fb78639e058b0da6483ffa0b8c9a7be988c15`  
		Last Modified: Thu, 10 Dec 2026 23:40:25 GMT  
		Size: 244.2 MB (244234275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b33019a81a753ec428fb24515ab3cb5f7db16ff329e1ed9424457b59e0ec37`  
		Last Modified: Thu, 10 Dec 2026 23:40:19 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:a1835c63983a6a731965174dc41d102a41719adf38e4f3161fc596f721fc718d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2261190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40d2e3ac41aaf57c88beb3a9c22c6e1e6c0d1592ff86effe4e58e940cbf99cee`

```dockerfile
```

-	Layers:
	-	`sha256:8cd7e6a0967398aaf628742439f614d1d080c3b7c9943a6959950add4233c7e8`  
		Last Modified: Thu, 10 Dec 2026 23:40:20 GMT  
		Size: 2.2 MB (2243543 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:299cdbb2577196b7405d4ccc4a2d49393364cd5fb6945b56fe14649125f46cd6`  
		Last Modified: Thu, 10 Dec 2026 23:40:19 GMT  
		Size: 17.6 KB (17647 bytes)  
		MIME: application/vnd.in-toto+json
