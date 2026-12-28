## `julia:rc`

```console
$ docker pull julia@sha256:b68a080a6934caf2c435f2cc0b7712c4013f0889c75d3406334d5077d0032332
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

### `julia:rc` - linux; amd64

```console
$ docker pull julia@sha256:c9a9ea34b923c08e52cf72e464fb90c06027c5d1443dbd93b356770672e030ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **261.6 MB (261649269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1eae85016c04a2cd21019e3c94946f83bf0da08fe75595f6457a33b24621b597`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 19:46:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:47:10 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:47:10 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:47:10 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:47:10 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:47:10 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:47:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:47:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:47:10 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9918cd4bbbac973291736030f1461d88e6ac062ccd2cfe63a9a83131b588b5de`  
		Last Modified: Mon, 28 Dec 2026 19:47:45 GMT  
		Size: 6.3 MB (6251669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d95259bbb9609ce0c336e60c94f2b928377d480bbffdd2d6bd8e05a5fa655de2`  
		Last Modified: Mon, 28 Dec 2026 19:47:49 GMT  
		Size: 225.5 MB (225467415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1259452d9c9ff0274150840cd100b94bdcd4a84f28371351a842e326d044cbe8`  
		Last Modified: Mon, 28 Dec 2026 19:47:45 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:1e30c5ec6987e8ebcb850aff043c662e06360388ce2470aa17394c9d5b5af888
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d20dc4dad09e00f5843f76ede913841a80d434c592e34f64a9706f20b8850305`

```dockerfile
```

-	Layers:
	-	`sha256:b8d96a112c7eb1eaea339edb2b1c499ace9600b48c24d34730f3aff4f75b7322`  
		Last Modified: Mon, 28 Dec 2026 19:47:45 GMT  
		Size: 2.3 MB (2259017 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7af7dc30a60158b237c3ff79dd429542bb95ebcf714d15cacd585532e1ac8fb`  
		Last Modified: Mon, 28 Dec 2026 19:47:45 GMT  
		Size: 17.2 KB (17169 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - linux; arm64 variant v8

```console
$ docker pull julia@sha256:e7bcff8fcd8af840b12fc6d536586c51ccfd2e48995d86616415aaf3695d8603
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.8 MB (275768536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ae7e723b528361dd41bcd7c46c71167358acc3bb371bfbf148499c588d22227`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 19:47:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:47:46 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:47:46 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:47:46 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:47:46 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:47:46 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:47:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:47:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:47:46 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89c4deea48a178c2aa20d4d5279cac902264718440e001be9f8202e240ecddf4`  
		Last Modified: Mon, 28 Dec 2026 19:48:21 GMT  
		Size: 6.2 MB (6158294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e70bee1dd5e4786025520b1a245f3db099f0282502a0d9cfecf1d009af7b6faa`  
		Last Modified: Mon, 28 Dec 2026 19:48:25 GMT  
		Size: 239.3 MB (239325581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:172cc53a92e5efe506cfe075d3feb5c0036d0de9cd8e62cbd361ae8797d4311b`  
		Last Modified: Mon, 28 Dec 2026 19:48:21 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:fb76f5e96cfcddc002499d0749346b378b10feb72d1d1972a68af7cf03064150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276657 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a513e49971527dd6648214a66897bf70da2abf086d272fb541bd2cb4ec402ad`

```dockerfile
```

-	Layers:
	-	`sha256:97e73b473fe6e76ada8230a95242e4939a24d1b925c8418296a5b24665afb3bb`  
		Last Modified: Mon, 28 Dec 2026 19:48:21 GMT  
		Size: 2.3 MB (2259345 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5312dd741060e767e6709c1761d301e5e4953e303c7f4ec8706d54839e6b73e2`  
		Last Modified: Mon, 28 Dec 2026 19:48:21 GMT  
		Size: 17.3 KB (17312 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - linux; 386

```console
$ docker pull julia@sha256:38e9404b8b16a2bd7d299b006ba35a41a27bc3cd3aeac6a4a36dc5f16b4e9f20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 MB (228358588 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58c4dde3eccfaece53237706768313a5e16f8ac5bebf68538790b7a910f68212`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["julia"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Mon, 28 Dec 2026 19:47:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:47:44 GMT
ENV JULIA_PATH=/usr/local/julia
# Mon, 28 Dec 2026 19:47:44 GMT
ENV PATH=/usr/local/julia/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:47:44 GMT
ENV JULIA_GPG=64B779A570972FFF7BFC2B54EAD471E1A1F2C10A
# Mon, 28 Dec 2026 19:47:44 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:47:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 	; 	rm -rf /var/lib/apt/lists/*; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			url='https://julialang-s3.julialang.org/bin/linux/x64/1.14/julia-1.14.0-rc2-linux-x86_64.tar.gz'; 			sha256='0382f55433adb2b4c5afd9c036ca34d01bb7662c38ef0a258cc2fa4fbc11e9d1'; 			;; 		'i386') 			url='https://julialang-s3.julialang.org/bin/linux/x86/1.14/julia-1.14.0-rc2-linux-i686.tar.gz'; 			sha256='1266bcd5d17d32b6385c23ed31e7b4739cf520aed22daef835a4f03166f97e39'; 			;; 		'arm64') 			url='https://julialang-s3.julialang.org/bin/linux/aarch64/1.14/julia-1.14.0-rc2-linux-aarch64.tar.gz'; 			sha256='b4e2d885c739792fb88cd1432ca7364cab9723339389c68605b9628a8ca6ffdf'; 			;; 		*) 			echo >&2 "error: current architecture ($arch) does not have a corresponding Julia binary release"; 			exit 1; 			;; 	esac; 		curl -fL -o julia.tar.gz.asc "$url.asc"; 	curl -fL -o julia.tar.gz "$url"; 		echo "$sha256 *julia.tar.gz" | sha256sum --strict --check -; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$JULIA_GPG"; 	gpg --batch --verify julia.tar.gz.asc julia.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" julia.tar.gz.asc; 		mkdir "$JULIA_PATH"; 	tar -xzf julia.tar.gz -C "$JULIA_PATH" --strip-components 1; 	rm julia.tar.gz; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		julia --version # buildkit
# Mon, 28 Dec 2026 19:47:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Mon, 28 Dec 2026 19:47:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 28 Dec 2026 19:47:44 GMT
CMD ["julia"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f532bdd4422db2f555573b8791478bbd9be98affc717371d0bf7a7af2fb475f`  
		Last Modified: Mon, 28 Dec 2026 19:48:11 GMT  
		Size: 6.4 MB (6436600 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be8afe41f9e10b64abbbb023ad259d7224f130cdfa43afde68a57b38c4854133`  
		Last Modified: Mon, 28 Dec 2026 19:48:14 GMT  
		Size: 190.5 MB (190476554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d15c6a74cfd01af91a43dcbc43633da399dcdc8ef21ed12c053acc1f80318f98`  
		Last Modified: Mon, 28 Dec 2026 19:48:10 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `julia:rc` - unknown; unknown

```console
$ docker pull julia@sha256:46da41c6c8ca1289b536081628138a7f9ad0e47e180bc32f2ba77af57f3007f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2273171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d40f2f3d813ca4ee5fc4c470caf98ef48485df6a72dfce4d2b02def3aadd11c3`

```dockerfile
```

-	Layers:
	-	`sha256:9910ae2fd25f73fc0fad0746523c9cf46b594eff2245053bcdcdf53c5c78eb5a`  
		Last Modified: Mon, 28 Dec 2026 19:48:11 GMT  
		Size: 2.3 MB (2256047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ad1f5de4e5a299fc48d233634299670230fda879a64225ceccc09278aff00f8`  
		Last Modified: Mon, 28 Dec 2026 19:48:10 GMT  
		Size: 17.1 KB (17124 bytes)  
		MIME: application/vnd.in-toto+json

### `julia:rc` - windows version 10.0.26100.34034; amd64

```console
$ docker pull julia@sha256:c5b8971d0f4d5fe8afed190cda7ba22501b5478a36e5c826643f4fb84607cf8b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 GB (2644268538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:601f5a5ac8648697d63d40b5a4d546084c277641ffd80d3466058ae194dfcac0`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Mon, 28 Dec 2026 19:51:29 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 28 Dec 2026 19:51:31 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 19:51:33 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-rc2-win64.exe
# Mon, 28 Dec 2026 19:51:34 GMT
ENV JULIA_SHA256=7cb18eb44bbe60b0b6fc872393eaefbd11b7e3b66ff817b9ec78cd2fcae65e08
# Mon, 28 Dec 2026 19:55:20 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Mon, 28 Dec 2026 19:55:20 GMT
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
	-	`sha256:0f43c5f85fbbbb975f8f1d73c3cae5b8922618ff5b007c431885045e56d8e428`  
		Last Modified: Mon, 28 Dec 2026 19:55:40 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb6b1b0f8ccfa4baa0d0190de0adef89fd1d7e227ac6009118da46c8df99fc87`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:222004c638bc0e29fd84821e42f61ff4e02f84eae50e16834e31b052e4406c6c`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1cbc20e022cd528d87aa0ad3c6ca0083946758f05cedca91479fea3304a8ed8f`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1f2b658d06ba67eb8f59c86a6451e3ddde6b60be7d2131eb7a3ba6955b366382`  
		Last Modified: Mon, 28 Dec 2026 19:56:04 GMT  
		Size: 226.4 MB (226392904 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f38de60b092292a49bd9bd603602624ed4d14406c0ca3ce0f933b3c662f8404`  
		Last Modified: Mon, 28 Dec 2026 19:55:38 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `julia:rc` - windows version 10.0.20348.6019; amd64

```console
$ docker pull julia@sha256:d29732d75b3faf8f4a9f2a8a073657c81d08f3a3ac2108448010c63f773ddcc1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2487728230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10ee2e02c8f87d70e1afb8a962d9721dc48f6ef4ac2bc9d931630c04455df528`
-	Default Command: `["julia"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Mon, 28 Dec 2026 20:14:17 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Mon, 28 Dec 2026 20:14:19 GMT
ENV JULIA_VERSION=1.14.0-rc2
# Mon, 28 Dec 2026 20:14:21 GMT
ENV JULIA_URL=https://julialang-s3.julialang.org/bin/winnt/x64/1.14/julia-1.14.0-rc2-win64.exe
# Mon, 28 Dec 2026 20:14:23 GMT
ENV JULIA_SHA256=7cb18eb44bbe60b0b6fc872393eaefbd11b7e3b66ff817b9ec78cd2fcae65e08
# Mon, 28 Dec 2026 20:18:54 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:JULIA_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:JULIA_URL -OutFile 'julia.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:JULIA_SHA256); 	if ((Get-FileHash julia.exe -Algorithm sha256).Hash -ne $env:JULIA_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -Wait -NoNewWindow 		-FilePath '.\julia.exe' 		-ArgumentList @( 			'/SILENT', 			'/DIR=C:\julia' 		); 		Write-Host 'Removing ...'; 	Remove-Item julia.exe -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\julia\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("julia --version") ...'; 	julia --version; 		Write-Host 'Complete.'
# Mon, 28 Dec 2026 20:18:54 GMT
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
	-	`sha256:77a3236b4b9942770768b0f312fb3b776b8620686b87f45c78ce845a56757ab1`  
		Last Modified: Mon, 28 Dec 2026 20:19:00 GMT  
		Size: 1.3 KB (1318 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8a065d3e8a4f015e958199f6ae252b32c8c04a2cff9b6f03d6ca532c6c3f083`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a09358e79ff7c13c0a84a2a14626b5c904b27f9b1825eccc84bcb15e0e180d7`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:61aeb41c64e851ad7b44de516c1ff2e4c19a49dc824a97bb91c09ce10ddd0b98`  
		Last Modified: Mon, 28 Dec 2026 20:18:59 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:221ae28e0c487d52c86c4b4c7765806a38e7d4dbf5c397863d5418b591742084`  
		Last Modified: Mon, 28 Dec 2026 20:19:26 GMT  
		Size: 226.4 MB (226358724 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59894795724e8680651b3e1af4724c257b036657fbc9d52ca1776a7074104f49`  
		Last Modified: Mon, 28 Dec 2026 20:18:58 GMT  
		Size: 1.3 KB (1338 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
