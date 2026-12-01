## `julia:rc`

```console
$ docker pull julia@sha256:89b6ddd2a8d2ba3315d62f42738f07bc07fea1cd9411d6fd4edd01fcb0fadf85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `julia:rc` - linux; amd64

```console
$ docker pull julia@sha256:399b07f0a5e8a784900064c8329f4073230fffca149c66fa33ac7a1e16d54711
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **261.4 MB (261373985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24328a349e9f7a0bec923eda85f4611ff6b63a175d927e09d9a0c576b8d6f312`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:32:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:32:32 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:32:32 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:32:32 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:32:32 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:32:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:32:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:32:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:32:32 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09a93299ee5f7fbeb99e31ac6058fc9f0a8dad48c3dca5d92d389ae13a122499`  
		Last Modified: Tue, 01 Dec 2026 18:33:04 GMT  
		Size: 6.2 MB (6248428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9a2ef6c76ee82202d134fd076b557a26a36657392f108ce0ae9fca0bf9abba`  
		Last Modified: Tue, 01 Dec 2026 18:33:09 GMT  
		Size: 225.3 MB (225283006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cfb9d93a3410c9a750622b3438bf56813b7fb957b2927064f0282790642d36`  
		Last Modified: Tue, 01 Dec 2026 18:33:04 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:26ced77db8e4811873a46e6173d393c9db9cc742781689910c207b5647b10de2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2263061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eababe471fa4817b13720332854d5ce8673b4ea780aa5deb4cf63eef19c2904b`

```dockerfile
```

-	Layers:
	-	`sha256:73a370665b8890b8bf2e3c3273e17c673cf836dfd9f621388c282b623b3959af`  
		Last Modified: Tue, 01 Dec 2026 18:33:04 GMT  
		Size: 2.2 MB (2245860 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50b2ef74dc29fbfce366e8cbfe277945cd2cbb9d77aa9e73b4b9530f57ca2bf9`  
		Last Modified: Tue, 01 Dec 2026 18:33:04 GMT  
		Size: 17.2 KB (17201 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:4838e9af75c9b4cbe5bd47a2503bc7337ffb4fe136b0f4a65cdf2c8f47b4794a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273671993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae0224b2dabe746eaf6dad562e608d66c4001489add356d06c9e019768e4c334`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:32:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:14 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:33:14 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:33:14 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:33:14 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:33:14 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:33:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:33:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:33:14 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b6e46276716217368f9ff937c98c28b99441ec6bf6d2b9d6c47a7b077c058e`  
		Last Modified: Tue, 01 Dec 2026 18:33:45 GMT  
		Size: 6.2 MB (6154643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:962442d691beaf44845feec7319e4fb5cd48d33247f47c304e3dbaa257defb54`  
		Last Modified: Tue, 01 Dec 2026 18:33:49 GMT  
		Size: 237.3 MB (237318949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813324e2b3da7b4ff206e5ab39194b5e1429ed3ba9313a52c3831449eeab72a1`  
		Last Modified: Tue, 01 Dec 2026 18:33:45 GMT  
		Size: 367.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:5c771ac563daec53e6eec5c8f938ca946cbe299ebf0b6da4d1b568fbc5a9b51d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2263504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccfe0a604bede006cec1d6519c528748f44d150bd1556c8fd0f85130d97aa3c2`

```dockerfile
```

-	Layers:
	-	`sha256:5caa6ec32bd95a37e5116331a992e93942821be927d36d7bd901e0df4bad171b`  
		Last Modified: Tue, 01 Dec 2026 18:33:45 GMT  
		Size: 2.2 MB (2246160 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eddb6aa67e7c088bbd0d6f8fc3f96375e225072a5606ca2e22d7988b3eb56ac9`  
		Last Modified: Tue, 01 Dec 2026 18:33:45 GMT  
		Size: 17.3 KB (17344 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - linux; 386

```console
$ docker pull julia@sha256:af1b35dc7a25b415358dbb8b2bfe1f62006d11f8a50ed08cac7abb94f03c3277
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.0 MB (228000454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffea0ae6d57f9c304483adb396712c1fceb9ca9520910f57d5d30c8b558873d2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 01 Dec 2026 18:30:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:30:58 GMT
ENV JULIA_PATH=/usr/local/julia
# Tue, 01 Dec 2026 18:30:58 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:30:58 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Tue, 01 Dec 2026 18:30:58 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:30:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-beta2-linux-x86_64.tar.gz'; 			sha256='6f92c296e1f55745fdaadbaf593206ae3d39cf986843a7153a314498257fcc4a'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-beta2-linux-i686.tar.gz'; 			sha256='d67d8b8493b8d2270d74d3bba3aff45769ecc0520c78fa55299a96700260ecf9'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-beta2-linux-aarch64.tar.gz'; 			sha256='07e417f14c84b2c327eb393e32c7f117a981163daf86c8d942060e65a0a30fe2'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Tue, 01 Dec 2026 18:30:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 01 Dec 2026 18:30:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 01 Dec 2026 18:30:58 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c17fbd2cc069fbc8c75ff593f8d9978004f9ef89692d505d69406b9513ac51c0`  
		Last Modified: Tue, 01 Dec 2026 18:31:25 GMT  
		Size: 6.4 MB (6433088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:741dc135f549c3f07397fa7713c9ca9cbd102f3f6c008a29bdb7d3fe130736bd`  
		Last Modified: Tue, 01 Dec 2026 18:31:29 GMT  
		Size: 190.2 MB (190209078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e58b7cdb54de53615134732fd36bf37801c31fffafe7dbae8917485e36329a4`  
		Last Modified: Tue, 01 Dec 2026 18:31:25 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:a730183ba1661420c13b1a2ebc0fc7ba9cda103484f2b228fbd3b3a4fe9ba374
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2260152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f8f8f7e47e27331f6917b92643f61aca4d2f0449ab99e3b16390935686e16a9`

```dockerfile
```

-	Layers:
	-	`sha256:466855a6b27f05d35ba4d9cdd91c623d3c5ca671710a8f2f80cad9ff60dd0a6c`  
		Last Modified: Tue, 01 Dec 2026 18:31:25 GMT  
		Size: 2.2 MB (2242995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f74416c43031a111ac3d8a6e3f87e771144d70b8e585bce2b2ac1f166cfd411`  
		Last Modified: Tue, 01 Dec 2026 18:31:25 GMT  
		Size: 17.2 KB (17157 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - windows version 10.0.26100.33828; amd64

```console
$ docker pull julia@sha256:1f0e91982667f11c45243e6672defb7c146f4faf0ed5e20a76727ff2c0a29800
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2633179750 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f19a8ce14bdc5a296809296661941d0b0aab42ee0ebed4bfb40af3f64bae8f3`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Tue, 01 Dec 2026 18:33:49 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 01 Dec 2026 18:33:50 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:33:51 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 01 Dec 2026 18:33:53 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 01 Dec 2026 18:36:06 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 01 Dec 2026 18:36:06 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:99155d519426be0620dd367f2d558307f35632abb7c86bfbe76e364fe953f773`  
		Last Modified: Tue, 01 Dec 2026 18:36:18 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:751a9a86977bec9e736d7d36f3e55a4d1add81c4d6285cc12e1103f12d6abba3`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:65e58aa7a0e54ee859e3c3bffceda4c018c552cb93c4dc1cae11e674e015263b`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3dd2ac62b1d605cf30b2d0f6ee94a1bb7e68fffa06e5c5048d5b7fc5b1122c92`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bedda4e8b6e81324f7e1231b14a9a2ea8e16297bc350d841d6e5833737c6aff6`  
		Last Modified: Tue, 01 Dec 2026 18:36:44 GMT  
		Size: 226.1 MB (226105590 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac5dde9367cc4a361dc1d581291d0e913ae414765bedac521a017f10dc81d9ea`  
		Last Modified: Tue, 01 Dec 2026 18:36:16 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:rc` - windows version 10.0.20348.5873; amd64

```console
$ docker pull julia@sha256:bd049bc4d81bced04e796d5a1e1ee8df8ed89d52d25acd38ca6bcc99808ffb6b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2472146787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89c61d7e045bf9bb65bd0e96a8d3d17df8e5266011e9fd86237bddd50285d8ec`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Tue, 01 Dec 2026 18:34:33 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 01 Dec 2026 18:34:35 GMT
ENV JULIA_VERSION=1.14.0-beta2
# Tue, 01 Dec 2026 18:34:36 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-beta2-win64.exe
# Tue, 01 Dec 2026 18:34:38 GMT
ENV JULIA_SHA256=edcd1f217b2adfd2d4002e9d8440cd64373ef13f198e66c716506a20a31956b7
# Tue, 01 Dec 2026 18:38:08 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Tue, 01 Dec 2026 18:38:08 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6f641301bdf4d4b18ce93ed9c550ed6f92fd6799faadcbdcd307057fcefc8878`  
		Last Modified: Tue, 01 Dec 2026 18:38:15 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5af35eec23f15f639a6277bd3e56c1f18ee4eb3795023f86aac35881b0d66c3`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:06972c7f1c7b30500a893ab3630315f058e59c0f71b4749564289059957ed0db`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:72ef1a3d09766a759f4d8279d95796a2cab0b29e17b67e9166d6dfef1ac8c0be`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2754ed93bc312bae043d59f04ce59cee59bd461e6124fc692b9ab99be4a777aa`  
		Last Modified: Tue, 01 Dec 2026 18:38:40 GMT  
		Size: 226.0 MB (226049502 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:864426ad1290fd46baabbfcd10661c82384109a66cdeb2ca1ab7b30c9f860c3f`  
		Last Modified: Tue, 01 Dec 2026 18:38:13 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
