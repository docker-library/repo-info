## `haxe:latest`

```console
$ docker pull haxe@sha256:9cf3d71deecff3d0250d74c389f4b931c06f74c09b6a98483b3155a02657bb34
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
$ docker pull haxe@sha256:ea29dbdbbbfd424cb80c3d690a23ce925c100095a8dae25b3d84a7b3cbe1a4c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **165.8 MB (165759142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c434b55821cfab3b22ec3182e9beeb722dd734d5758b9dd9114a28ffb79335c`
-	Default Command: `["haxe"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:15:52 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:52 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:52 GMT
ENV NEKO_VERSION=2.4.1
# Sat, 19 Dec 2026 04:17:07 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Sat, 19 Dec 2026 04:17:07 GMT
ENV HAXE_VERSION=4.3.7
# Sat, 19 Dec 2026 04:17:07 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Sat, 19 Dec 2026 04:20:13 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Sat, 19 Dec 2026 04:20:13 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3fce2b6c7d3c37fdf07034adab8a0bd91aadd9ddafa69b3003beae8122adec1`  
		Last Modified: Sat, 19 Dec 2026 04:20:19 GMT  
		Size: 1.5 MB (1489173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:087c2af27903fb81939d5319c6d2b734687be58e010941eae9d63d9d1ae0537e`  
		Last Modified: Sat, 19 Dec 2026 04:20:19 GMT  
		Size: 9.4 MB (9432771 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d997c12f5bde27e8e1445f86fb572c5ba071af8721d38e9bd6a30acc3502db2d`  
		Last Modified: Sat, 19 Dec 2026 04:20:20 GMT  
		Size: 11.7 MB (11701018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:9a1244a14a46b1e82e5792fdd0c39b1776a16dbd9aa0384006c3687118fed38d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.1 KB (19052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7efc9a7e0984056ff7294be0034c62f8c90d65c8a0af0a5fb40cdce48d4f819d`

```dockerfile
```

-	Layers:
	-	`sha256:792dc5805b64d10216a04c0002151bb0f9a5c683f1dc24511b7ca982a4471567`  
		Last Modified: Sat, 19 Dec 2026 04:20:19 GMT  
		Size: 19.1 KB (19052 bytes)  
		MIME: application/vnd.in-toto+json

### `haxe:latest` - linux; arm variant v7

```console
$ docker pull haxe@sha256:2c416dc44b48f413251418a32acfc434d385bbd7cd4d0d421210dda3ac498a0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **154.1 MB (154145921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ba8df38f90cf56e5cf392694d2902a0273f37c66eee71c36768df52899f6982`
-	Default Command: `["haxe"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:46:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:17:28 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:17:28 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:17:28 GMT
ENV NEKO_VERSION=2.4.1
# Sat, 19 Dec 2026 05:19:01 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Sat, 19 Dec 2026 05:19:01 GMT
ENV HAXE_VERSION=4.3.7
# Sat, 19 Dec 2026 05:19:01 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Sat, 19 Dec 2026 05:24:15 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Sat, 19 Dec 2026 05:24:15 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bad013d7a23ad217b11862c624ecd47480758b2eb200a2af68dc78247309143`  
		Last Modified: Sat, 19 Dec 2026 03:19:28 GMT  
		Size: 23.6 MB (23617596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a07981bf765391e8ecd2d541158d255d506803a9bc057f1d0e268b1cce50b9`  
		Last Modified: Sat, 19 Dec 2026 04:46:47 GMT  
		Size: 62.9 MB (62948932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c907d08dc0beaab13d1b37630c9ce326e7c5522b904a35a5b3ba3bce732226a9`  
		Last Modified: Sat, 19 Dec 2026 05:24:20 GMT  
		Size: 1.4 MB (1375130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e58954c2020a1cca57412663f037cba86b9a2e88978912084d6e9c8452cf404b`  
		Last Modified: Sat, 19 Dec 2026 05:24:20 GMT  
		Size: 9.1 MB (9099907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af0d598934c3a3cd5d2b9f65c546b566a34c588875dcd84c85944b0abd885b05`  
		Last Modified: Sat, 19 Dec 2026 05:24:20 GMT  
		Size: 11.2 MB (11164736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:909203a6ed4aba1ae39aa8bf71ea12cb02a9348df9d81c1af3e611e51677e827
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.2 KB (19166 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8edc3af6303eb1443ce4b6404227832b2a4ae4053e0b726a5c29b68c90a4850`

```dockerfile
```

-	Layers:
	-	`sha256:9ef1f5ea06e452e958525455dc75f6f7bc5b30d86ea227f211ce7ee7781f2390`  
		Last Modified: Sat, 19 Dec 2026 05:24:20 GMT  
		Size: 19.2 KB (19166 bytes)  
		MIME: application/vnd.in-toto+json

### `haxe:latest` - linux; arm64 variant v8

```console
$ docker pull haxe@sha256:7b29fadf91849bc31e2337526ee934b104a856bfd8add3546c7352893fc06e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.0 MB (167014264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8d9418b214ef35bb88c3d3c84fbb6309a876c94abe76a8a398d962e64306a5b`
-	Default Command: `["haxe"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:17:41 GMT
RUN apt-get update && apt-get install -y --no-install-recommends 		libgc1 		zlib1g 		libpcre2-8-0 		 		libmariadb3 		libsqlite3-0 		libmbedcrypto16 		libmbedtls21 		libmbedx509-7 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:17:41 GMT
ENV NEKO_VERSION=2.4.1
# Sat, 19 Dec 2026 04:19:09 GMT
RUN set -ex 	&& buildDeps=' 		gcc 		make 		cmake 		libgc-dev 		libssl-dev 		libpcre2-dev 		zlib1g-dev 		apache2-dev 		libmariadb-dev-compat 		libsqlite3-dev 		libmbedtls-dev 		libgtk-3-dev 	' 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends && rm -rf /var/lib/apt/lists/* 		&& wget -O neko.tar.gz "https://github.com/HaxeFoundation/neko/archive/v2-4-1/neko-2.4.1.tar.gz" 	&& echo "702282028190dffa2078b00cca515b8e2ba889186a221df2226d2b6deb3ffaca *neko.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/neko 	&& tar -xC /usr/src/neko --strip-components=1 -f neko.tar.gz 	&& rm neko.tar.gz 	&& cd /usr/src/neko 	&& cmake -DRELOCATABLE=OFF . 	&& make 	&& make install 		&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/neko ~/.cache # buildkit
# Sat, 19 Dec 2026 04:19:09 GMT
ENV HAXE_VERSION=4.3.7
# Sat, 19 Dec 2026 04:19:09 GMT
ENV HAXE_STD_PATH=/usr/local/share/haxe/std
# Sat, 19 Dec 2026 04:22:58 GMT
RUN set -ex 	&& buildDeps=' 		make 		ocaml 		ocaml-findlib 		zlib1g-dev 		libpcre2-dev 		libmbedtls-dev 		opam 		mccs 		m4 		unzip 		pkg-config 		libstring-shellquote-perl 		libipc-system-simple-perl 	' 	&& git clone --recursive --depth 1 --branch 4.3.7 "https://github.com/HaxeFoundation/haxe.git" /usr/src/haxe 	&& cd /usr/src/haxe 	&& mkdir -p $HAXE_STD_PATH 	&& cp -r std/* $HAXE_STD_PATH 	&& apt-get update && apt-get install -y $buildDeps --no-install-recommends 		&& opam init --compiler=4.14.2 --disable-sandboxing 	&& eval `opam env` 		&& opam pin add luv 0.5.14 --no-action 		&& ( [ -f /usr/src/haxe/opam ] || [ -f /usr/src/haxe/haxe.opam ] && opam install /usr/src/haxe --deps-only --assume-depexts --yes --ignore-constraints-on=luv || make opam_install ) 	&& make all tools 	&& mkdir -p /usr/local/bin 	&& cp haxe haxelib /usr/local/bin 	&& mkdir -p /haxelib 	&& cd / && haxelib setup /haxelib 		&& eval `opam env --revert` 	&& rm -rf ~/.opam 	&& rm -rf /var/lib/apt/lists/* 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /usr/src/haxe ~/.cache # buildkit
# Sat, 19 Dec 2026 04:22:58 GMT
CMD ["haxe"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e836b04773038d140577156eaef084ffcc7530f77f7f9b4c7637d3e64d8a3502`  
		Last Modified: Sat, 19 Dec 2026 04:23:04 GMT  
		Size: 1.5 MB (1487866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10e0b62dcd6abd9cda01c3c0e0f548480a36cfbb467bca232af9e547d7ec7db9`  
		Last Modified: Sat, 19 Dec 2026 04:23:04 GMT  
		Size: 9.4 MB (9378172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f322daaac964d5a2b8fdc5daa001e47cdae8ceb14ef83fc8fef639a19e6e60f9`  
		Last Modified: Sat, 19 Dec 2026 04:23:04 GMT  
		Size: 13.4 MB (13424374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `haxe:latest` - unknown; unknown

```console
$ docker pull haxe@sha256:8f8623f26149f027d018d18a6572bcd91cfb4a4e220fe799233dd4b38776a3e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.2 KB (19198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bfd6ba80d70aab3820cedd02b32715923ce4ffe9962fd425316948e89399be9`

```dockerfile
```

-	Layers:
	-	`sha256:086725de1991b3096239ed0590791378d6afa84ec6ec27132a1d79f76d1403b7`  
		Last Modified: Sat, 19 Dec 2026 04:23:03 GMT  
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
