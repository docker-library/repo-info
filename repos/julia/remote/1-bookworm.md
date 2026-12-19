## `julia:1-bookworm`

```console
$ docker pull julia@sha256:e374daa20881d2921e5b8468d32263ae2f0fb9cbede57efee813d5062bd37a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `julia:1-bookworm` - linux; amd64

```console
$ docker pull julia@sha256:5a6a15fee83845601dcf2503463c4c02dcd58bb4f9d79209b89752201fc97709
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.2 MB (340227109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2efa6eb51fe78e844c16524364a53e9f5e900bd09b6fe17192e208b814c304bf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:07 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:15:07 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:07 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:15:07 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:15:07 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:15:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:15:07 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebec0a938e9152a080faa3bae2aeb8f1a0499194b4e34df4b6bb5ba679c6266d`  
		Last Modified: Sat, 19 Dec 2026 02:15:52 GMT  
		Size: 5.5 MB (5543407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57dccba7f609b79f7081478207cd5fcd3c6ddddc25f214adf553fec0d76ca095`  
		Last Modified: Sat, 19 Dec 2026 02:15:58 GMT  
		Size: 306.4 MB (306429549 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ae8218d43365d2c69db40cc5886e41bf12ac65f227e55c06a642692d8796d7`  
		Last Modified: Sat, 19 Dec 2026 02:15:52 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:8157cd181680f78b38fbacd1abab98f58c4d3d81632ee9d329b98d8d2d520b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2604419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f592621fd98a7d39ee36527f85192c18d245ed9e1cc5748c60476659501c313`

```dockerfile
```

-	Layers:
	-	`sha256:e9a51b02b2b55feb7b2d3712b4e480c89073e80b6f11449518888d383458d896`  
		Last Modified: Sat, 19 Dec 2026 02:15:52 GMT  
		Size: 2.6 MB (2587867 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:490ce7aed1a3843292a74425b61f3f6dbba589505128e29092859798f5705a39`  
		Last Modified: Sat, 19 Dec 2026 02:15:52 GMT  
		Size: 16.6 KB (16552 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-bookworm` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:5bfabd7a119b4a5e3b66dbe344a17559e590bf8f021622914a19bf6fe6832cfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.5 MB (363465083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0479b12eef9678587deda1f373e956e22e8cfdc64cb9962214d3aa9d71e7482d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:11 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:16:11 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:11 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:16:11 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:16:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:16:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:16:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:16:11 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5626480407e67a5efc5ef83ea09a034c45adafbabe417ae6a9435fd9f896926d`  
		Last Modified: Sat, 19 Dec 2026 02:17:02 GMT  
		Size: 5.4 MB (5387857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb3010ddc58ecb6f71ff7da8b0af093343a276b4acee33d9123701d48f3b7f84`  
		Last Modified: Sat, 19 Dec 2026 02:17:08 GMT  
		Size: 329.9 MB (329922744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed481aee9ac2c2ca3e05e33e3ab392464b1bf7e4eb49cb6e164dacdc956b3ec2`  
		Last Modified: Sat, 19 Dec 2026 02:17:02 GMT  
		Size: 367.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:c28562e8c38fd0496aa5ca60f737b2ab2c2b6fd0b1b1c17c98587d75e593135a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2603552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e313707d95a57c118cb49e0d4359496232b50b033606a4434f4327385c4a88b`

```dockerfile
```

-	Layers:
	-	`sha256:ee25ec8d8f5e6beb54a2aec53a5ab346c011a6fff68ecd01bcb5c98f5cbeda51`  
		Last Modified: Sat, 19 Dec 2026 02:17:02 GMT  
		Size: 2.6 MB (2586878 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ef0592fda7c1877ddceace3e0cfd889ccf439b537a9d407dc636eb9cfbeb56b`  
		Last Modified: Sat, 19 Dec 2026 02:17:01 GMT  
		Size: 16.7 KB (16674 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-bookworm` - linux; 386

```console
$ docker pull julia@sha256:28a921c14fc08e45560f2227ac94147ebdcf78b9980d28d54197b504c36bed1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **279.1 MB (279136442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69f65639a434846674ca5a2268a50842652aa88a0d21538ede08dba4377109ee`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:14:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:12 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:15:12 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:12 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:15:12 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:15:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:15:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:15:12 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b58cc45680a63a9c6c8abce90edab31a752f7b1ca504868f8fb8976f6af2e7fc`  
		Last Modified: Sat, 19 Dec 2026 02:15:51 GMT  
		Size: 5.7 MB (5701053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa4b784c0af5c66877e4908f6ce17463dabbfed3bb676a8d3a740d89290a9ad4`  
		Last Modified: Sat, 19 Dec 2026 02:15:56 GMT  
		Size: 244.2 MB (244192500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d970a7ca0e0478727e44000ef10d5e961cbe8c2e29dd6492bb90cb9af1ed0a9c`  
		Last Modified: Sat, 19 Dec 2026 02:15:51 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:15531737d4c125d3712cf84ef38ea6c2ee42cb813eb997b0de361899a68c43d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2601429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:004076b7beb80a988bc648d2f0752f3d128488e3af9e3b6d88b2e8441015732c`

```dockerfile
```

-	Layers:
	-	`sha256:647dc14248eaf4a0ffd735e4e8773adaf5cb0c6952657783724a04fd22af449e`  
		Last Modified: Sat, 19 Dec 2026 02:15:51 GMT  
		Size: 2.6 MB (2584909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:84e135da19757cc6743784ffa232a07c48b795d6c3ae91769ec82661fb526781`  
		Last Modified: Sat, 19 Dec 2026 02:15:51 GMT  
		Size: 16.5 KB (16520 bytes)  
		MIME: application/vnd.in-toto+json
