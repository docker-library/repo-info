## `erlang:28-slim`

```console
$ docker pull erlang@sha256:06af40705f54440f4c9770f82071dc5b6d9dc70b86f42a38746becb3f92d934e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `erlang:28-slim` - linux; amd64

```console
$ docker pull erlang@sha256:ecef7fe5e3dfeb69f94f75abb2fd939aa54a1e8e989895ebbc7c9b3de9ee985b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.6 MB (128621194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9700400c2cd3f2f47119869beb16e82263227a0c86d7fc43db0fb986888c18fb`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:03 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:43:03 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 02:43:03 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:03 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a966d031060d26dac7ba37245ea2df8a6bbfc64e25eed2ada760333bf98537`  
		Last Modified: Sat, 19 Dec 2026 02:43:18 GMT  
		Size: 79.1 MB (79117202 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:f4f31eb5067a920776b900c4a6b9297b5ca5d88a761ec4c6431b3f64fe20e6ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3318529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7de1633da44429090a81c3b29cd5ea0db2e44ed59425ad0d157168e546df208`

```dockerfile
```

-	Layers:
	-	`sha256:5e6112c8773bc130246f43a4a498dc0b26ba987b37ef835ed2596beba5e19a55`  
		Last Modified: Sat, 19 Dec 2026 02:43:16 GMT  
		Size: 3.3 MB (3304885 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ed481a72ec22511b56a641ff740fd783f2e4fc858d9b1bd9cee3a2354424c50`  
		Last Modified: Sat, 19 Dec 2026 02:43:16 GMT  
		Size: 13.6 KB (13644 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm variant v5

```console
$ docker pull erlang@sha256:752cf886cf36f7eb30cc9425f89271bddc62e014c199a6ca93b72d8c811e9908
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.3 MB (117274302 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:839e08e1cd2dfc1229d839a8ce94c1e4f5b20d59aa39633d6993e48885c55ce0`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:46:07 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:46:07 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 02:46:07 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:46:07 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fcf22882ea5b79c108312514b764c6e5a02bea700aa2f072853b8317f05307`  
		Last Modified: Sat, 19 Dec 2026 02:46:21 GMT  
		Size: 69.6 MB (69601896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:07754497acf29fc85e4a8ee83f2b403c670ec119247311f72841518ad2303f5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3323037 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16cb2a320d213c23d9e8fb635563289dfad572e35241753a45fc84ba933a0f05`

```dockerfile
```

-	Layers:
	-	`sha256:5f6fdce4b64c54dd05f0834c89ac2c7872ce4d19a91117a5a6a3fa431106a5e5`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 3.3 MB (3309313 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:703bdd2ba88a3d28e93df8a08ca33a541a8b7f10c15ce83cf3f49d9d4f32ee60`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 13.7 KB (13724 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:683b939cbfa1a31fc60ae8fe16c9144547fd7b516377e0487c30dac41a179870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115130172 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f879c669b33461f882aa9cf6a421385181e76079832b07f5fedba5f533efd8a8`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:54 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 03:21:54 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 03:21:54 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:54 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef785e1b2e486039bf3ec1df6fd94c448d15170e6eb9474e61dd5572f5bd3a4e`  
		Last Modified: Sat, 19 Dec 2026 03:22:08 GMT  
		Size: 69.2 MB (69190552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:3ecc20c1056806a8a3e55a9e935f2ffc21cf7cca245807aa226ed342416dcc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320025 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43ccb709e82a095907042aa2a18f8f7fd49eb33524bf9b4e81c424448b167b7f`

```dockerfile
```

-	Layers:
	-	`sha256:0f2ee142094046be3c883a31bff46fc80fa2417d58451cad704f292b802bc1d5`  
		Last Modified: Sat, 19 Dec 2026 03:22:06 GMT  
		Size: 3.3 MB (3306301 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ba42d11a27d3d66c5f384e2eb0179521d29ee0756c44e374ae5644c3842b785`  
		Last Modified: Sat, 19 Dec 2026 03:22:05 GMT  
		Size: 13.7 KB (13724 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:d77a47bc8290e43e04a899a91eab00f0ef6cc7c46212141b1812febb80dc7ca4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.5 MB (127532234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e62581c94488f0e55e56dcaa69aff48e3301035ccbac439941eb109472d80b0`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:47:25 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:47:25 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 02:47:25 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:25 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64183dfb865a00a457ac41978ffbcd82ceeda12f794844664b9916ebfbf8c26a`  
		Last Modified: Sat, 19 Dec 2026 02:47:40 GMT  
		Size: 77.7 MB (77664169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:24a1e6d7614b6707bfa7fbbdc1bdbe014971574e4aa7fb957685c79af7a008a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319547 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34c2ca8885f56e514c1c842c7fbd3bf847abbea949865c5535ed4a3ff526ede2`

```dockerfile
```

-	Layers:
	-	`sha256:cabbfecb5cec62c1c1a5ae8d98c151bb4865f9867161ad31d8889d6693b94bb8`  
		Last Modified: Sat, 19 Dec 2026 02:47:38 GMT  
		Size: 3.3 MB (3305799 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44ffd63a8a9a96c271e27283670b2207af7f75d57cc7a5284de128269a46c15a`  
		Last Modified: Sat, 19 Dec 2026 02:47:38 GMT  
		Size: 13.7 KB (13748 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; 386

```console
$ docker pull erlang@sha256:3226b346776907f023b59ae917ef78949b4fc62afb6a21eb88e0aca46adf37df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.6 MB (120638285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fdda641627328142f0e1234aea4a4448def11508a5f94bbf6c133e7117c15bd`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:41:22 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:41:22 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:41:22 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:41:22 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9381a9b01300707ee0a641094bb320acaa91c3048a0018b2acb4a7b06f1c99cd`  
		Last Modified: Tue, 22 Dec 2026 00:41:36 GMT  
		Size: 69.6 MB (69616855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:58d3878480ecabbe5628e029f5d679651d22a699456b81ca24effbe476148a1f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3315599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8f3a26daa298d61c4cad196bc4c84cd59e9d0e16b26fa6956f4187cad5727f8`

```dockerfile
```

-	Layers:
	-	`sha256:089bb9b0433630be8c07c555bb790997b6d4efe4a4699473ac663fe0171eabee`  
		Last Modified: Tue, 22 Dec 2026 00:41:34 GMT  
		Size: 3.3 MB (3301987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93c44a18bbe508557a4b033a32a003453214e95ba83c30c87c0d242d01b56a7e`  
		Last Modified: Tue, 22 Dec 2026 00:41:34 GMT  
		Size: 13.6 KB (13612 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; ppc64le

```console
$ docker pull erlang@sha256:ca0f6d9fa8739dffcb31986bec93e6f77e7b7b20d05bb66c0372304b5ef7dead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.9 MB (123875596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bffd4544f5e28eec795586b8302549132e46810728ccb98079db01882874297`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:53:04 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 04:53:04 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 04:53:04 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:53:04 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98f775d20fef0417bf63487cc9ff3f46a4a6480cf804693fd1ce44450d612157`  
		Last Modified: Sat, 19 Dec 2026 04:53:30 GMT  
		Size: 70.6 MB (70562597 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:6846d6e463cb66b0a760f969f04d710a0711ac5e53611ea58f6c69cbf7dcf4ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3322322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5aafcde99db08b20e4fe5a1ec93482b1beec51a8bb167b28b40cdabd5a84d95`

```dockerfile
```

-	Layers:
	-	`sha256:6918b36f84a8578172bc86672775fc1c83bf6a58f84102cf17e60aeaa69d0009`  
		Last Modified: Sat, 19 Dec 2026 04:53:28 GMT  
		Size: 3.3 MB (3308634 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d75d16f4c60700b25547cda8bedef3d4b8803dc5944befed9494275ea4de0769`  
		Last Modified: Sat, 19 Dec 2026 04:53:28 GMT  
		Size: 13.7 KB (13688 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; s390x

```console
$ docker pull erlang@sha256:d795bc381c8725edbd69922bcaf5bc500ec56647e43cbfe5abfa1fe35b97a581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.0 MB (120022354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:180f5acfa8247c7827f5a549560932b4553d3b8b808e1b3299c781adfa1ade78`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:25:07 GMT
ENV OTP_VERSION=28.5.0.10 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 03:25:07 GMT
LABEL org.opencontainers.image.version=28.5.0.10
# Sat, 19 Dec 2026 03:25:07 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b90f92a1be8a55b0c8ce02080ca76350214513817ee9f83e20a5a4c7f03bfe39" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:25:07 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8efbbc0e384683ca13fa04c59970889e6244f345bf50e8e43bb39c98c48b9fd0`  
		Last Modified: Sat, 19 Dec 2026 03:25:26 GMT  
		Size: 70.5 MB (70450648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:43130849f7a85f43771723ce41b22fbaaab6ccf9f4c0e9a75f8f4ee5167cf390
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:171d8f382e159e1466ddc987fd1e1786d265b1025c81626a6a8e8212ea5c26dd`

```dockerfile
```

-	Layers:
	-	`sha256:5b620721f2df15cf332c5a6fec22e5dd2e114e90d3a9614db24819caa7771130`  
		Last Modified: Sat, 19 Dec 2026 03:25:24 GMT  
		Size: 3.3 MB (3306326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2131c914ea2a136086df5fe9d6fa7c241b701d7503e3f9515166445dade281ec`  
		Last Modified: Sat, 19 Dec 2026 03:25:24 GMT  
		Size: 13.6 KB (13644 bytes)  
		MIME: application/vnd.in-toto+json
