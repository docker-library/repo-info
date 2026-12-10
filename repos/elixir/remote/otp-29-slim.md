## `elixir:otp-29-slim`

```console
$ docker pull elixir@sha256:88ed0635dc7159f4429349e4b941f06df01deb3e998d75f30386594f2ec19d3b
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
$ docker pull elixir@sha256:23e13c1a732300d6303cd288f4eac93de59cbc161b6509fafadf38359feb26f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **148.3 MB (148307906 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7686f68888e5c70ea3d3648e43c9a64210eda4f8c8c339de48c33bd64d352216`
-	Default Command: `["iex"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 21:20:40 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Wed, 09 Dec 2026 21:20:40 GMT
LABEL org.opencontainers.image.version=29.2
# Wed, 09 Dec 2026 21:20:40 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:20:40 GMT
CMD ["erl"]
# Wed, 09 Dec 2026 21:28:06 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Wed, 09 Dec 2026 21:28:06 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:28:06 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba7e1d1267997c8a58c4996a1f1d807eb3db7460d5aaf28a9c042c486b901905`  
		Last Modified: Wed, 09 Dec 2026 21:20:55 GMT  
		Size: 90.3 MB (90283503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b841d05ff12ff546205592d30c9123f7e2bf7761fcca3f249d66edf12d6ac01c`  
		Last Modified: Wed, 09 Dec 2026 21:28:13 GMT  
		Size: 8.6 MB (8615115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:454be5d8f287fdb878a856802297162d5a95fcb3247f75bea2f06056caf5d7f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3311380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffd4fb885cbfae77f00b6b1b994641e07f24a39223c227c9ed8a24e167abf546`

```dockerfile
```

-	Layers:
	-	`sha256:f34b19bcd3aceb392d7242bcf1b915af76ded832bd9e3d9d5320f733632473cf`  
		Last Modified: Wed, 09 Dec 2026 21:28:13 GMT  
		Size: 3.3 MB (3300747 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:838ae39d53df7c61b77bac960af52e80565a3bae074907ce8ee73ccf272ae8c1`  
		Last Modified: Wed, 09 Dec 2026 21:28:13 GMT  
		Size: 10.6 KB (10633 bytes)  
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
$ docker pull elixir@sha256:c4886cf062c0ad132f7cf7cd358b7c798a15ef3e89612b73aa05e46cf8159acf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **147.5 MB (147508214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d8c80299b65e75dcc1f112684093d13a3f7438a8efa4eccb544b7c0afeffe41`
-	Default Command: `["iex"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Wed, 09 Dec 2026 21:26:58 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Wed, 09 Dec 2026 21:26:58 GMT
LABEL org.opencontainers.image.version=29.2
# Wed, 09 Dec 2026 21:26:58 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:26:58 GMT
CMD ["erl"]
# Wed, 09 Dec 2026 21:39:56 GMT
ENV ELIXIR_VERSION=v1.20.5 LANG=C.UTF-8
# Wed, 09 Dec 2026 21:39:56 GMT
RUN set -xe 	&& ELIXIR_DOWNLOAD_URL="https://github.com/elixir-lang/elixir/archive/${ELIXIR_VERSION}.tar.gz" 	&& ELIXIR_DOWNLOAD_SHA256="3d99f2e129418800817e0e5a3ce4812c34537a32d50e37578189e90c79de7062" 	&& buildDeps=' 		ca-certificates 		curl 		make 	' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $buildDeps 	&& curl -fSL -o elixir-src.tar.gz $ELIXIR_DOWNLOAD_URL 	&& echo "$ELIXIR_DOWNLOAD_SHA256  elixir-src.tar.gz" | sha256sum -c - 	&& mkdir -p /usr/local/src/elixir 	&& tar -xzC /usr/local/src/elixir --strip-components=1 -f elixir-src.tar.gz 	&& rm elixir-src.tar.gz 	&& cd /usr/local/src/elixir 	&& make install clean 	&& find /usr/local/src/elixir/ -type f -not -regex "/usr/local/src/elixir/lib/[^\/]*/lib.*" -exec rm -rf {} + 	&& find /usr/local/src/elixir/ -type d -depth -empty -delete 	&& apt-get purge -y --auto-remove $buildDeps 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 09 Dec 2026 21:39:56 GMT
CMD ["iex"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1a968f40a6bfcc0075d81470cca8da7dcafbacd3700806d797067c863e44cd6`  
		Last Modified: Wed, 09 Dec 2026 21:27:14 GMT  
		Size: 89.1 MB (89123127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c02b529144a269e30957e13ce65b9857416fbb8c51707f2b91c61dd91a71c753`  
		Last Modified: Wed, 09 Dec 2026 21:40:05 GMT  
		Size: 8.6 MB (8615001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `elixir:otp-29-slim` - unknown; unknown

```console
$ docker pull elixir@sha256:707a4a7e23cc0898224570d61b58b3e4043ec92b24a241c78415f88d02ef6378
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3312419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f7bfedd64590641955c7f5f085d25be02721cb01d493f1d7ae2fa0d4ee87c6a`

```dockerfile
```

-	Layers:
	-	`sha256:dce34fb75b47f18687f5558a694e43bb28f10ad52de2884b47081fbdf4a3fd25`  
		Last Modified: Wed, 09 Dec 2026 21:40:05 GMT  
		Size: 3.3 MB (3301657 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ca36c16745220650d3542d141a4a8b5966d476e89fd42751ffafc27b65d9d70c`  
		Last Modified: Wed, 09 Dec 2026 21:40:05 GMT  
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
