## `erlang:29-slim`

```console
$ docker pull erlang@sha256:750997bf21a2fd5d619fc739c7ef4655d6294754da862793b802715dbddc566d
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

### `erlang:29-slim` - linux; amd64

```console
$ docker pull erlang@sha256:252894571e83556d1dd662e62a08ca5376365616875f6e26af8c214041c78cc3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.1 MB (130063643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a18273a159990bbfe29b05878814d7bc07b22546f89b5ed69f9472ad9538dadb`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:50 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:50 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:43:50 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:43:50 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83b820a80f3359210cea8964ed5e2daf2b6d83d85b272a9f98b0c69646075c5`  
		Last Modified: Tue, 22 Dec 2026 00:44:05 GMT  
		Size: 80.6 MB (80559651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:e54d1d93838237ad21e87026b5070299491292e35ea8c04457cc1452c5a53a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3318887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad5c78e476517222c87649dc9b3d5b66ff2642962529f56ced1f3f474ceee2da`

```dockerfile
```

-	Layers:
	-	`sha256:60282c2c04d953fff9c3ea134ad43689d9ee189fd8af8b90930f88c83cf3319c`  
		Last Modified: Tue, 22 Dec 2026 00:44:03 GMT  
		Size: 3.3 MB (3304958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:27c057e043949958c4c31b65567e0bbeb4c0196a1148d80202fb9d272e207a28`  
		Last Modified: Tue, 22 Dec 2026 00:44:03 GMT  
		Size: 13.9 KB (13929 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm variant v5

```console
$ docker pull erlang@sha256:d1e013fd67eb2d366e0f36a5397af1e6532bbea583a01eb2fd28cc0122743270
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.4 MB (118393332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f37681c1684bba72e5eee53268534ee8edc2544ce83278fd94548f1a83fc3f50`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:41:15 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:41:15 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:41:15 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:41:15 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:367d165a4003c8359a9d5712fc683dc0c41b59826558c419d59c0bc86cf43394`  
		Last Modified: Tue, 22 Dec 2026 00:41:29 GMT  
		Size: 70.7 MB (70720926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:fe3562f3dd7b9fa8c115314037160d36622c87395e7074be1a5f947d2d886e7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3323411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ec58f7c96b4f4c8695146d27cce525e8ed2e87fd41aa611cb76b1810fa6f83d`

```dockerfile
```

-	Layers:
	-	`sha256:0e4ce4480afc9cb5d1f5a129fd2a335fac87ec10fa4e5ec6018bddf6a33d77b2`  
		Last Modified: Tue, 22 Dec 2026 00:41:27 GMT  
		Size: 3.3 MB (3309394 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2f500e3011e1f95199ca4e04d15dd1431e1e56fe3b2e0338cfa1e220a7ddd3d8`  
		Last Modified: Tue, 22 Dec 2026 00:41:27 GMT  
		Size: 14.0 KB (14017 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:33c18b033baefc63627f4848fc8a98cec2aba45ca928f0385362842823ddfe22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.2 MB (116237090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b15fb7c65fb0f9514433ea90e15a8ee6769c2ea3dcc79f835bd2a8970bb3912c`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:40:49 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:40:49 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:40:49 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:40:49 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f80795e5347fb43dd14c6445ab7b1473ee81f0c0c608c3c0d16f59f087a1796`  
		Last Modified: Tue, 22 Dec 2026 00:41:03 GMT  
		Size: 70.3 MB (70297470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:71efef1f99e276bde64dea7fbdb41294cf3956df4b37a6bdbc97a65474dd9e4f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33bd7845dad8944719a8e6aa7b633fc7eccde864741cb53392f863d70e10e551`

```dockerfile
```

-	Layers:
	-	`sha256:dea8179b2164e464798ead5af3dd86838cf9e39a3e4a8f3e62a1d642e4d29016`  
		Last Modified: Tue, 22 Dec 2026 00:41:02 GMT  
		Size: 3.3 MB (3306382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:944b0c79a6262253e8226cb0a05c14cc6427e57a07430b1584f0c308821162db`  
		Last Modified: Tue, 22 Dec 2026 00:41:01 GMT  
		Size: 14.0 KB (14017 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:3d0201baf05d9ab1fc493d5569248a0ce364070866570f8ba89a635b3daa7dca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.9 MB (128901840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eefdb689bcb5bfc57b6ba168f0f8d2836c01ec80e44ad0fceda3cba097c798b3`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:43:45 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:43:45 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:43:45 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:43:45 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43f77eb5bce0cdfcea9944533560c879576f1e06a124d1893d898b9d246bb70e`  
		Last Modified: Tue, 22 Dec 2026 00:44:00 GMT  
		Size: 79.0 MB (79033775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:ebbbe5f4ddb807e6c0d1ba12fca8855096aa911c53c5350154000e758454d0d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319929 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6087745b14dbca9f81fd636f678da81a701ef45f80b57df474de23b173056ca0`

```dockerfile
```

-	Layers:
	-	`sha256:734b704416e2aaffa1b016c86fabd2c6cff0f61a4598bd1a0486e7467395081c`  
		Last Modified: Tue, 22 Dec 2026 00:43:58 GMT  
		Size: 3.3 MB (3305884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b19cac162e441ad2ebc891ece54423ebacb95311abccc67fd569f59965381ac6`  
		Last Modified: Tue, 22 Dec 2026 00:43:58 GMT  
		Size: 14.0 KB (14045 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; 386

```console
$ docker pull erlang@sha256:9b2e278d80678737167d6f25a8fdf9f259c51f7a526c4814d8b56d31fd9e1c9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.7 MB (121739413 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c075f39d04889752f988634244d4ab7b79b003a21cc7e2befd4ee5f0bbfc2a2`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:40:41 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:40:41 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:40:41 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:40:41 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:828f5cbbf8e455ee6d8345371fbd363023e47023fc5e48e3f845da85ffc468d4`  
		Last Modified: Tue, 22 Dec 2026 00:40:54 GMT  
		Size: 70.7 MB (70717983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:ae580470d488fe1fb95c63efe830b6da4503fabe77d2d9a17058a3310ffec1d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3315938 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:656ef44c25aadc4fd7120bd487ce9482be580867b619d67490db4de224c9aadd`

```dockerfile
```

-	Layers:
	-	`sha256:1caf87e92a477e83f6d1b4279381f6e21c5971511d7b402c89d00366e44610f9`  
		Last Modified: Tue, 22 Dec 2026 00:40:52 GMT  
		Size: 3.3 MB (3302046 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49b939d7d85bb38b14f3585ebaa316b13891d1334f65ca5ae8d9b818f14f7f02`  
		Last Modified: Tue, 22 Dec 2026 00:40:52 GMT  
		Size: 13.9 KB (13892 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; ppc64le

```console
$ docker pull erlang@sha256:a96eed8b61a7ea3072725e0d14224923a811045990f1f42a62fcb154999f429e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.0 MB (124993050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0f08158f93b10233046ab0fc992e0b194e8094f358197f10593c7e3b7a473b5`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:42:45 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:42:45 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:42:45 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:42:45 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bba4c50c62f9b05db25f6cc1911d981aceef98b3d2233d36e391791b891c052a`  
		Last Modified: Tue, 22 Dec 2026 00:43:14 GMT  
		Size: 71.7 MB (71680051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:b1ee66bc33697e32cd1c4f0799583f2313493fab5dd0a0c86abfbf1c799ea2f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3322692 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a1447ef2cf243a40f61b6bfdb5bd5ff48e742e4298999da1b4200ab648e94e6`

```dockerfile
```

-	Layers:
	-	`sha256:0a9669dc3f9b81b4e1feec79effb92545f69f613794da7aa53bf1c3cd15b23eb`  
		Last Modified: Tue, 22 Dec 2026 00:43:12 GMT  
		Size: 3.3 MB (3308713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a1a78a321846e4095383e67c660b8d308df5f46bdb1eb349b839ef15f67507a`  
		Last Modified: Tue, 22 Dec 2026 00:43:12 GMT  
		Size: 14.0 KB (13979 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; s390x

```console
$ docker pull erlang@sha256:8ed033aca6affd8dfe79f800e46b9461f2f2545bcf6791153817ab735f59e2d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.1 MB (121146082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff1d2a0de7b2b1266f30f7b6819bcc18892f53a95b6712fedd87bb48a5c40429`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 00:45:12 GMT
ENV OTP_VERSION=29.2.1 REBAR3_VERSION=3.27.0
# Tue, 22 Dec 2026 00:45:12 GMT
LABEL org.opencontainers.image.version=29.2.1
# Tue, 22 Dec 2026 00:45:12 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="f0e009b4279f0ec8c1071b470e83203ffe510ba48ac978f1f5ab394552b72491" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 00:45:12 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b41fc1e9ea71bd796cff696b6a413436e57f3c45f6a6dc927bb56a276c6dc6dd`  
		Last Modified: Tue, 22 Dec 2026 00:46:05 GMT  
		Size: 71.6 MB (71574376 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:a431353e634ae62b7533e6ca2175d7598d41db5611242db136097bde5fbaabe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68beb5f3a02a18a66c63924caa79e4bcaf57e2dad879ab5c39a0d30efae386af`

```dockerfile
```

-	Layers:
	-	`sha256:789b964b761f7fabb0243e5b074bd2f35041adcfa62879bf0dd412fa3361eee9`  
		Last Modified: Tue, 22 Dec 2026 00:46:01 GMT  
		Size: 3.3 MB (3306399 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2144784394611c46ad4c91d2302cb4465466775cef3ea0a53f4d78d2957e7b28`  
		Last Modified: Tue, 22 Dec 2026 00:45:59 GMT  
		Size: 13.9 KB (13929 bytes)  
		MIME: application/vnd.in-toto+json
