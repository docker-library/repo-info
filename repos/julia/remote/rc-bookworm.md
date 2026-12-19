## `julia:rc-bookworm`

```console
$ docker pull julia@sha256:9a4871a713b4e972e581f9ce5b9b28f5642c3e735d535131ef76bdbad6536612
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `julia:rc-bookworm` - linux; amd64

```console
$ docker pull julia@sha256:3b4914548a56191a74ff05125848b1e11685d7743f77c1e9da3542957adc58db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.0 MB (259047502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c4aa1e59b905673a4eeb98170b9b3e8d8b7fe0987864716ec358dcacfc142ce`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:17:10 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:17:10 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:17:10 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:17:10 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:17:10 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:17:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:17:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:10 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b2c549653300e46fbea4ec95d70725232f55a02a62ead9ae6179d504ec07459`  
		Last Modified: Sat, 19 Dec 2026 02:17:45 GMT  
		Size: 5.5 MB (5543450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23d174cf2458ee663c1e9aa8fa3dd1189107bd3d47d9daa089093e5cc0fc4a91`  
		Last Modified: Sat, 19 Dec 2026 02:17:49 GMT  
		Size: 225.2 MB (225249901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52136b311c27354820327ce96f1bce3dc112dc06c44b34724379314fe39d265e`  
		Last Modified: Sat, 19 Dec 2026 02:17:44 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:9dfbc42acff2ae42c41d06e52cb13249152f50bc0711a9ad98646c285f8bc313
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2602650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d266e835ceedf34f99721e86be9c2f64d5ead323d8da57b2e354810c1c59ebe0`

```dockerfile
```

-	Layers:
	-	`sha256:58e1d160fca8a3a9e82443ecb33b9350fd93310757a27f060098a3c555d39fac`  
		Last Modified: Sat, 19 Dec 2026 02:17:45 GMT  
		Size: 2.6 MB (2586323 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e8249f77b49c94f099bc9dfa2ded0f1d97548472bf5e92f01c98b5fbd5943ab9`  
		Last Modified: Sat, 19 Dec 2026 02:17:44 GMT  
		Size: 16.3 KB (16327 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:91b397bdafd3ddc53705eb70b7cf5207fff3061528e40c865550b7e3250ffcfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **270.8 MB (270831139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b61c8181ee685e66a606ddfc8d7b3eb47784609dc96c258e343c6856da2e039e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:17:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:17:36 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:17:36 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:17:36 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:17:36 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:17:36 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:17:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:17:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:36 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7f82aecf531e3f0ace4caf1f30488413e6f101ea59edc7cbd229301c9ccf244`  
		Last Modified: Sat, 19 Dec 2026 02:18:13 GMT  
		Size: 5.4 MB (5387817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56448d7c21efce5dea8fef777d98e4703824e10daa38387070d4c68a5b29a8d8`  
		Last Modified: Sat, 19 Dec 2026 02:18:17 GMT  
		Size: 237.3 MB (237288838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1881ee06c81cd67c6ad12ee325c67806f6301c265d686224fa7cacefd5551730`  
		Last Modified: Sat, 19 Dec 2026 02:18:12 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:f17e94e34c88d361b11a44db47b91473e7b01e6578e89de854a5380f9aee0fb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2603020 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0523309646b7026705b5a9355b9e0631261530a46eae036b77f7d349208fbb28`

```dockerfile
```

-	Layers:
	-	`sha256:8b7d9afdcec44dcc7d9f799fbcb01271864f4b125193c67a21462b077c5b51af`  
		Last Modified: Sat, 19 Dec 2026 02:18:12 GMT  
		Size: 2.6 MB (2586586 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb0095e29214bd32211eb3d939f3565337efd7b5ecbb32ca302fcad2dc765de0`  
		Last Modified: Sat, 19 Dec 2026 02:18:12 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; 386

```console
$ docker pull julia@sha256:7c7bfafb53348675dd3a3403b3834559676a8d46a79d7d34e6988d3b3a931448
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.1 MB (225118007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4ed62101d2a08d2db7193494406d9bf83a2509d2ccaf4c58f4f6671d667d059`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:33 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:15:33 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:33 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:15:33 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:15:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:15:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:15:33 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ef3022fe4fd656c139fd75ab6b43b7b53d98e2e8353f3d0f5be81209d97e657`  
		Last Modified: Sat, 19 Dec 2026 02:16:04 GMT  
		Size: 5.7 MB (5701078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f2dbc0cf19c99df5897b491973c20e829f6c2df5156f8b4bbbcf947906ddd7`  
		Last Modified: Sat, 19 Dec 2026 02:16:08 GMT  
		Size: 190.2 MB (190174041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:391c446f6fdbd1c3585da22989226e0c77562800b3b22884dafa9f62b7dbda91`  
		Last Modified: Sat, 19 Dec 2026 02:16:04 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:f96f302d709c0483ca2bff224981757025f2a563fc07de791eceaa52cd65fc7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2599668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1d4f7ff2122660e775b42bb88c500d6017a5e5338c7cd4e21c55ea2797e678b`

```dockerfile
```

-	Layers:
	-	`sha256:56b624e715c63cb1a2dd11c14f09eac63374d024b24a845d686b42f8d75610d6`  
		Last Modified: Sat, 19 Dec 2026 02:16:05 GMT  
		Size: 2.6 MB (2583370 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11ab39ca3fe46d1515226d77831aec7a8def2c413b0b4e94b8debb3dff4369e8`  
		Last Modified: Sat, 19 Dec 2026 02:16:04 GMT  
		Size: 16.3 KB (16298 bytes)  
		MIME: application/vnd.in-toto+json
