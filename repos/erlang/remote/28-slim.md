## `erlang:28-slim`

```console
$ docker pull erlang@sha256:9f6e5b61e9947402e3f69758df4d465e3135c2bb9d9236998fb0e5f459c86e1c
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
$ docker pull erlang@sha256:ac95f09a816c1d7eb9d741d99dca4c1a4872bc15a3e567531ef26d1407f86212
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.6 MB (128637040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83a215a30cec8fbd546566a00fddce101f4c7e5659a6273556b500c4314ec9e9`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:43 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:43 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:43:43 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:43:43 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458d8dd80e0cf43f439de78fe20ecb87373cea39c366d497827ad027ef4acd17`  
		Last Modified: Tue, 22 Dec 2026 00:43:58 GMT  
		Size: 79.1 MB (79133048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:5c37f6c614971e3d3fb186e3314851c2e077eda5f35e70bbc82090e9be7d6a02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3318537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84deaa2930648e38b11cbeafee328953d2387929c02547a24978c4ce1a4949dd`

```dockerfile
```

-	Layers:
	-	`sha256:efecd3f19398190c66891406c2dce416f4b2f6084e21546ec36b6d1ddb0a21c2`  
		Last Modified: Tue, 22 Dec 2026 00:43:56 GMT  
		Size: 3.3 MB (3304894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:196dcd48e2b0f13cd32b4b8f33d39599d88df64c06d104cfbbc424179bfb53c7`  
		Last Modified: Tue, 22 Dec 2026 00:43:55 GMT  
		Size: 13.6 KB (13643 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm variant v5

```console
$ docker pull erlang@sha256:16af4e3db4628a5f4dbcf338d18d3ae18f7ece392b956c74b6f40bfde95c06e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.3 MB (117286541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:622b796c556f452e6e08c4f89c5ac148e53dde484e5eb5c81c71ce60d91995d3`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:48 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:48 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:43:48 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:43:48 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88aab0456f67f455b4173a3893a14fa78611e2266e97eb4c2ddc52fba2b636cd`  
		Last Modified: Tue, 22 Dec 2026 00:44:02 GMT  
		Size: 69.6 MB (69614135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:592d0bdd94a05a1cef29710a7535ae2fcae87b2102c7883128d5963525a16475
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3323045 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2669ba21eaf8703c30afd781fd2e11b6ebecb367f9385fd0fab8282aa8c0d3b9`

```dockerfile
```

-	Layers:
	-	`sha256:a1b8749a31c02cc9584512dc7efe373086e997979b0d8efb955e43c6fe24be38`  
		Last Modified: Tue, 22 Dec 2026 00:44:00 GMT  
		Size: 3.3 MB (3309322 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:111124e05b675c18d87037e5bf56866ed6e237ed2f4b2742fe0788cd04e3ec3b`  
		Last Modified: Tue, 22 Dec 2026 00:44:00 GMT  
		Size: 13.7 KB (13723 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:a9b64648753f9ff692fb91894c38a878de51ef5f01c0deff89e7259b051d27ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115144600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25dee3e8096a7a54d2e8976f04847189933a73725498207054ba1be941c49162`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:44:07 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:44:07 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:44:07 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:44:07 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f26971ff7287b63c4ee0248d87d3484772210c19e7b5e240891318ddc71b0a3e`  
		Last Modified: Tue, 22 Dec 2026 00:44:21 GMT  
		Size: 69.2 MB (69204980 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:281cf8d7e4359d69bdba1e7ec504fbd680fb4535f1f94386e125622f422b3b47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320034 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bc009a775b16c718d9eca8c1381efa52155fa12b208221703e5a10bc8654fa4`

```dockerfile
```

-	Layers:
	-	`sha256:58d8d6df40a33d64ea5078a5b2c6d493145f49310b4f719fc5fd1acbb81eaf34`  
		Last Modified: Tue, 22 Dec 2026 00:44:19 GMT  
		Size: 3.3 MB (3306310 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bdf98c87c1561c3706cedf7ce20cf32eafa090e28a100c5f40a494632ad3c341`  
		Last Modified: Tue, 22 Dec 2026 00:44:18 GMT  
		Size: 13.7 KB (13724 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:67b37b1c97d777f2fcc95f23cd6f782c10d5b98d55ae251be4ae6120461b3b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.5 MB (127546101 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d0a61cb123c9500cbd75336d7f08e126966f4d8250ab6e7ed83b13964bd6268`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:40 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:40 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:43:40 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:43:40 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f63fa54e4b015d59ddf72dd63ad38e79ea13f180eb039d3bf3f765586991fcd`  
		Last Modified: Tue, 22 Dec 2026 00:43:55 GMT  
		Size: 77.7 MB (77678036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:5eaa1d144fb8a9ee58778eee2eb4080ad307fdc647caef3d949e36060f5216c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ace22d4f6c6c08d62161894aaabb7dbe9064db5182ca59ea6c5db420ea39f45c`

```dockerfile
```

-	Layers:
	-	`sha256:3b5e0bbb091fa34a8497b34d94ca48266c240e905789c790686e5760dd7f1f4c`  
		Last Modified: Tue, 22 Dec 2026 00:43:53 GMT  
		Size: 3.3 MB (3305808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:645066dca0f61f554bebaed69b5d2aea248b9cc2359d66d898fcf907a2281348`  
		Last Modified: Tue, 22 Dec 2026 00:43:53 GMT  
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
$ docker pull erlang@sha256:a12bc842fc2c8ce91c434a0aad11d5440aa780a950ca79596637d8f26aab9901
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.9 MB (123886331 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e37096f44583bc15a2e3fe6d18f500cddb5ba7c0b736f320749ce6cfbf4ac0e7`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:51:05 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:51:05 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:51:05 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:51:05 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:460a9712f3cc57715c929bb3a87c51e2bc447a6498be93dcf5caa439fad96d87`  
		Last Modified: Tue, 22 Dec 2026 00:51:31 GMT  
		Size: 70.6 MB (70573332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:eee36bf02ad0fba10a29c407be6ff5e8877e63508544468eaccad7865f878b97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3322330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df02ed2cf53885274ae96bfe664169f9dd686e9042c1634c957b92651c8ee9c5`

```dockerfile
```

-	Layers:
	-	`sha256:ece77e002cedd99c900f6e5abb9d626029e153ded82b272b2a0df3a5e4e268f4`  
		Last Modified: Tue, 22 Dec 2026 00:51:29 GMT  
		Size: 3.3 MB (3308643 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7bfce11d20fba54ce39732209805e0dd7696ddeba6fbc79ee70e8df781e0f45a`  
		Last Modified: Tue, 22 Dec 2026 00:51:28 GMT  
		Size: 13.7 KB (13687 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:28-slim` - linux; s390x

```console
$ docker pull erlang@sha256:4ec4b5f1638c093a205171ac7899acd6c8b85c887b7e1c04fa3e67698acc24b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.0 MB (120025755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14d9c0a776780494d8bc10163445b3db9806141d741b10faa05276e9fd841b5b`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:49:29 GMT
ENV OTP_VERSION=28.5.0.11 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:49:29 GMT
LABEL org.opencontainers.image.version=28.5.0.11
# Tue, 22 Dec 2026 00:49:29 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="8a16d1cc815be6c3ae327cfafb56bc84b309334867df2cf477e6778dd215d717" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:49:29 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94e2808b3ccf158d0532a8d148095e44abc96917642834bdb22d54bb6433e90a`  
		Last Modified: Tue, 22 Dec 2026 00:50:03 GMT  
		Size: 70.5 MB (70454049 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:28-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:62c17219ec68d271ac40e1b705a6e5506d15c1c00a794c83856be1465fc75be8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319979 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5651e2a7314db131251faaaa9a9c328adc01a0ce25823b3dd3d7de0098f7d467`

```dockerfile
```

-	Layers:
	-	`sha256:c954e3b7a5972dfb12a4d02ad07004d81b49d47275a07454fa9205e05590bf35`  
		Last Modified: Tue, 22 Dec 2026 00:49:58 GMT  
		Size: 3.3 MB (3306335 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcd3a25cac4a64f9f79975b2f5fa880cb3316fe167a52412b56474d975c16fc9`  
		Last Modified: Tue, 22 Dec 2026 00:49:56 GMT  
		Size: 13.6 KB (13644 bytes)  
		MIME: application/vnd.in-toto+json
