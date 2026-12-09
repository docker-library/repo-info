## `haxe:latest`

```console
$ docker pull haxe@sha256:daf2ce56e1639ee84acaae5d0b4d726395032f49883c86bf345dc4351e97c4a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `haxe:latest` - linux; amd64

```console
$ docker pull haxe@sha256:169cd9d2a876c92fbab23eca2119e3942aa7f26dd5ac5e079dc520800f8dd850
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.5 MB (165472384 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:935413a05ef100c52670f0886baed40c0223cea59b218a4edd271cb8c9b5fdfa`
-	Default Command: `["haxe"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:15:23 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 06:15:23 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:15:23 GMT
ENV NEKO_VERSION=2.4.1
# Tue, 24 Nov 2026 06:16:53 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Tue, 24 Nov 2026 06:16:53 GMT
ENV HAXE_VERSION=4.3.7
# Tue, 24 Nov 2026 06:16:53 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Tue, 24 Nov 2026 06:20:13 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Tue, 24 Nov 2026 06:20:13 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0be6780dc18eb58a60fabb4c8bedb0c3ea852f4f3c7d199d0dd2ca073068d3c`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 25.7 MB (25650878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2acb1a7e2440113768de2c5a81ca8c6c89281a433d4e9f05eecc3082aac2c04`  
		Last Modified: Tue, 24 Nov 2026 05:21:36 GMT  
		Size: 67.8 MB (67818732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:204a7bf54a53fb2bbb6fed51bcb3a7a47faa537acb6e6eff320817bdc1d3f8ce`  
		Last Modified: Tue, 24 Nov 2026 06:20:19 GMT  
		Size: 1.5 MB (1487854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23a04531e198331c5b2936307a4bfcb5401e19561115f3226c496318db46e22b`  
		Last Modified: Tue, 24 Nov 2026 06:20:19 GMT  
		Size: 9.4 MB (9406222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab707f44d5b3f2cfb2fc522cf5e03d43a1caf23ebf08edd2a25be2063b58127d`  
		Last Modified: Tue, 24 Nov 2026 06:20:19 GMT  
		Size: 11.7 MB (11699410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:a20a1b217fbf329bd7cf45dd7f05b899f758af8ef68fcfeb17e7b53b86b0cce3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6c96e0d600431ef4ffe40ccab6c79629621c39224c2fb4aed26d691f418b39a`

```dockerfile
```

-	Layers:
	-	`sha256:d733ac1a54984ad81a7576b08cbab6bc7f37398192222d9e1ffdc630b5c795de`  
		Last Modified: Tue, 24 Nov 2026 06:20:19 GMT  
		Size: 19.1 KB (19052 bytes)  
		MIME: application/vnd.in-toto+json

### `haxe:latest` - linux; arm variant v7

```console
$ docker pull haxe@sha256:01f6f1440d3893c8eb21780e71ceeefed1e13d8473730bca2b9baaf56584b401
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **153.9 MB (153858677 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa1bed77ff0b9de00d4131ec84072fbb7e64089803c7acd4a94ecff7f6125394`
-	Default Command: `["haxe"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 07:12:33 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 07:12:33 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 07:12:33 GMT
ENV NEKO_VERSION=2.4.1
# Tue, 24 Nov 2026 07:14:06 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Tue, 24 Nov 2026 07:14:06 GMT
ENV HAXE_VERSION=4.3.7
# Tue, 24 Nov 2026 07:14:06 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Tue, 24 Nov 2026 07:19:14 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Tue, 24 Nov 2026 07:19:14 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a206e093b7d6b9756ce6436106bd63bfb623d6bd0cde12e4a8b4c232298b048d`  
		Last Modified: Tue, 24 Nov 2026 05:16:21 GMT  
		Size: 23.7 MB (23657477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8301dea1564c32e919589729d3a99d246c0e513c2f4ce53d05c49a87fcba793e`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 62.8 MB (62752711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ee5043e025793cc59cf7eedb6669a1583c7dddf787e2d0d57d2abf37f313e56`  
		Last Modified: Tue, 24 Nov 2026 07:19:20 GMT  
		Size: 1.4 MB (1373606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad0b069a0fb9d554608aec262daf373d662cb58b332dff8f0f89a7b0c0d16e16`  
		Last Modified: Tue, 24 Nov 2026 07:19:20 GMT  
		Size: 9.1 MB (9073267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:913a0fcf36e33ac9f43c2b920a163120a53a74410eac870670c9d8c7fddd422c`  
		Last Modified: Tue, 24 Nov 2026 07:19:20 GMT  
		Size: 11.2 MB (11162819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:f2a604874a066a34bd82deae5d78dd67e39456b22027dd075be18a9ba22a4018
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.2 KB (19166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6c078c0a155a763794be66ac0fbe824911160cb9d5118fd22f3bfea0bdde0c6`

```dockerfile
```

-	Layers:
	-	`sha256:9f95fea2a4c7878d30d3f7b874ced067f3c7f101b235f0ae69883827731570f5`  
		Last Modified: Tue, 24 Nov 2026 07:19:20 GMT  
		Size: 19.2 KB (19166 bytes)  
		MIME: application/vnd.in-toto+json

### `haxe:latest` - linux; arm64 variant v8

```console
$ docker pull haxe@sha256:9709bcf912731627d5c74978f321be035bbd82cd879f0eeef298ec28db09b2f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.7 MB (166710514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2e209439fd6f1aed5b5b0b6608590bf4104730e4f8ffe968344f56ed42fa3b5`
-	Default Command: `["haxe"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:13:25 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 06:13:25 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:13:25 GMT
ENV NEKO_VERSION=2.4.1
# Tue, 24 Nov 2026 06:14:50 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Tue, 24 Nov 2026 06:14:50 GMT
ENV HAXE_VERSION=4.3.7
# Tue, 24 Nov 2026 06:14:50 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Tue, 24 Nov 2026 06:18:35 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Tue, 24 Nov 2026 06:18:35 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dacf7f1531c38a9330958dd49f965097481ac7feb033dbc834cab26a8120fa0`  
		Last Modified: Tue, 24 Nov 2026 04:43:47 GMT  
		Size: 25.0 MB (25045881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873295aab70feef1201ca10ab9b403b459ce2e560c88640595466a3bb0b2c5ed`  
		Last Modified: Tue, 24 Nov 2026 05:33:30 GMT  
		Size: 67.6 MB (67633993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52c6631c77eae1dcf5ce07ff4bf3df29f4c4c8abf8c50120141753e88a904205`  
		Last Modified: Tue, 24 Nov 2026 06:18:42 GMT  
		Size: 1.5 MB (1486382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b106af2b0b2fa4a989b21bde64d41652ea58016c5993e789b9884a3805523a6`  
		Last Modified: Tue, 24 Nov 2026 06:18:42 GMT  
		Size: 9.4 MB (9351418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5e11885075d3777ac81f3992841efc4f0cf08f8faf569dfaa1dd4505edb5634`  
		Last Modified: Tue, 24 Nov 2026 06:18:42 GMT  
		Size: 13.4 MB (13422754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:23f64286ce11c94d9dbbe3e8837832ca52015288ae95954ddb828a7be51374d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.2 KB (19198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5e99da703263ece7052706c34e6783313786323f3baa38dfff81180a43212bb`

```dockerfile
```

-	Layers:
	-	`sha256:ba5e7f8109fe42c61f2d088a55a092f776fe01e339c4597e898f2ad966ada722`  
		Last Modified: Tue, 24 Nov 2026 06:18:41 GMT  
		Size: 19.2 KB (19198 bytes)  
		MIME: application/vnd.in-toto+json

### `haxe:latest` - windows version 10.0.26100.34029; amd64

```console
$ docker pull haxe@sha256:65013b953d06ed9e08be3360f942d9802547561f8feb5da3f3977c8f394ffa6c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2447565265 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03725631a8df526446de0ffe6a3a828e67d23801764a7743824220d62b9c8d7e`
-	Default Command: `["haxe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:19:06 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:19:06 GMT
ENV HAXETOOLKIT_PATH=C:\HaxeToolkit
# Tue, 08 Dec 2026 22:19:07 GMT
ENV NEKOPATH=C:\HaxeToolkit\neko
# Tue, 08 Dec 2026 22:19:07 GMT
ENV HAXEPATH=C:\HaxeToolkit\haxe
# Tue, 08 Dec 2026 22:19:08 GMT
ENV HAXE_STD_PATH=C:\HaxeToolkit\haxe\std
# Tue, 08 Dec 2026 22:19:08 GMT
ENV HAXELIB_PATH=C:\HaxeToolkit\haxe\lib
# Tue, 08 Dec 2026 22:19:14 GMT
RUN $newPath = ('{0};{1};{2}' -f $env:HAXEPATH, $env:NEKOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:19:32 GMT
RUN $url = 'https://download.microsoft.com/download/0/5/6/056dcda9-d667-4e27-8001-8a0c6971d6b1/vcredist_x86.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'vcredist_x86.exe'; 		Write-Host 'Verifying sha256 (89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17) ...'; 	if ((Get-FileHash vcredist_x86.exe -Algorithm sha256).Hash -ne '89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -FilePath "vcredist_x86.exe" -ArgumentList "/Q" -Wait; 		Write-Host 'Removing installer...'; 	Remove-Item .\vcredist_x86.exe; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:19:37 GMT
RUN New-Item -ItemType directory -Path $env:HAXETOOLKIT_PATH;
# Tue, 08 Dec 2026 22:19:38 GMT
ENV NEKO_VERSION=2.4.1
# Tue, 08 Dec 2026 22:19:48 GMT
RUN $url = 'https://github.com/HaxeFoundation/neko/releases/download/v2-4-1/neko-2.4.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'neko.zip'; 		Write-Host 'Verifying sha256 (3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9) ...'; 	if ((Get-FileHash neko.zip -Algorithm sha256).Hash -ne '3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path neko.zip -DestinationPath tmp; 	if (Test-Path tmp\neko.exe) { Move-Item tmp $env:NEKOPATH } 	else { Move-Item (Resolve-Path tmp\neko* | Select -ExpandProperty Path) $env:NEKOPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path neko.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  neko -version'; neko -version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:19:49 GMT
ENV HAXE_VERSION=4.3.7
# Tue, 08 Dec 2026 22:20:34 GMT
RUN $url = 'https://github.com/HaxeFoundation/haxe/releases/download/4.3.7/haxe-4.3.7-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile haxe.zip; 		Write-Host 'Verifying sha256 (29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9) ...'; 	if ((Get-FileHash haxe.zip -Algorithm sha256).Hash -ne '29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path haxe.zip -DestinationPath tmp; 	if (Test-Path tmp\haxe.exe) { Move-Item tmp $env:HAXEPATH } 	else { Move-Item (Resolve-Path tmp\haxe* | Select -ExpandProperty Path) $env:HAXEPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path haxe.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  haxe -version'; haxe -version; 	Write-Host '  haxelib version'; haxelib version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:40 GMT
RUN New-Item -ItemType directory -Path $env:HAXELIB_PATH;
# Tue, 08 Dec 2026 22:20:40 GMT
ENV HOMEDRIVE=C:
# Tue, 08 Dec 2026 22:20:46 GMT
RUN $newPath = ('{0}\Users\{1}' -f $env:HOMEDRIVE, $env:USERNAME); 	Write-Host ('Updating HOMEPATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('HOMEPATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:20:52 GMT
RUN (New-Object System.Net.WebClient).DownloadString('https://lib.haxe.org/p/hxcpp/4.2.1/download/') >$null
# Tue, 08 Dec 2026 22:20:53 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d7eff75c7ac2340c4de0b5d1927c6ec08091cff8e0133adeaf5d828f7968a2f1`  
		Last Modified: Tue, 08 Dec 2026 22:21:03 GMT  
		Size: 1.3 KB (1282 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c80d49d7a1b0f3c6a6c9313f976e1b5c20d93f2c09cc30d5230b93e40899863c`  
		Last Modified: Tue, 08 Dec 2026 22:21:03 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:216a49887211a5ab125a96a195eb1e920c9d4c837face88a0e9f52dc4ad2a95d`  
		Last Modified: Tue, 08 Dec 2026 22:21:02 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3379ff3338503a88196831ed29dd0d8cf86dfcb65bfdb59a16254ad927cfe7f`  
		Last Modified: Tue, 08 Dec 2026 22:21:02 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:84dc8f61d11c30dac56a42ed7ede872173e690a1e7285bd9d071e44de1f11e7a`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:648a346a7478586d9d17327c0c7d1125de1d31523ee2b7298cb8f0ce5a4561ba`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e42bd5b3f52992780805304a908b44ab35ffc35767687b00055da91c65d57d6f`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 358.1 KB (358114 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e343a1d8e4772aa9a4cd4ef6a520d29b6016e6c04b0726b1d5ad23edac4d65d7`  
		Last Modified: Tue, 08 Dec 2026 22:21:02 GMT  
		Size: 12.9 MB (12927008 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a8691d6c7e4d1deacac7b262130b46f495aed6d4d8da6fd6494e607f5b13a5c4`  
		Last Modified: Tue, 08 Dec 2026 22:20:59 GMT  
		Size: 364.3 KB (364257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:373481928661f897831f611cd991317d18c560b9c55dc96c9f5ade3a4be1c0fd`  
		Last Modified: Tue, 08 Dec 2026 22:20:59 GMT  
		Size: 1.3 KB (1281 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7f6e920993d71d39cadd8df2405dbe5a0480d25ab27a3ac5a567169c2ac00470`  
		Last Modified: Tue, 08 Dec 2026 22:21:00 GMT  
		Size: 4.4 MB (4391398 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a8781aedeecd73a84b28d09de320cd2e4e7a47d46a5b290383eeead8f162515c`  
		Last Modified: Tue, 08 Dec 2026 22:20:58 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:845cf4d1976e1d95da630ddf33a552720c14ad1263105cb59cd574c5130d07ce`  
		Last Modified: Tue, 08 Dec 2026 22:21:02 GMT  
		Size: 10.8 MB (10837176 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0fd341cbfdbe3cce6db999e50ad6139b31a5d19459567e113085742d78b9179`  
		Last Modified: Tue, 08 Dec 2026 22:20:57 GMT  
		Size: 362.1 KB (362131 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:52bf801e14fce2f2282f88ab45244074311b33cc118626d38416a6901912e989`  
		Last Modified: Tue, 08 Dec 2026 22:20:57 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:88aba5047346386ba0e4189dcd01bf0ab73d103391a3a82542e627c41d76cfeb`  
		Last Modified: Tue, 08 Dec 2026 22:20:57 GMT  
		Size: 369.1 KB (369101 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bc97e154629e64a95990f210a4d1744784a8920f0de8982a665652d697e4973`  
		Last Modified: Tue, 08 Dec 2026 22:20:57 GMT  
		Size: 386.8 KB (386838 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1b25014e308c1e34db64860bb2eefb5678d86174938470f44e036b991f96f482`  
		Last Modified: Tue, 08 Dec 2026 22:20:57 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `haxe:latest` - windows version 10.0.20348.6016; amd64

```console
$ docker pull haxe@sha256:72b6582a17979b18535e0e7a5700d1c8e779bc8f12fadd309ff3da4fe21c9b8c
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2291194089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49b4adfcceb762f5f2a58aaa7e23ea68301a57bd4a99f3fa47e1d06d7a96e8f6`
-	Default Command: `["haxe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:20:35 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Tue, 08 Dec 2026 22:20:35 GMT
ENV HAXETOOLKIT_PATH=C:\HaxeToolkit
# Tue, 08 Dec 2026 22:20:36 GMT
ENV NEKOPATH=C:\HaxeToolkit\neko
# Tue, 08 Dec 2026 22:20:37 GMT
ENV HAXEPATH=C:\HaxeToolkit\haxe
# Tue, 08 Dec 2026 22:20:38 GMT
ENV HAXE_STD_PATH=C:\HaxeToolkit\haxe\std
# Tue, 08 Dec 2026 22:20:38 GMT
ENV HAXELIB_PATH=C:\HaxeToolkit\haxe\lib
# Tue, 08 Dec 2026 22:20:44 GMT
RUN $newPath = ('{0};{1};{2}' -f $env:HAXEPATH, $env:NEKOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:21:02 GMT
RUN $url = 'https://download.microsoft.com/download/0/5/6/056dcda9-d667-4e27-8001-8a0c6971d6b1/vcredist_x86.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'vcredist_x86.exe'; 		Write-Host 'Verifying sha256 (89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17) ...'; 	if ((Get-FileHash vcredist_x86.exe -Algorithm sha256).Hash -ne '89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -FilePath "vcredist_x86.exe" -ArgumentList "/Q" -Wait; 		Write-Host 'Removing installer...'; 	Remove-Item .\vcredist_x86.exe; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:08 GMT
RUN New-Item -ItemType directory -Path $env:HAXETOOLKIT_PATH;
# Tue, 08 Dec 2026 22:21:09 GMT
ENV NEKO_VERSION=2.4.1
# Tue, 08 Dec 2026 22:21:19 GMT
RUN $url = 'https://github.com/HaxeFoundation/neko/releases/download/v2-4-1/neko-2.4.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'neko.zip'; 		Write-Host 'Verifying sha256 (3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9) ...'; 	if ((Get-FileHash neko.zip -Algorithm sha256).Hash -ne '3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path neko.zip -DestinationPath tmp; 	if (Test-Path tmp\neko.exe) { Move-Item tmp $env:NEKOPATH } 	else { Move-Item (Resolve-Path tmp\neko* | Select -ExpandProperty Path) $env:NEKOPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path neko.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  neko -version'; neko -version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:20 GMT
ENV HAXE_VERSION=4.3.7
# Tue, 08 Dec 2026 22:22:06 GMT
RUN $url = 'https://github.com/HaxeFoundation/haxe/releases/download/4.3.7/haxe-4.3.7-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile haxe.zip; 		Write-Host 'Verifying sha256 (29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9) ...'; 	if ((Get-FileHash haxe.zip -Algorithm sha256).Hash -ne '29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path haxe.zip -DestinationPath tmp; 	if (Test-Path tmp\haxe.exe) { Move-Item tmp $env:HAXEPATH } 	else { Move-Item (Resolve-Path tmp\haxe* | Select -ExpandProperty Path) $env:HAXEPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path haxe.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  haxe -version'; haxe -version; 	Write-Host '  haxelib version'; haxelib version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:22:12 GMT
RUN New-Item -ItemType directory -Path $env:HAXELIB_PATH;
# Tue, 08 Dec 2026 22:22:13 GMT
ENV HOMEDRIVE=C:
# Tue, 08 Dec 2026 22:22:19 GMT
RUN $newPath = ('{0}\Users\{1}' -f $env:HOMEDRIVE, $env:USERNAME); 	Write-Host ('Updating HOMEPATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('HOMEPATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:22:26 GMT
RUN (New-Object System.Net.WebClient).DownloadString('https://lib.haxe.org/p/hxcpp/4.2.1/download/') >$null
# Tue, 08 Dec 2026 22:22:27 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:843860d43d00fe12426c6fecbb5f9b0191074cc448bd7927b8324afce63701d9`  
		Last Modified: Tue, 08 Dec 2026 22:22:37 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a3ad22cbdd0062e57cb7d9a66a32cdd6a2a5bc863f42c6abfecbd1d5e2672703`  
		Last Modified: Tue, 08 Dec 2026 22:22:37 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a6bc4de209d5535cffaca326bc84d8f374304627b78ba2f2411d5cbcea5eff16`  
		Last Modified: Tue, 08 Dec 2026 22:22:37 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6c6c74d91e772d4aafbb9832421c06469515ed604fda2beb5a4193e0149ca7c0`  
		Last Modified: Tue, 08 Dec 2026 22:22:37 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8059a1fd3a1cb9c07634a008c839a37a7dc5b15e99a476b91fdcc262e47af8e2`  
		Last Modified: Tue, 08 Dec 2026 22:22:36 GMT  
		Size: 1.3 KB (1328 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:15c64b04c85da77da468036c18d7d8657b9e21d5b95b5fd3178dcf6467c44fcd`  
		Last Modified: Tue, 08 Dec 2026 22:22:35 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:03ff232f9ffb99b149558b68aaeac6608e2ec0df576ed19ff915cf0e06a555a5`  
		Last Modified: Tue, 08 Dec 2026 22:22:35 GMT  
		Size: 343.1 KB (343055 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a9cbbce70a633e1217e48d1de9f988c39bd5db40cbde43bd8930ce3fac829c44`  
		Last Modified: Tue, 08 Dec 2026 22:22:36 GMT  
		Size: 12.9 MB (12909289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d78ae54e9637f2f0a8e2ca921f52e02b62f592cc44058872c326cb7a5b36437d`  
		Last Modified: Tue, 08 Dec 2026 22:22:33 GMT  
		Size: 356.2 KB (356164 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4185c915d151f8e19a07441a25cff79c1184ba9d6b4a8d8b839a4f20f31931f`  
		Last Modified: Tue, 08 Dec 2026 22:22:33 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6b2bd51932ae4191c996f661377f5924709016a3ec8755e352daeb68a8f3eaf9`  
		Last Modified: Tue, 08 Dec 2026 22:22:34 GMT  
		Size: 4.4 MB (4375435 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a5c4624093dcceeb5070dcd528e1682a439b12478d0e016c0aee2c407b5c9742`  
		Last Modified: Tue, 08 Dec 2026 22:22:33 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:877f174809d5f57be5f91b2eef057f14d7bf3463d984d94ea407b73a76a93739`  
		Last Modified: Tue, 08 Dec 2026 22:22:36 GMT  
		Size: 10.8 MB (10832894 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e0ff2d8bfc77151a39097e2558bfee676a61987800349f6f2366bae719a995c`  
		Last Modified: Tue, 08 Dec 2026 22:22:32 GMT  
		Size: 351.5 KB (351463 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ab7a2fae65d4d326b524b488a1b3f0c12b032dc85a3fad4605a4c6d49b2fab03`  
		Last Modified: Tue, 08 Dec 2026 22:22:31 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b0649b3b395d4d17672e8af9b4083666dca1e3944021f65f16203b61b95f45f3`  
		Last Modified: Tue, 08 Dec 2026 22:22:31 GMT  
		Size: 360.4 KB (360410 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0e50f8d0a40ff4299a04eecee9f05001fc48f70b0edf8d2878fd9f3f11c8a6e3`  
		Last Modified: Tue, 08 Dec 2026 22:22:32 GMT  
		Size: 374.2 KB (374188 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c10f22becfc1ad6daabddec9e42e21be23013b3dcda2216f0975ccfb845e68b`  
		Last Modified: Tue, 08 Dec 2026 22:22:31 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
