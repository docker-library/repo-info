## `elixir:otp-29-alpine`

```console
$ docker pull elixir@sha256:fe198b3efe7cd206a4489d1ec043d6691bf4b95f59993714343dedf32b8bb86c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `elixir:otp-29-alpine` - linux; amd64

```console
$ docker pull elixir@sha256:62e098016054459bb09b99d1d9f939ce07591694549cac46d7ab59d5cbb0c226
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.1 MB (65128418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e38ad9e1889f682766f31a8982eba0395b6a7bb3a95fd2c2b43968e946c15b3d`
-	Default Command: `["iex"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:43:33 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:33 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:43:33 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& apk add --no-cache --virtual .fetch-deps 		curl 		ca-certificates 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& apk add --no-cache --virtual .build-deps 		dpkg-dev dpkg 		gcc 		g++ 		libc-dev 		linux-headers 		make 		autoconf 		ncurses-dev 		openssl-dev 		unixodbc-dev 		lksctp-tools-dev 		tar 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(getconf _NPROCESSORS_ONLN) 	  && make install ) 	&& rm -rf $ERL_TOP 	&& find /usr/local -regex '/usr/local/lib/erlang/\(lib/\|erts-\).*/\(man\|doc\|obj\|c_src\|emacs\|info\|examples\)' | xargs rm -rf 	&& { find /usr/local -name src | xargs -r find | grep -v '\.hrl$' | xargs rm -v || true; } 	&& { find /usr/local -name src | xargs -r find | xargs rmdir -vp || true; } 	&& scanelf --nobanner -E ET_EXEC -BF '%F' --recursive /usr/local | xargs -r strip --strip-all 	&& scanelf --nobanner -E ET_DYN -BF '%F' --recursive /usr/local | xargs -r strip --strip-unneeded 	&& runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "${REBAR3_DOWNLOAD_SHA256}  rebar3-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/rebar3-src 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apk add --virtual .erlang-rundeps 		$runDeps 		lksctp-tools 		ca-certificates 	&& apk del .fetch-deps .build-deps # buildkit
# Tue, 22 Dec 2026 00:43:33 GMT
CMD ["erl"]
# Tue, 22 Dec 2026 01:18:27 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Tue, 22 Dec 2026 01:18:27 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apk add --no-cache --virtual .build-deps $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apk del .build-deps # buildkit
# Tue, 22 Dec 2026 01:18:27 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2222250509e275a045ea48dc42aeb91c55ee63afbb716fdbc4f346592a1c769`  
		Last Modified: Tue, 22 Dec 2026 00:43:42 GMT  
		Size: 53.1 MB (53097252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b996d625aee209981ae928d0a149a9901782a4e379d8ec5c50b414132f1c490`  
		Last Modified: Tue, 22 Dec 2026 01:18:33 GMT  
		Size: 8.2 MB (8157349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-alpine` - unknown; unknown

```console
$ docker pull elixir@sha256:05cd3bcc8dff8794b3090b3d386bbb95ba65e1e41ef7368a7aaa6451392b3d3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **282.9 KB (282860 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:804366c5c5f589a1938e6cdfbfd415832cb9c9d63ddbe195f3e192cd478448df`

```dockerfile
```

-	Layers:
	-	`sha256:2f9264b1f0c24af9f08af89f305139fd2991a6644ff4a66549da551a420e3380`  
		Last Modified: Tue, 22 Dec 2026 01:18:33 GMT  
		Size: 272.5 KB (272473 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:500f386e72a70746c0e629ed6b7fe6505abeaf7392cf11b97051d4410ac56df7`  
		Last Modified: Tue, 22 Dec 2026 01:18:33 GMT  
		Size: 10.4 KB (10387 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-alpine` - linux; arm variant v7

```console
$ docker pull elixir@sha256:a855b5183359f04e8d52cb17754c91a752694eb1e76973d145a6f54e50f85e1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62063697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1c7242228093aad7acd37fdc00ac4b04f3331831206b8b183d43f4e56083f38`
-	Default Command: `["iex"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:40:41 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:40:41 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:40:41 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& apk add --no-cache --virtual .fetch-deps 		curl 		ca-certificates 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& apk add --no-cache --virtual .build-deps 		dpkg-dev dpkg 		gcc 		g++ 		libc-dev 		linux-headers 		make 		autoconf 		ncurses-dev 		openssl-dev 		unixodbc-dev 		lksctp-tools-dev 		tar 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(getconf _NPROCESSORS_ONLN) 	  && make install ) 	&& rm -rf $ERL_TOP 	&& find /usr/local -regex '/usr/local/lib/erlang/\(lib/\|erts-\).*/\(man\|doc\|obj\|c_src\|emacs\|info\|examples\)' | xargs rm -rf 	&& { find /usr/local -name src | xargs -r find | grep -v '\.hrl$' | xargs rm -v || true; } 	&& { find /usr/local -name src | xargs -r find | xargs rmdir -vp || true; } 	&& scanelf --nobanner -E ET_EXEC -BF '%F' --recursive /usr/local | xargs -r strip --strip-all 	&& scanelf --nobanner -E ET_DYN -BF '%F' --recursive /usr/local | xargs -r strip --strip-unneeded 	&& runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "${REBAR3_DOWNLOAD_SHA256}  rebar3-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/rebar3-src 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apk add --virtual .erlang-rundeps 		$runDeps 		lksctp-tools 		ca-certificates 	&& apk del .fetch-deps .build-deps # buildkit
# Tue, 22 Dec 2026 00:40:41 GMT
CMD ["erl"]
# Tue, 22 Dec 2026 01:20:03 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Tue, 22 Dec 2026 01:20:03 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apk add --no-cache --virtual .build-deps $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apk del .build-deps # buildkit
# Tue, 22 Dec 2026 01:20:03 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fbaee05fa1a1735b339a2c32afdeb1a1be9d730fb8072283d467bf1bd786f51`  
		Last Modified: Tue, 22 Dec 2026 00:40:50 GMT  
		Size: 50.6 MB (50619930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d672d7d6241252298d161bb44b3fd2d41e90d8bba8ea9f621e5655ce3c802a3d`  
		Last Modified: Tue, 22 Dec 2026 01:20:09 GMT  
		Size: 8.2 MB (8157239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-alpine` - unknown; unknown

```console
$ docker pull elixir@sha256:2af8b74ac4343fc92bcb12e823681ba29f8d12921f7e4e39eadea3b719d01fb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.2 KB (280172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9197e42a1378488cb31c95af7c79cf223456b3628ede1fd0acbabc2b284c40e`

```dockerfile
```

-	Layers:
	-	`sha256:a3dc2d765047b0e50d258b7129de185b89755ebb30ecc6adacd531707a3b738e`  
		Last Modified: Tue, 22 Dec 2026 01:20:09 GMT  
		Size: 269.7 KB (269689 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1eb455993cb933ae9217704c1c658291de571cc8cce92a560d79c540d9487d75`  
		Last Modified: Tue, 22 Dec 2026 01:20:09 GMT  
		Size: 10.5 KB (10483 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-alpine` - linux; arm64 variant v8

```console
$ docker pull elixir@sha256:3881ea3dd6d6f77c196b0c0d4e371046726fa6f948f14e375ac68dbc3eebae38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.2 MB (65247920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b691261bda54ca4eed30605c61a74b9f3fff635703e77c1aef13cba7c786f02a`
-	Default Command: `["iex"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:43:36 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:36 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:43:36 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& apk add --no-cache --virtual .fetch-deps 		curl 		ca-certificates 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& apk add --no-cache --virtual .build-deps 		dpkg-dev dpkg 		gcc 		g++ 		libc-dev 		linux-headers 		make 		autoconf 		ncurses-dev 		openssl-dev 		unixodbc-dev 		lksctp-tools-dev 		tar 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(getconf _NPROCESSORS_ONLN) 	  && make install ) 	&& rm -rf $ERL_TOP 	&& find /usr/local -regex '/usr/local/lib/erlang/\(lib/\|erts-\).*/\(man\|doc\|obj\|c_src\|emacs\|info\|examples\)' | xargs rm -rf 	&& { find /usr/local -name src | xargs -r find | grep -v '\.hrl$' | xargs rm -v || true; } 	&& { find /usr/local -name src | xargs -r find | xargs rmdir -vp || true; } 	&& scanelf --nobanner -E ET_EXEC -BF '%F' --recursive /usr/local | xargs -r strip --strip-all 	&& scanelf --nobanner -E ET_DYN -BF '%F' --recursive /usr/local | xargs -r strip --strip-unneeded 	&& runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "${REBAR3_DOWNLOAD_SHA256}  rebar3-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/rebar3-src 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apk add --virtual .erlang-rundeps 		$runDeps 		lksctp-tools 		ca-certificates 	&& apk del .fetch-deps .build-deps # buildkit
# Tue, 22 Dec 2026 00:43:36 GMT
CMD ["erl"]
# Tue, 22 Dec 2026 01:19:16 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Tue, 22 Dec 2026 01:19:16 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apk add --no-cache --virtual .build-deps $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apk del .build-deps # buildkit
# Tue, 22 Dec 2026 01:19:16 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:409392d1cc03378e0ae78d927b30102919fb2fdbac22d0b6d089914cd0864618`  
		Last Modified: Tue, 22 Dec 2026 00:43:45 GMT  
		Size: 52.9 MB (52881321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42539b8f5427ad62be83badff946ee46da85166e1651ddda5ec41cd0cf4a0038`  
		Last Modified: Tue, 22 Dec 2026 01:19:23 GMT  
		Size: 8.2 MB (8157387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-alpine` - unknown; unknown

```console
$ docker pull elixir@sha256:e0e1603a3ca216c8b3ab4a5d21abb2891349dd75f85056752418236df0e9476f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 KB (283181 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13b629e9d727aeb8a31b0bfd8ad45242ca781b69c9ec2136784e8243dc059f76`

```dockerfile
```

-	Layers:
	-	`sha256:6faf3689ca7a463e6c22f7388838443a217e4ac6a48f81e4b78140af7315b5dc`  
		Last Modified: Tue, 22 Dec 2026 01:19:23 GMT  
		Size: 272.7 KB (272667 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50ab3a36526501f78d95ba12d45dbc12f34e43ebe905500d7ae0f425459533dd`  
		Last Modified: Tue, 22 Dec 2026 01:19:23 GMT  
		Size: 10.5 KB (10514 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-alpine` - linux; 386

```console
$ docker pull elixir@sha256:57b85d6740da6f49ad7a12443e117f1651dabf1b53aca50aaa4ce9c1234b072f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.3 MB (63326069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d700733625022e01338bb3ec93747b5d7331b8070e8ca9c47f9216ab1fe52187`
-	Default Command: `["iex"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Tue, 22 Dec 2026 00:40:54 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:40:54 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:40:54 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& apk add --no-cache --virtual .fetch-deps 		curl 		ca-certificates 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& apk add --no-cache --virtual .build-deps 		dpkg-dev dpkg 		gcc 		g++ 		libc-dev 		linux-headers 		make 		autoconf 		ncurses-dev 		openssl-dev 		unixodbc-dev 		lksctp-tools-dev 		tar 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(getconf _NPROCESSORS_ONLN) 	  && make install ) 	&& rm -rf $ERL_TOP 	&& find /usr/local -regex '/usr/local/lib/erlang/\(lib/\|erts-\).*/\(man\|doc\|obj\|c_src\|emacs\|info\|examples\)' | xargs rm -rf 	&& { find /usr/local -name src | xargs -r find | grep -v '\.hrl$' | xargs rm -v || true; } 	&& { find /usr/local -name src | xargs -r find | xargs rmdir -vp || true; } 	&& scanelf --nobanner -E ET_EXEC -BF '%F' --recursive /usr/local | xargs -r strip --strip-all 	&& scanelf --nobanner -E ET_DYN -BF '%F' --recursive /usr/local | xargs -r strip --strip-unneeded 	&& runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "${REBAR3_DOWNLOAD_SHA256}  rebar3-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/src/rebar3-src 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apk add --virtual .erlang-rundeps 		$runDeps 		lksctp-tools 		ca-certificates 	&& apk del .fetch-deps .build-deps # buildkit
# Tue, 22 Dec 2026 00:40:54 GMT
CMD ["erl"]
# Tue, 22 Dec 2026 00:54:53 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Tue, 22 Dec 2026 00:54:53 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apk add --no-cache --virtual .build-deps $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apk del .build-deps # buildkit
# Tue, 22 Dec 2026 00:54:53 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7d57160aaf65af5514f04c592556649db08170ca45cbbe30e0ea18b0b0cb036`  
		Last Modified: Tue, 22 Dec 2026 00:41:03 GMT  
		Size: 51.5 MB (51472684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09673540bb84bfd817e4f4229f1c0041269a82d3ce2c986519cf21e6118283ab`  
		Last Modified: Tue, 22 Dec 2026 00:54:59 GMT  
		Size: 8.2 MB (8157156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-alpine` - unknown; unknown

```console
$ docker pull elixir@sha256:ef7dc52e111c207cbe933486937ce2c1e8d22c2c0b89a39951ec4f1c692a4d56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **276.6 KB (276579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3417a802c8b3617112f419bf9b1faaa0e2d2113c61780d43cc7280e471bf0952`

```dockerfile
```

-	Layers:
	-	`sha256:2f99d71b139437eaec7870ab19a3dac2262dfe539c0843eb19b621c4cca5c8db`  
		Last Modified: Tue, 22 Dec 2026 00:54:59 GMT  
		Size: 266.2 KB (266234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:989aea10193a58bdae187f948475971da523dd61210bad56af0272cac219be23`  
		Last Modified: Tue, 22 Dec 2026 00:54:59 GMT  
		Size: 10.3 KB (10345 bytes)  
		MIME: application/vnd.in-toto+json
