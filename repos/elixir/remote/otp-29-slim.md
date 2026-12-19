## `elixir:otp-29-slim`

```console
$ docker pull elixir@sha256:b0ed13f6f3da4c358e59ae2f3151fec9840064fb96a3f4fe29be3f923ba51cea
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

### `elixir:otp-29-slim` - linux; amd64

```console
$ docker pull elixir@sha256:e162e91a44beeada99a73ed4110c5e5ad166169031d2efcb2f4dea8c711e8d2e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **138.7 MB (138682890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25fe5a44828a3117c4f763ebeca78a12f9016a3956f3ec0fc0be554115bd4098`
-	Default Command: `["iex"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:54 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:42:54 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 02:42:54 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:54 GMT
CMD ["erl"]
# Sat, 19 Dec 2026 03:45:09 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Sat, 19 Dec 2026 03:45:09 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:45:09 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:891b527307f9917f9412db669b732022f8a0f41f3953544a6110220b2b3b3082`  
		Last Modified: Sat, 19 Dec 2026 02:43:08 GMT  
		Size: 80.6 MB (80564440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f3f36cb15273874f61175873f55a2e59e46bbb5783bdb0a70dff0e451da6cb6`  
		Last Modified: Sat, 19 Dec 2026 03:45:19 GMT  
		Size: 8.6 MB (8614458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:0870e9ee8b68a2806bc4cc4e83dc77d8f6586c91dd71ff17eb960376ae0e65a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3323419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bc47eb5c4fa298365634e1ff1756a20c0b8baca3c95b22d73e1e6b1ac7ca139`

```dockerfile
```

-	Layers:
	-	`sha256:7780bbd72896950418640a58cb4d47b59bf88295cd2a2ee15c7477027a207733`  
		Last Modified: Sat, 19 Dec 2026 03:45:19 GMT  
		Size: 3.3 MB (3312785 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c1264ce7f4ff80b6eb8fc2b98a16414ee0bb164edee142bd1b2fd93438964e1`  
		Last Modified: Sat, 19 Dec 2026 03:45:19 GMT  
		Size: 10.6 KB (10634 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-slim` - linux; arm variant v7

```console
$ docker pull elixir@sha256:0e6eb5dd2c366ac7923438b8817c309d24b7cd114ec66f3049d5d022c4048ace
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.1 MB (133075960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:091cadcb3be0d54313db377c4cfab68610a0a53e2aac10de881e7a771d2d653a`
-	Default Command: `["iex"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 21:28:39 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Wed, 09 Dec 2026 21:28:39 GMT
LABEL org.opencontainers.image.version=29.2
# Wed, 09 Dec 2026 21:28:39 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:28:39 GMT
CMD ["erl"]
# Wed, 09 Dec 2026 21:39:10 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Wed, 09 Dec 2026 21:39:10 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:39:10 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e82fc7345ef00822a57af5ee829fa1d4a4b57e81f972314778c355ab2a07900a`  
		Last Modified: Wed, 09 Dec 2026 21:28:54 GMT  
		Size: 78.6 MB (78622729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947d069c3ebeb82e959bab36e7fcfe25708a55e13282c549a9cd07d159ca96bc`  
		Last Modified: Wed, 09 Dec 2026 21:39:19 GMT  
		Size: 8.6 MB (8614434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:e1ee5356aa8409da53a510dc0a4754027cf748ca5aee856b1558a6e5ee171d1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3312907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0035193cf3b5cc138e2a33e6cef1d9adaa531879abd8c51fe741cc0f683ec6a7`

```dockerfile
```

-	Layers:
	-	`sha256:c23d7180b4a3246fb7ca34ab333b095e6f5106cd64c3630203db6e12307ab500`  
		Last Modified: Wed, 09 Dec 2026 21:39:19 GMT  
		Size: 3.3 MB (3302179 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b6cad59f4e1aa9a5f45c5781e10392a4a46c676340853204ffb9a93a2255975`  
		Last Modified: Wed, 09 Dec 2026 21:39:18 GMT  
		Size: 10.7 KB (10728 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-slim` - linux; arm64 variant v8

```console
$ docker pull elixir@sha256:ae6df283c916a86ee880944e55da008a9bccf8264d56ac634fc4b27bf38306aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **137.5 MB (137501031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0e68507acb031c1f8deede4fb0ac43fbb1e296e4fa2213c1409a62d6f276865`
-	Default Command: `["iex"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:47:25 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:47:25 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 02:47:25 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:25 GMT
CMD ["erl"]
# Sat, 19 Dec 2026 03:57:33 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Sat, 19 Dec 2026 03:57:33 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:57:33 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31d917fe0b6e64107935907e3c735929efd223da230ce07a71dfd106f6df80af`  
		Last Modified: Sat, 19 Dec 2026 02:47:40 GMT  
		Size: 79.0 MB (79018631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d18d044bcf8e1882596cc8cda6249ed609dbf6284d4455b2e1871547115c564e`  
		Last Modified: Sat, 19 Dec 2026 03:57:42 GMT  
		Size: 8.6 MB (8614335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:2cbc1ff136d11af518fed0aa57edb812763fe1bca18012a16618e3e4441bd9d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3324485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e4aa89e30012c0d2fd6c6a974c199dd7c9989a0b3e8ca3e78856157f050c85f`

```dockerfile
```

-	Layers:
	-	`sha256:a3c69ceda08a76adca487c34741850bb80352b4db3892495638868c6d9a5ae31`  
		Last Modified: Sat, 19 Dec 2026 03:57:42 GMT  
		Size: 3.3 MB (3313723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:24243e2879d758ffc958a2eb723737074e8c161351184924ee098d12f861af20`  
		Last Modified: Sat, 19 Dec 2026 03:57:42 GMT  
		Size: 10.8 KB (10762 bytes)  
		MIME: application/vnd.in-toto+json

### `elixir:otp-29-slim` - linux; 386

```console
$ docker pull elixir@sha256:8993baa8287b45cbe132b71711a5a9ad05d3670ccef8ddd3a155c66e3fb8d131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **139.5 MB (139470640 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:204e833a181d2fd540d3cfbede8d5d2b35d2d71603edddd04510266ff4e324a8`
-	Default Command: `["iex"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 21:25:54 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Wed, 09 Dec 2026 21:25:54 GMT
LABEL org.opencontainers.image.version=29.2
# Wed, 09 Dec 2026 21:25:54 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:25:54 GMT
CMD ["erl"]
# Wed, 09 Dec 2026 21:36:23 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Wed, 09 Dec 2026 21:36:23 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:36:23 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94db4edb40306d29b7cf56bdc9c34fcc47046f09f68362cad1c6d2829f825d3d`  
		Last Modified: Wed, 09 Dec 2026 21:26:07 GMT  
		Size: 79.9 MB (79930723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fea7189b2dbe306e655b973ebb39e32d7e9ab66944e73bbff39e77638ac3e14`  
		Last Modified: Wed, 09 Dec 2026 21:36:32 GMT  
		Size: 8.6 MB (8614472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:485378801be241005bba1873c9bbc6ada47debb50573c5bf494804fa575b4cc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3308506 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:005b036287592e4ef54a0b78e22fecbe74ddc691a530b46930ff8ebf4147a319`

```dockerfile
```

-	Layers:
	-	`sha256:4cd7392aeb0395543a32f9471e6d737745d204f3e70f3df6f93f963c68be8bee`  
		Last Modified: Wed, 09 Dec 2026 21:36:32 GMT  
		Size: 3.3 MB (3297914 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc11fe1cc03da41598c8d2f48d73439e46c57ff34a8feafb645535943f3f9d27`  
		Last Modified: Wed, 09 Dec 2026 21:36:31 GMT  
		Size: 10.6 KB (10592 bytes)  
		MIME: application/vnd.in-toto+json
