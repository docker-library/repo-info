## `julia:1-bookworm`

```console
$ docker pull julia@sha256:2f52c09bb3c7e8a5012ef55396c0279814554aadae002497c6634107e3d5bf91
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
$ docker pull julia@sha256:2b510fcb99f46ad6879411b5077e373c5e835ef5c89eacf6fe6091e56d2cd9dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.2 MB (340221244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab8b06bfad756fd67528d22d05858941f6fdf27a8b82465d9acf0bbbbdda5551`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Thu, 10 Dec 2026 23:41:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:41:38 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:41:38 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:41:38 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:41:38 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:41:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:41:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:41:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:41:38 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb734f20f9ca9161ae54bf9d0d84682838d14898a485c34a03bc075681d97b1f`  
		Last Modified: Thu, 10 Dec 2026 23:42:25 GMT  
		Size: 5.5 MB (5543413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96762f7055b98a2f8182daff4eff4db8fb9f231c5b3fe0b6f81ac8300caa2d20`  
		Last Modified: Thu, 10 Dec 2026 23:42:31 GMT  
		Size: 306.4 MB (306429501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c31650ef8d768f1b22269259bb8eb69699fb68230e28dda0ef1d9d317c2c989`  
		Last Modified: Thu, 10 Dec 2026 23:42:25 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:5b521c4136bdb586bf810deeef93c4a5105f6c70c36a10eb585a8581b1440b84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2589585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78863c237cab51a36b4cf46c7be18b47f1ac1b7b7c44a46b6d9d64971f66c0e9`

```dockerfile
```

-	Layers:
	-	`sha256:6de0d5803ee17cc173a02a537039e6fae2385b958281e0104bc8b1d661e97adf`  
		Last Modified: Thu, 10 Dec 2026 23:42:25 GMT  
		Size: 2.6 MB (2573030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3806d4e4512f08a9dbc02fc17171fd8c4adf698a3b7a22b7759bf237c380493`  
		Last Modified: Thu, 10 Dec 2026 23:42:25 GMT  
		Size: 16.6 KB (16555 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-bookworm` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:ca899e0d8ddbbd66976eb146ae26bcef60a8b05fe325bf1fe99db881b994fe61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.5 MB (363455190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10de8e784ad33fd50c9cc543b6b7cc8b6d5bccfe7f0a349d06c63f23b7283655`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Thu, 10 Dec 2026 23:41:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:41:57 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:41:57 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:41:57 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:41:57 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:41:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:41:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:41:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:41:57 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d63c52ffdb7c8a08b894bc20f7f533468c82f82583deb95e9b1f06b02f92b28d`  
		Last Modified: Thu, 10 Dec 2026 23:42:44 GMT  
		Size: 5.4 MB (5387817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1367447ffd307ea390fac65c16883814f16b4064ea0863b222df6f36ed442e2a`  
		Last Modified: Thu, 10 Dec 2026 23:42:50 GMT  
		Size: 329.9 MB (329922695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:201357645f1ddcbf57e782064b59162285ab9a506f5e3eee7476735b4d9ab905`  
		Last Modified: Thu, 10 Dec 2026 23:42:44 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:0f01e89e64cc1d08716419b6ba21efbe823b37a4d8edf4d647ee039987381f65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2589979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7919e4bc47dc925e344fc097cdeba7e40dfcc2a8db3319a00f33dd054a5a7723`

```dockerfile
```

-	Layers:
	-	`sha256:bcef872ef667dfd680eca50ee0bdbf147a59e3c9563ab2bbdbfa758f7b77f075`  
		Last Modified: Thu, 10 Dec 2026 23:42:44 GMT  
		Size: 2.6 MB (2573305 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2da609675e53f431b4cd652419495d391d4c5398ef632c0dab1f0f2caa5112c`  
		Last Modified: Thu, 10 Dec 2026 23:42:43 GMT  
		Size: 16.7 KB (16674 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:1-bookworm` - linux; 386

```console
$ docker pull julia@sha256:8b01d8872869d29801e281ee2cfe5dd5f83e50cf3d6dc7c16b5c4ed75cbd21be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **279.1 MB (279133145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fee537d30d984a5c84a8af56b7750f544e888685794aa113521fa9561323b6e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Thu, 10 Dec 2026 23:40:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:40:58 GMT
ENV JULIA_PATH=/usr/local/julia
# Thu, 10 Dec 2026 23:40:58 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 23:40:58 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Thu, 10 Dec 2026 23:40:58 GMT
ENV JULIA_VERSION=1.13.5
# Thu, 10 Dec 2026 23:40:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Thu, 10 Dec 2026 23:40:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:40:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:40:58 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2f575779958dfc3382c53ecb0019d2a3a26783d255c57ac3161611d377c346c`  
		Last Modified: Thu, 10 Dec 2026 23:41:32 GMT  
		Size: 5.7 MB (5701065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce88cf29a9eb313d7823eae17bd5209323e25f2b4650d8f57726ac16ae1b9da4`  
		Last Modified: Thu, 10 Dec 2026 23:41:38 GMT  
		Size: 244.2 MB (244192495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7028a0eea9501f499f05b68429e60e3f1b7607145f774382c6d928b134bd3f73`  
		Last Modified: Thu, 10 Dec 2026 23:41:32 GMT  
		Size: 373.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:1-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:94f24b885a5ef2b00eea5725650f811198fdadb2672beb041fa3e11e210fa1cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2586698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d383f2b125fd9143341acc3cb35590d61c4c61b95f6941c5e5588105d1b90e34`

```dockerfile
```

-	Layers:
	-	`sha256:952dc880eda79cbc099569e81f542e38c37edf641c8f1b58f5fc53881d9535ed`  
		Last Modified: Thu, 10 Dec 2026 23:41:32 GMT  
		Size: 2.6 MB (2570177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1662a7f1e830f02e1f854692649ed511683417124cb821b2b530d23e66f95503`  
		Last Modified: Thu, 10 Dec 2026 23:41:32 GMT  
		Size: 16.5 KB (16521 bytes)  
		MIME: application/vnd.in-toto+json
