## `julia:rc-trixie`

```console
$ docker pull julia@sha256:7ae253eabaef3b23a43bf07dc7bbf826f2a4a98bba2302966e45323a45cedb1c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `julia:rc-trixie` - linux; amd64

```console
$ docker pull julia@sha256:265eb577e998b971ce1d9fbfeb1eb8d8310789c749892174b594d39adc9384b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **261.5 MB (261464864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de789be4e39d92dd3af349d3fe9654914435a7f173f8b5e4e32690e44d1c3c6e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:52 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:16:52 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:52 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:16:52 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:16:52 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:16:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:16:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:16:52 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915d1a2b343426b1e7a4abf096127cd93d33bbcbdd4467cdc1ddf42eae54e08a`  
		Last Modified: Sat, 19 Dec 2026 02:15:56 GMT  
		Size: 6.3 MB (6251646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec0ae8efb8d2a1fd04a6bdada136eb929af239a0d3854ef5be3b11e79cc7353`  
		Last Modified: Sat, 19 Dec 2026 02:17:34 GMT  
		Size: 225.3 MB (225283034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e51db7fe3e4f34a76c8473a9b04bad5c8dfa79b29b4cdab213496726750a0e94`  
		Last Modified: Sat, 19 Dec 2026 02:17:28 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:2b46eee6dc7fccce2d0f1c34bae3c09bba175384a3bb66d7c48c529c7c014cb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:728e77986f0c52a11a3f40edda7f90d344f96513d9af593dcba6c8fe13a99f80`

```dockerfile
```

-	Layers:
	-	`sha256:d2f19c17dc82727c9126fb3443dfa65f471daf9b0880b435b448801b20e7e163`  
		Last Modified: Sat, 19 Dec 2026 02:17:28 GMT  
		Size: 2.3 MB (2259025 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b7d4bd7c5be5aa64d491cf756cb92cd50ac06526bb893ecd3d553a2293bcfb8`  
		Last Modified: Sat, 19 Dec 2026 02:17:28 GMT  
		Size: 17.2 KB (17200 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-trixie` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:8d7cc82ff36c49e2df370978995b85060da7e4a44ef41cf489b9d7bca770fd03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273761887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49a5ccb761ac0bc766422b7189baacc44230a916ec573059243ed9ec029f5e7d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:16:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:17:23 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:17:23 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:17:23 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:17:23 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:17:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:17:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:17:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:17:23 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b88a9e116047e78b67d2d15ddf7df32cfdc4334a0f3d76cebae9705f9d403553`  
		Last Modified: Sat, 19 Dec 2026 02:16:56 GMT  
		Size: 6.2 MB (6158291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:912f1de9a4972a03aa09381b3b2232250990ac846e30705e50633cefce2f194e`  
		Last Modified: Sat, 19 Dec 2026 02:18:03 GMT  
		Size: 237.3 MB (237318934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:049494a5c5f2748fcbaac5902292542d03557bb73facf0ca65c89caf4b0134c0`  
		Last Modified: Sat, 19 Dec 2026 02:17:58 GMT  
		Size: 371.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:9a6d715aa5bd0301ad7075f118e413c159b5efbcd90f0ae101511f1292642334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af0bf84ac0434913e18258e0b113522d2777d131ba59e8e38fd0ae4ab4c1ecf6`

```dockerfile
```

-	Layers:
	-	`sha256:027c9ca9ec3802e67fc455945ade4df14bed4e880e8248ba0fbfddc6618cac51`  
		Last Modified: Sat, 19 Dec 2026 02:17:58 GMT  
		Size: 2.3 MB (2259353 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2202c4364770770e8505ad5010a95b3615b2746bb4c9026c6e88ad9dc9e0ccb5`  
		Last Modified: Sat, 19 Dec 2026 02:17:58 GMT  
		Size: 17.3 KB (17344 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc-trixie` - linux; 386

```console
$ docker pull julia@sha256:1ca7e55b5f450a256bd554eebeeb453128b9153cef00da73bf51f24f4e22989c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.1 MB (228091179 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ef43fadd19e8fae4816a332c4220e91cfd5f7c41d5e8a73d9bf952b88532b33`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:13:28 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:13:28 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:13:28 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:13:28 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Sat, 19 Dec 2026 02:13:28 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:13:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:28 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78cb7bf5cfcb35b3b1451c579d216a7af265362c9c148d93dfef01275575b8a4`  
		Last Modified: Sat, 19 Dec 2026 02:14:00 GMT  
		Size: 6.4 MB (6436629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d86e48bc772d9fe072721718ea74a497853016f5cc736fbc05affd605fe820f`  
		Last Modified: Sat, 19 Dec 2026 02:14:04 GMT  
		Size: 190.2 MB (190209116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f13a42a627db4ec517cfa77d4b8cfc99ee33db9c1943e052cd2c2f03fb1052`  
		Last Modified: Sat, 19 Dec 2026 02:14:00 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc-trixie` - unknown; unknown

```console
$ docker pull julia@sha256:e879883d59201ece8851824afb222fb4d07c20a7c6a4c9d6c64cb55ceea2ffd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2273212 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f7ae5570a8e4dfcd07884426c7ab8b7a5741a69f8afbf479f52ff69bcfe92a7`

```dockerfile
```

-	Layers:
	-	`sha256:a5d48852546057272cc2d647ff07c7e5550d7d471cc8919e599ce26132dd295c`  
		Last Modified: Sat, 19 Dec 2026 02:14:00 GMT  
		Size: 2.3 MB (2256055 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2798dad9db64564c3e88c9eb13b50d85d969fa9d3ba4e339acb21f4eba7505f5`  
		Last Modified: Sat, 19 Dec 2026 02:13:59 GMT  
		Size: 17.2 KB (17157 bytes)  
		MIME: application/vnd.in-toto+json
