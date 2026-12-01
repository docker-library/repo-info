## `julia:rc-bookworm`

```console
$ docker pull julia@sha256:1aaaac8faf34bebf6f405af6b96f44718ffc2d43266d16e9d895bbcc0b236ed1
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
$ docker pull julia@sha256:aa3349d60e109a1f8ff3faffef3a8addc9ca83e562da9b8b547a7be9633b4265
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **259.0 MB (259041584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fbf14d9efc7c1cea383054cd192c6c63e1cbc554f9f7b38ee8d39ed749a3319`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 01 Dec 2026 18:32:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:32:36 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:32:36 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:32:36 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:32:36 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:32:36 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:32:36 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:32:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:32:36 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee32fbd6ddd08b309034ba3d060f5d3105e5c8503a3b99c54815cf0b9bafb51f`  
		Last Modified: Tue, 01 Dec 2026 18:33:06 GMT  
		Size: 5.5 MB (5543426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0395bef07ac357b54b07ef328fcf0020934656e63242f4c61b7bd960a45ec197`  
		Last Modified: Tue, 01 Dec 2026 18:33:10 GMT  
		Size: 225.2 MB (225249827 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:629c381ca246ab2a937d5c2ddd8408ae1ef9547afdaf4d8c5b6ba61885c2a141`  
		Last Modified: Tue, 01 Dec 2026 18:33:06 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:ab26700c2004608a00ba95dce07fac31ac1291505a35b08c771b2aea236cb6af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2589077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08b5b2b6e2fc92ca894e8b86747c2dc5d4b6546408e2a1e80ec276d6d668a6be`

```dockerfile
```

-	Layers:
	-	`sha256:4e4ed51d561004e1fe1e8c717d0c1b0781ecb93089c618fe1dc27f446e532e14`  
		Last Modified: Tue, 01 Dec 2026 18:33:06 GMT  
		Size: 2.6 MB (2572750 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63036346bcc0ef30df37760a93f0964b305a5b3722779e527ed0cef259d1e05d`  
		Last Modified: Tue, 01 Dec 2026 18:33:06 GMT  
		Size: 16.3 KB (16327 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:b93357070e5dde20a6a6214d53b38a8c0b4baeea8f392cf5bfd7d017e1a094db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **270.8 MB (270821397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a053c3a7468db4f49ddeaf648e10b95e696abb238b69e8b1610353ee5076b2b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 01 Dec 2026 18:32:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:15 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:33:15 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:33:15 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:33:15 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:33:15 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:33:15 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:33:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:33:15 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0e1b482bdaf82d1a716dc6ce1cb49c94e791d5d00194195e58565cdd8de0338`  
		Last Modified: Tue, 01 Dec 2026 18:33:46 GMT  
		Size: 5.4 MB (5387912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a2e85bb711c4b10c41488780a3a71c8db11f62cc2165d7836aab2863f1fbf3`  
		Last Modified: Tue, 01 Dec 2026 18:33:51 GMT  
		Size: 237.3 MB (237288810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5861149ff388b3441f662245b9d00cd6d4a0cc4fcbd94257f57bd6aac2c85e`  
		Last Modified: Tue, 01 Dec 2026 18:33:45 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:765a19a80fc96079187b224d3a6ca7556abfc3a47d1146069ca5a1ab1d88bf67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2589447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fe85338f48c318024f8c2d768fd686bcfa004dcaa31d4e4986675a9705a908b`

```dockerfile
```

-	Layers:
	-	`sha256:9713b0c69a1cf23d568f3f5d044cfe3fe266762a3c3490e1bdcbb63274124c57`  
		Last Modified: Tue, 01 Dec 2026 18:33:46 GMT  
		Size: 2.6 MB (2573013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:007f3e6847d6c0f67b8a699d15d6fc1ab62258e859b46b5145e750510222935f`  
		Last Modified: Tue, 01 Dec 2026 18:33:46 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-bookworm` - linux; 386

```console
$ docker pull julia@sha256:abb1b2891b5c6e0a4ee9e7746b6559d2798b8e0add8eceb590c8146bdd67d9be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.1 MB (225114621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d624954d5f146eba29ff73ea1a07d08100c79fa5843b5eadd84c8de54f2a281f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 01 Dec 2026 18:31:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:32:02 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:32:02 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:32:02 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:32:02 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:32:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:32:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:32:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:32:02 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59cb351ccf15e279ba0e045bbc2ff6ab662fc7e821e3cfad89be12a4fa6bb6b3`  
		Last Modified: Tue, 01 Dec 2026 18:32:29 GMT  
		Size: 5.7 MB (5701094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a55ff97179840da45694e352f685974cc293c000412727728a3cca5fdd4c07b`  
		Last Modified: Tue, 01 Dec 2026 18:32:33 GMT  
		Size: 190.2 MB (190173947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e07936120b7d5c963a7b2c2d15460602e6a2c1d6a331bd502a297569d424889`  
		Last Modified: Tue, 01 Dec 2026 18:32:29 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-bookworm` - unknown; unknown

```console
$ docker pull julia@sha256:4df18bfe03ab42fea9fcd925abe3d2bc0b3e814a9e783d3dac838577059080d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2586200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e34701d795daf419b095f92fc2471eeeb2a562b24ba39368ce0051355b3f26a4`

```dockerfile
```

-	Layers:
	-	`sha256:d90691cd09f9aec308de6e9ecd94530e621ef43185eee5cd3abe322470c2ab15`  
		Last Modified: Tue, 01 Dec 2026 18:32:29 GMT  
		Size: 2.6 MB (2569902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8f12c37c273c4d524d5345f69e5abb6e1185db692ebc6c43e20ec6ca8050bfa`  
		Last Modified: Tue, 01 Dec 2026 18:32:29 GMT  
		Size: 16.3 KB (16298 bytes)  
		MIME: application/vnd.in-toto+json
