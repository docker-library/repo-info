## `julia:latest`

```console
$ docker pull julia@sha256:5bf17f4ddabeb003c4b0405137052fe203daac400cf7b8591f3a4a700936343e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `julia:latest` - linux; amd64

```console
$ docker pull julia@sha256:acaf16f0f0f4fcb60f4fbde993d3fdbc0c1faab8d6948b5fb4c9ec7df0cd6fda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.6 MB (342639119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3604e1221df91755b781345aa6cec08b45d57426e325a88bf0288a34bc7a903`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:06 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:15:06 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:06 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:15:06 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:15:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:15:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:15:06 GMT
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
	-	`sha256:07325c57393444350228f534ff60d82c78a5145733b519535502ccb8c496a78b`  
		Last Modified: Sat, 19 Dec 2026 02:16:01 GMT  
		Size: 306.5 MB (306457286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91dbcf8df2870b720808cc85850befbc097e596f2578199c6772fc8fca7841bc`  
		Last Modified: Sat, 19 Dec 2026 02:15:56 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:latest` - unknown; unknown

```console
$ docker pull julia@sha256:aeed4e13469b105b8374741eecd11f8206e8f37150851539fcab8fead3087c9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2278542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eee117eb95e3fc8191a4afee566af705412c2707e2945981a746c0ba8b6e29b`

```dockerfile
```

-	Layers:
	-	`sha256:ba4a1af321b4ab6a08b5a472866fa076de719211395e52651c30159d3753952f`  
		Last Modified: Sat, 19 Dec 2026 02:15:56 GMT  
		Size: 2.3 MB (2260841 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3a0effdb344713976f63b1712feae0cb564320e5af1caa23d5092f1c7371f119`  
		Last Modified: Sat, 19 Dec 2026 02:15:55 GMT  
		Size: 17.7 KB (17701 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:latest` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:65db70e667283d89a34de873fec6493f9a6edf273248ed2dc326b298c306cf6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **366.4 MB (366404976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0dbb5255cb5cd985f424964ac88fcf8f86ba250c04e372b7480353b8eaddd3e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:33 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:14:56 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:14:56 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:14:56 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:14:56 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:14:56 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:14:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:14:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:14:56 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25b420d513b120d5b156a6690c2e59a081b88c933b970662754ef9166d86272d`  
		Last Modified: Sat, 19 Dec 2026 02:15:48 GMT  
		Size: 6.2 MB (6158249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d61f13c2ed90fd26a2996389de7842705ec5be54136aa1cad2c7a7e4de8a8882`  
		Last Modified: Sat, 19 Dec 2026 02:15:54 GMT  
		Size: 330.0 MB (329962070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e186802838bd6db84fd74ae6dabb317f8977feb48445c6138e0bbe25ba490a4c`  
		Last Modified: Sat, 19 Dec 2026 02:15:47 GMT  
		Size: 366.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:latest` - unknown; unknown

```console
$ docker pull julia@sha256:301cef31d3c560b840efbe391bcd00bc1f82ed5ba9c915dd0ce11e5cf77b14ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2277797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70326dcc8df973c6524ead3d0f6e7f29be6d0fd87fd595cffff355e4d6d8d122`

```dockerfile
```

-	Layers:
	-	`sha256:e8b64075e193dd3499eb508ba8ed4c63436c6d345e4ff6c76900f086808bb93b`  
		Last Modified: Sat, 19 Dec 2026 02:15:47 GMT  
		Size: 2.3 MB (2259929 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb559dd9f2cfb663e583792a48dbef48ae9ef974c912d8dfa31b3e6124583f1f`  
		Last Modified: Sat, 19 Dec 2026 02:15:47 GMT  
		Size: 17.9 KB (17868 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:latest` - linux; 386

```console
$ docker pull julia@sha256:d374f09681ac31baa3a5c6f8a15bf76970c714f8f6ce9fe3e5a31a5d863c2a90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **282.1 MB (282116071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e890679c0b07aceea608aa7f81a3c966ca090ddb2cce024de97ad094bc7755e1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:14:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:09 GMT
ENV JULIA_PATH=/usr/local/julia
# Sat, 19 Dec 2026 02:15:09 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:09 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Sat, 19 Dec 2026 02:15:09 GMT
ENV JULIA_VERSION=1.13.5
# Sat, 19 Dec 2026 02:15:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.13/julia-1.13.5-linux-x86_64.tar.gz'; 			sha256='3e43b510e4174d2cf711d181eeb6980f87116224eac9d8c9a0ec21d6ec8acad1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.13/julia-1.13.5-linux-i686.tar.gz'; 			sha256='7abf934536f59b85cab5644dd7ea3631edd1419217b9cb5a5505c5a9d53161e5'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.13/julia-1.13.5-linux-aarch64.tar.gz'; 			sha256='eba63bd364782ad96fe27444ca9ae2b04f5d09d0fb81dd750404c5176929a21d'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Sat, 19 Dec 2026 02:15:09 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:15:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:15:09 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9ac8ecfff224f3e55a7179b86b876bc3b3e031b1444a502e12e0021ee464482`  
		Last Modified: Sat, 19 Dec 2026 02:15:45 GMT  
		Size: 6.4 MB (6436591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1c782d4b1dd1d09127839be825ed4be9604a47fa2ef87df97413ce896775664`  
		Last Modified: Sat, 19 Dec 2026 02:15:49 GMT  
		Size: 244.2 MB (244234043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8a5329fcd7a549a4dad1fc1a669f44051e2707ed6ed0793bfdaf66d1446e0f6`  
		Last Modified: Sat, 19 Dec 2026 02:15:44 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:latest` - unknown; unknown

```console
$ docker pull julia@sha256:60c699443b01a7257f3b488492f6db497a8cad4a03cb6a27b811f0a9dc9b01e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2275508 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4591e82a234785cf7595fbc95e81f03ddac5bf21b60443f0926377c4dcafa2d6`

```dockerfile
```

-	Layers:
	-	`sha256:c48f197c16d60fd3b69063b21c6f993d2a3f6ed01749c05d7c997e06dfe90dc5`  
		Last Modified: Sat, 19 Dec 2026 02:15:44 GMT  
		Size: 2.3 MB (2257861 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bcb3360c4dc43e773e8cca7edea199b25dc9c9935ef6f6f22f823a479f3d7651`  
		Last Modified: Sat, 19 Dec 2026 02:15:44 GMT  
		Size: 17.6 KB (17647 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:latest` - windows version 10.0.26100.34034; amd64

```console
$ docker pull julia@sha256:dbcf3cf4bba9f00245163f7fd56d57b68b5792e02d9d8405abab3404ebe16f23
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 GB (2727458402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71677a08731d7074ae5033318f2f3760aade2fdeec16123340cc070719d5f153`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:07 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:09 GMT
ENV JULIA_VERSION=1.13.5
# Fri, 11 Dec 2026 00:35:09 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.5-win64.exe
# Fri, 11 Dec 2026 00:35:10 GMT
ENV JULIA_SHA256=5be4c264a4e0da3602907d4981602acb16fec03708224411e1a3699762b99df8
# Fri, 11 Dec 2026 00:36:32 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:36:33 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a7faddcced5aa6e4921f779be01ab31c6e2c2e5ec2c09ebe7de5bde79e6b71a`  
		Last Modified: Fri, 11 Dec 2026 00:36:39 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d02145f14fda8d33c5a6a42229752f2ebbbd80e6939d8bc4d5ad2715ff0d5ad2`  
		Last Modified: Fri, 11 Dec 2026 00:36:37 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ac0725cec52bd7a392f4cf23cdcd4fbfcdb73f3bf8fdca5764e1339fbdd9d3ca`  
		Last Modified: Fri, 11 Dec 2026 00:36:37 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e2c7287da6e6dede614fa234a163e09911d18b3582b6dd7745a6763c974e421f`  
		Last Modified: Fri, 11 Dec 2026 00:36:37 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dc0b2e2b0415efa0f9575510b95c0b35b067bcc73dca781d4111be784e77d6f0`  
		Last Modified: Fri, 11 Dec 2026 00:37:17 GMT  
		Size: 309.6 MB (309582789 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49ac8fde0f45a30e611b9bf3640a69109b47cf59119a35d713eee72bf8608cf3`  
		Last Modified: Fri, 11 Dec 2026 00:36:37 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:latest` - windows version 10.0.20348.6019; amd64

```console
$ docker pull julia@sha256:6266f8c1f4603dfeba3cd0fc372e327e3ba1375545563922398848fb115975fc
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2570936962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d2361105ce0ac98df88838e7b5ad7ce5658e23009b9a6e6c4b92413effa96c44`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:35:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:35:30 GMT
ENV JULIA_VERSION=1.13.5
# Fri, 11 Dec 2026 00:35:33 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.13/julia-1.13.5-win64.exe
# Fri, 11 Dec 2026 00:35:34 GMT
ENV JULIA_SHA256=5be4c264a4e0da3602907d4981602acb16fec03708224411e1a3699762b99df8
# Fri, 11 Dec 2026 00:40:47 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:40:48 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:806536c6a2c63e68dc7e8d4cb837bcee2d60479638b52e1f40fce5becf479ae3`  
		Last Modified: Fri, 11 Dec 2026 00:41:00 GMT  
		Size: 1.3 KB (1348 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7586fcc57b203fc5b70f50990a78ee647d53878f991853f4d77fa5789b34f309`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:69c6eb7ac17d88da013b8a2972d183702327e2c0c9ee4a285ceaa27d71ac8f91`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eac742b611742526d27358b8558f7faca6631174737f415bfc0b1b39c3eec7c9`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3ce2a62b5d1b412af2ef29fa33dcb111dba086ca6a89b0215206628d7c30fc36`  
		Last Modified: Fri, 11 Dec 2026 00:41:36 GMT  
		Size: 309.6 MB (309567485 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514656f5358e820aba7ca5b00b89125c90d4959f7ecd4cee1266f004c2a360ff`  
		Last Modified: Fri, 11 Dec 2026 00:40:59 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
