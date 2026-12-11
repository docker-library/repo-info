## `haxe:latest`

```console
$ docker pull haxe@sha256:bba68cba459a4ae28eb3cdf750d6a3af6236e3aaa2c8d66e8c2e5bb3e26c0bb0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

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

### `haxe:latest` - windows version 10.0.26100.34034; amd64

```console
$ docker pull haxe@sha256:bee9dbf95503fbe6fbc399af1f6a864e84350316d06428f3e18f0b5dc392df9d
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2447852293 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4aaf746cf2ca693ff4e6f87373c3661bb2bf11d0cc7b93920722b64ad74bec27`
-	Default Command: `["haxe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:43:08 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:43:08 GMT
ENV HAXETOOLKIT_PATH=C:\HaxeToolkit
# Fri, 11 Dec 2026 00:43:09 GMT
ENV NEKOPATH=C:\HaxeToolkit\neko
# Fri, 11 Dec 2026 00:43:10 GMT
ENV HAXEPATH=C:\HaxeToolkit\haxe
# Fri, 11 Dec 2026 00:43:11 GMT
ENV HAXE_STD_PATH=C:\HaxeToolkit\haxe\std
# Fri, 11 Dec 2026 00:43:11 GMT
ENV HAXELIB_PATH=C:\HaxeToolkit\haxe\lib
# Fri, 11 Dec 2026 00:43:17 GMT
RUN $newPath = ('{0};{1};{2}' -f $env:HAXEPATH, $env:NEKOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:43:31 GMT
RUN $url = 'https://download.microsoft.com/download/0/5/6/056dcda9-d667-4e27-8001-8a0c6971d6b1/vcredist_x86.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'vcredist_x86.exe'; 		Write-Host 'Verifying sha256 (89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17) ...'; 	if ((Get-FileHash vcredist_x86.exe -Algorithm sha256).Hash -ne '89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -FilePath "vcredist_x86.exe" -ArgumentList "/Q" -Wait; 		Write-Host 'Removing installer...'; 	Remove-Item .\vcredist_x86.exe; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:43:37 GMT
RUN New-Item -ItemType directory -Path $env:HAXETOOLKIT_PATH;
# Fri, 11 Dec 2026 00:43:37 GMT
ENV NEKO_VERSION=2.4.1
# Fri, 11 Dec 2026 00:43:47 GMT
RUN $url = 'https://github.com/HaxeFoundation/neko/releases/download/v2-4-1/neko-2.4.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'neko.zip'; 		Write-Host 'Verifying sha256 (3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9) ...'; 	if ((Get-FileHash neko.zip -Algorithm sha256).Hash -ne '3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path neko.zip -DestinationPath tmp; 	if (Test-Path tmp\neko.exe) { Move-Item tmp $env:NEKOPATH } 	else { Move-Item (Resolve-Path tmp\neko* | Select -ExpandProperty Path) $env:NEKOPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path neko.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  neko -version'; neko -version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:43:48 GMT
ENV HAXE_VERSION=4.3.7
# Fri, 11 Dec 2026 00:44:34 GMT
RUN $url = 'https://github.com/HaxeFoundation/haxe/releases/download/4.3.7/haxe-4.3.7-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile haxe.zip; 		Write-Host 'Verifying sha256 (29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9) ...'; 	if ((Get-FileHash haxe.zip -Algorithm sha256).Hash -ne '29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path haxe.zip -DestinationPath tmp; 	if (Test-Path tmp\haxe.exe) { Move-Item tmp $env:HAXEPATH } 	else { Move-Item (Resolve-Path tmp\haxe* | Select -ExpandProperty Path) $env:HAXEPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path haxe.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  haxe -version'; haxe -version; 	Write-Host '  haxelib version'; haxelib version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:44:39 GMT
RUN New-Item -ItemType directory -Path $env:HAXELIB_PATH;
# Fri, 11 Dec 2026 00:44:40 GMT
ENV HOMEDRIVE=C:
# Fri, 11 Dec 2026 00:44:46 GMT
RUN $newPath = ('{0}\Users\{1}' -f $env:HOMEDRIVE, $env:USERNAME); 	Write-Host ('Updating HOMEPATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('HOMEPATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:44:53 GMT
RUN (New-Object System.Net.WebClient).DownloadString('https://lib.haxe.org/p/hxcpp/4.2.1/download/') >$null
# Fri, 11 Dec 2026 00:44:54 GMT
CMD ["haxe"]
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
	-	`sha256:6a227044ef9258e63816bfcd9758e4ab31d024aa9b5ebb81b004f7b542a8c66b`  
		Last Modified: Fri, 11 Dec 2026 00:45:04 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9daf173b4f90e1c991b65f226a20c0f952e7359ad61759350e34a50c7d55171e`  
		Last Modified: Fri, 11 Dec 2026 00:45:03 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aba459b81f9cf88ed34be8c01333364f35635d7432552fc33581257f8ff6370b`  
		Last Modified: Fri, 11 Dec 2026 00:45:03 GMT  
		Size: 1.3 KB (1303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ed61ffe99ac4554407f95ae04e5f279ef72806c49f9a687acef22f72f6091f78`  
		Last Modified: Fri, 11 Dec 2026 00:45:03 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6ebc3b57bc65c847aedc3b3337fbb37c3ea0d0c45fd96c96303fd2e28a39b8ed`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8daef555caf3f01a1a12af0b6eb0f1556092cfacaf380483e0747b09fb2f356a`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 1.3 KB (1264 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4f09806aea4bf8dab22fe783eaadd535cc7d399e568b85de3f5098e509e6f5f7`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 348.6 KB (348601 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8ea0eafe5050db934e128d699cfac5ecc9ea8bde3c7e0aeee4e55b74a9d9bc42`  
		Last Modified: Fri, 11 Dec 2026 00:45:03 GMT  
		Size: 12.9 MB (12921581 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4d77f8915b3e0d88519310e088d988aa8c90c2a5563fb56c710e9bae6fa3f468`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 362.8 KB (362806 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2c2094b40e3bb755a6573800377bad0bb66e2ae08e326ef5cd76a59f0ea12075`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aec725475e2baa52e3abe7908eb2345d9b57b63aec8431cbbd0eddc8077f0719`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 4.4 MB (4389407 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8132d372093770f38136398e9337e960eb04a1015c5abd3259fd7a9a49e271fe`  
		Last Modified: Fri, 11 Dec 2026 00:45:00 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:65578637af8c69c4d224c71e09bf11d08ca4aca465fa5fba6b29830a480f170c`  
		Last Modified: Fri, 11 Dec 2026 00:45:02 GMT  
		Size: 10.8 MB (10835798 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8f7d15e69e9e4cbdbe92f0d3e249bdb48d17377e6afd0f37fe38d33df4bcf8c3`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 360.1 KB (360064 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7843506034f37028eb1099d43e16a2ea2955a32e1f0c9a3606a2a445b8afe8e1`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 1.3 KB (1310 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7a7d5c91e8e2f5515dda154e333af7d87f6c38273dddd2757cdd2d6630759d73`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 366.7 KB (366703 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e58c5baa29c480c2ea6a0439a3886b9e2089458de50eb56dc4501d0410d6ff75`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 385.2 KB (385249 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:635dad955cd49344f1f9be1df236117dceb7272e720f72f6bc889236f066cf8d`  
		Last Modified: Fri, 11 Dec 2026 00:44:58 GMT  
		Size: 1.3 KB (1262 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `haxe:latest` - windows version 10.0.20348.6019; amd64

```console
$ docker pull haxe@sha256:f34ba0d6ae7cfa8d48172d4cae7456b9c8f57150d2c8a0fbecd4959e2714ffd1
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2291274505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36f9c573eae4c2fba1f5e3f0c648e820b99d0c85242def654cc03b82b51a7e3f`
-	Default Command: `["haxe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:56:37 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop';]
# Fri, 11 Dec 2026 00:56:37 GMT
ENV HAXETOOLKIT_PATH=C:\HaxeToolkit
# Fri, 11 Dec 2026 00:56:38 GMT
ENV NEKOPATH=C:\HaxeToolkit\neko
# Fri, 11 Dec 2026 00:56:38 GMT
ENV HAXEPATH=C:\HaxeToolkit\haxe
# Fri, 11 Dec 2026 00:56:39 GMT
ENV HAXE_STD_PATH=C:\HaxeToolkit\haxe\std
# Fri, 11 Dec 2026 00:56:40 GMT
ENV HAXELIB_PATH=C:\HaxeToolkit\haxe\lib
# Fri, 11 Dec 2026 00:56:46 GMT
RUN $newPath = ('{0};{1};{2}' -f $env:HAXEPATH, $env:NEKOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:57:02 GMT
RUN $url = 'https://download.microsoft.com/download/0/5/6/056dcda9-d667-4e27-8001-8a0c6971d6b1/vcredist_x86.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'vcredist_x86.exe'; 		Write-Host 'Verifying sha256 (89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17) ...'; 	if ((Get-FileHash vcredist_x86.exe -Algorithm sha256).Hash -ne '89f4e593ea5541d1c53f983923124f9fd061a1c0c967339109e375c661573c17') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process -FilePath "vcredist_x86.exe" -ArgumentList "/Q" -Wait; 		Write-Host 'Removing installer...'; 	Remove-Item .\vcredist_x86.exe; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:57:08 GMT
RUN New-Item -ItemType directory -Path $env:HAXETOOLKIT_PATH;
# Fri, 11 Dec 2026 00:57:09 GMT
ENV NEKO_VERSION=2.4.1
# Fri, 11 Dec 2026 00:57:19 GMT
RUN $url = 'https://github.com/HaxeFoundation/neko/releases/download/v2-4-1/neko-2.4.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'neko.zip'; 		Write-Host 'Verifying sha256 (3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9) ...'; 	if ((Get-FileHash neko.zip -Algorithm sha256).Hash -ne '3902933da42320e8bc04dbee07959ee9ff09a7848e9af48072396400cc3618c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path neko.zip -DestinationPath tmp; 	if (Test-Path tmp\neko.exe) { Move-Item tmp $env:NEKOPATH } 	else { Move-Item (Resolve-Path tmp\neko* | Select -ExpandProperty Path) $env:NEKOPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path neko.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  neko -version'; neko -version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:57:19 GMT
ENV HAXE_VERSION=4.3.7
# Fri, 11 Dec 2026 00:58:03 GMT
RUN $url = 'https://github.com/HaxeFoundation/haxe/releases/download/4.3.7/haxe-4.3.7-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile haxe.zip; 		Write-Host 'Verifying sha256 (29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9) ...'; 	if ((Get-FileHash haxe.zip -Algorithm sha256).Hash -ne '29f7acb0fb9fc66a2b9f6bd9453af3474ccb14ebd9fd0142f351d7311c4010c9') { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	New-Item -ItemType directory -Path tmp; 	Expand-Archive -Path haxe.zip -DestinationPath tmp; 	if (Test-Path tmp\haxe.exe) { Move-Item tmp $env:HAXEPATH } 	else { Move-Item (Resolve-Path tmp\haxe* | Select -ExpandProperty Path) $env:HAXEPATH }; 		Write-Host 'Removing ...'; 	Remove-Item -Path haxe.zip, tmp -Force -Recurse -ErrorAction Ignore; 		Write-Host 'Verifying install ...'; 	Write-Host '  haxe -version'; haxe -version; 	Write-Host '  haxelib version'; haxelib version; 		Write-Host 'Complete.';
# Fri, 11 Dec 2026 00:58:08 GMT
RUN New-Item -ItemType directory -Path $env:HAXELIB_PATH;
# Fri, 11 Dec 2026 00:58:09 GMT
ENV HOMEDRIVE=C:
# Fri, 11 Dec 2026 00:58:14 GMT
RUN $newPath = ('{0}\Users\{1}' -f $env:HOMEDRIVE, $env:USERNAME); 	Write-Host ('Updating HOMEPATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('HOMEPATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Fri, 11 Dec 2026 00:58:20 GMT
RUN (New-Object System.Net.WebClient).DownloadString('https://lib.haxe.org/p/hxcpp/4.2.1/download/') >$null
# Fri, 11 Dec 2026 00:58:21 GMT
CMD ["haxe"]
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
	-	`sha256:d58ccd7e8f8ff4f962c1c99f0ccf85d07e4a80988e1646fca840345828a5300c`  
		Last Modified: Fri, 11 Dec 2026 00:58:31 GMT  
		Size: 1.3 KB (1336 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6bf57b23bd9917ea93fd4e778fb06e0c154d3decb0fe2557184d48dc35ce6555`  
		Last Modified: Fri, 11 Dec 2026 00:58:31 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3542a6d3fc9f9566768f0f2c6791b5d7a68c0a48544d6d530058a2f20d00e126`  
		Last Modified: Fri, 11 Dec 2026 00:58:30 GMT  
		Size: 1.3 KB (1320 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2fe5b8917577a172c2453238af41daaaf0da2500dc83452ac98309e14e5dc847`  
		Last Modified: Fri, 11 Dec 2026 00:58:30 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:10e3217adf00e0bbdea03448378b9469b96d79637420687629941973af121fce`  
		Last Modified: Fri, 11 Dec 2026 00:58:29 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0e971d6056e8d282a4c3df012595f2ae6100a85194544c44d8e9455398e54eab`  
		Last Modified: Fri, 11 Dec 2026 00:58:28 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:117e850bebe24e51dd9d58f4efbe19d9c38483574baf7f35a964db00cac15953`  
		Last Modified: Fri, 11 Dec 2026 00:58:29 GMT  
		Size: 343.6 KB (343565 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:535c97381ecc3dff4a6f519131a5438ac02b9480ad66f82c19c9e0dbec533aff`  
		Last Modified: Fri, 11 Dec 2026 00:58:29 GMT  
		Size: 12.9 MB (12910279 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:aadd9c555c40096512e5ec4ba24a08402cf36f39a80ec7729040faba9798a3f6`  
		Last Modified: Fri, 11 Dec 2026 00:58:27 GMT  
		Size: 356.4 KB (356419 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f52cc5d6bca748aee60d3b1ef3b7ada9753d331ad65bb865f9c45f8cd14366f8`  
		Last Modified: Fri, 11 Dec 2026 00:58:27 GMT  
		Size: 1.3 KB (1300 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:830be96b5f77db8666aad2648c5765f5505429c1ed15038de39a743fbf09b832`  
		Last Modified: Fri, 11 Dec 2026 00:58:27 GMT  
		Size: 4.4 MB (4376270 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d51417543121a4ad7db40980d073df7d3a3520ab3c413db87902e8cc5a8b1022`  
		Last Modified: Fri, 11 Dec 2026 00:58:26 GMT  
		Size: 1.3 KB (1335 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1182e248009268cdd38b7fb63a850a6c24aedfecaa8fdcd4011ded98980af81b`  
		Last Modified: Fri, 11 Dec 2026 00:58:32 GMT  
		Size: 10.8 MB (10823461 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:60ea8da32e20725879952e103fad8ec2af0a54b5aa7c522611ca8ffa5f59d603`  
		Last Modified: Fri, 11 Dec 2026 00:58:25 GMT  
		Size: 352.1 KB (352065 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7d45d34671444ce89b2f64df6688ae222e678daf5d0cd5642aef0e1c8dd9f956`  
		Last Modified: Fri, 11 Dec 2026 00:58:25 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f83d91941fe327b4881214ca60716f703234eee3732a2adab29a6c31cc1bda14`  
		Last Modified: Fri, 11 Dec 2026 00:58:25 GMT  
		Size: 361.2 KB (361197 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:89c9e7729d4457ae16eae3ca7fd4b6cb51fedf0e3277c140aa5b13c7a2f03b68`  
		Last Modified: Fri, 11 Dec 2026 00:58:25 GMT  
		Size: 375.2 KB (375219 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fc63794dc8665caafc000350164915f7b7b92317fad5c10d46acc146269c51f1`  
		Last Modified: Fri, 11 Dec 2026 00:58:24 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
