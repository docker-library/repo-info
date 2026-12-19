## `erlang:29-slim`

```console
$ docker pull erlang@sha256:bef861ec135904f9e0e3db5544764ae70e2b537c0ca2eb6cab24f19365497288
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
$ docker pull erlang@sha256:2751018df908d81100f13821b31beb41306d73f5c1d2d06474af319360eb9a34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.1 MB (130068432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fffe4077b0c1f21b657233d951d0fa0dcd8455e3050ba297d1f8b893b99ecf98`
-	Default Command: `["erl"]`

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

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:742738a0f1faeb077a3c7e5228493dbdb10f47ab142eef750074602c0033ac22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3318868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d94dac3226193347bd62065483d28f24bd55fe4581832adbfd9145495fd8356`

```dockerfile
```

-	Layers:
	-	`sha256:5e87023b9900d96a5a4b0d6cbe49e8969209a1ae167dc7915d387c705cfeb1f1`  
		Last Modified: Sat, 19 Dec 2026 02:43:06 GMT  
		Size: 3.3 MB (3304945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e6973b422bc8b6da916bc7b29c6243b58c1720d6756dcd9288221666dd66f1a`  
		Last Modified: Sat, 19 Dec 2026 02:43:06 GMT  
		Size: 13.9 KB (13923 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm variant v5

```console
$ docker pull erlang@sha256:91c4b10d48eff6d8372228f2d8a6096814c327be8bda47fff5ccd940c1ba82f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.4 MB (118379649 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0e45c5c3066e7c3f37423689406b487d63dd92bb4141405256af53a55fa2c25`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:39 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:43:39 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 02:43:39 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:39 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:9ea4fc3bbcab2f7f4d3555a195179149f8622ac1fda2b398de6f5ad9e1205747`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 47.7 MB (47672406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da15225b8215097ef63565b9f6ff927dfeac9bbcc792fe9705c6c090f4712ddb`  
		Last Modified: Sat, 19 Dec 2026 02:43:53 GMT  
		Size: 70.7 MB (70707243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:c6268956ecbe4030a7c0defd5a32ed55f9081175929c934ff7b379b7dfde303a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3323392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c77e1872cf9e0307001d5223d1fc50d910b5b14fd9f7dd26af21148013d4d292`

```dockerfile
```

-	Layers:
	-	`sha256:6a3b699258978cf92446a237cc8e785c03365d35d301e6d6ef43208fd92561d6`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 3.3 MB (3309381 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdfd7fb40a00c2d7d166950187f3e0881e17daac255c29cfabb6b376255e65f7`  
		Last Modified: Sat, 19 Dec 2026 02:43:50 GMT  
		Size: 14.0 KB (14011 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:e02c501e7a37e5a0d6be23c92d563b822c34dde3ab9dc1d05fdbfb095832ca97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.2 MB (116231832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b69f25beda0a30a5230f84b1397df5fa556a191172fd945b3e2cd8729474c7a9`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:21:45 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 03:21:45 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 03:21:45 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:45 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:bfb052dbbc087b43ce2db26f6b755534d2cb4d8e4f22fb868a0089e835c44bdc`  
		Last Modified: Sat, 19 Dec 2026 01:15:38 GMT  
		Size: 45.9 MB (45939620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e98ca2061accdc205f49cf9ef97f72be837bc21b1035333b10956c413ac39b10`  
		Last Modified: Sat, 19 Dec 2026 03:21:59 GMT  
		Size: 70.3 MB (70292212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:638f7ef24dcadbf6287a842dc811a2b52c830513d0fbc9f66f153416e8e0b23b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b324aa64404e6cb7105c7d63c0cc5e0cca0098eb50697b0edb3843e508b2794`

```dockerfile
```

-	Layers:
	-	`sha256:4930c31af8a988c5bffa8f6f26c4bac85fc658981d6fa02407bbee13ebfc75dd`  
		Last Modified: Sat, 19 Dec 2026 03:21:57 GMT  
		Size: 3.3 MB (3306369 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2cdaffa369655db120acd1407a259ff05ea67a67e5b96b99c152e76a6a166cf`  
		Last Modified: Sat, 19 Dec 2026 03:21:57 GMT  
		Size: 14.0 KB (14011 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:d1e749caaa8c8657bdf4139ba5c00eb9727cf5c630871ee41cc70bf68770c6ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.9 MB (128886696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeda837e5deeef57a60c04a4543a5ed8bb32f4c6d00c76e1df0d3f0be82399e`
-	Default Command: `["erl"]`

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

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:809923507cc2188e65e123c9874d85e2926c8d844924c3252f2d30187423d0b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3319910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c28c6c734fb173089e5f7387e3269d3bb892b36a43dc044ab00e561944ae84dd`

```dockerfile
```

-	Layers:
	-	`sha256:ab9cc067adfa56db11b82558c07003b6292fc6c70ebd0590dafe6c6022ed91d9`  
		Last Modified: Sat, 19 Dec 2026 02:47:38 GMT  
		Size: 3.3 MB (3305871 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:802bf1853ee69f00294d0dde8b77ceac14d15e10c386fba50926eed7a8c5e0b2`  
		Last Modified: Sat, 19 Dec 2026 02:47:38 GMT  
		Size: 14.0 KB (14039 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; 386

```console
$ docker pull erlang@sha256:29eb8f062d0d09f825511f8aa8ac68c6ba7b5062fad4bc39d4b3f4532e87577d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.7 MB (121716735 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:590871506b3b89e177daf126e91c33b805035e2d1ec0b1d88612e30a903a4f14`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:16 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:45:16 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 02:45:16 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:16 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:707819bd2fd6ebf6b5eb080e260415ffb1db33a4ddecb52c05e0fc8af8acc524`  
		Last Modified: Sat, 19 Dec 2026 02:45:29 GMT  
		Size: 70.7 MB (70695305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:144084e24d38304aa15cce6e70662a90153faab566cca062f132524f4c4cb812
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3315918 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c86b9f6cfabbe23112434936750be3d9fc4f5eec76cc7b6c6c56ddaa2d2761a`

```dockerfile
```

-	Layers:
	-	`sha256:98cfe134b7a2bc56ffbb68989e651272222098aa34c4946e192ea049dd4fe665`  
		Last Modified: Sat, 19 Dec 2026 02:45:27 GMT  
		Size: 3.3 MB (3302033 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd9c992840fb4dee8bfcf87749272a5a1a4781c7e5a666708f45061120d85f6d`  
		Last Modified: Sat, 19 Dec 2026 02:45:27 GMT  
		Size: 13.9 KB (13885 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; ppc64le

```console
$ docker pull erlang@sha256:e5317af3a874f3e7a0dd412fcc0396c4eb9293c7d7895fe548eb58146228a006
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.0 MB (124993218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c13f175b9a62eba875cf577a020af72692dddd61a1c0e84a20ba9efefec97ea`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:52:19 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 04:52:19 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 04:52:19 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:52:19 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:0022686b008a333e95308c2bb3708bad5250a99871df4041929dceb0da7791e7`  
		Last Modified: Sat, 19 Dec 2026 01:17:57 GMT  
		Size: 53.3 MB (53312999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40008fb65477da6116c96eb3ec4898c20e414fa9b18cb1b61bbf0cd80a9a983`  
		Last Modified: Sat, 19 Dec 2026 04:52:45 GMT  
		Size: 71.7 MB (71680219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:fee352f441ed4fa9db31542c636c42dce16af778f0deb6dace9804cbdddb2540
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3322672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93cfa99bf378b5376a16064dda52e6c9777eecc4bc0d9bc5e27bc0864ce461d1`

```dockerfile
```

-	Layers:
	-	`sha256:ca8299f59023798d76a20a2839efea502fc463e4ee29c54d2a4337c5d9868da0`  
		Last Modified: Sat, 19 Dec 2026 04:52:43 GMT  
		Size: 3.3 MB (3308700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d031934dd0df806efe6d5a6249a9dfc81c311d5d36ae8788723efcd3d0386fa3`  
		Last Modified: Sat, 19 Dec 2026 04:52:43 GMT  
		Size: 14.0 KB (13972 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:29-slim` - linux; s390x

```console
$ docker pull erlang@sha256:f5f65fd3f64d5adf1de88a70715b8cc57551f219e24bd22a0c917fe30edef475
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.1 MB (121123874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ffe26a4540e05de0327191ea847520d51e9889b3b79a8844ace2d57ff7751bf`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:24:31 GMT
ENV OTP_VERSION=29.2 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 03:24:31 GMT
LABEL org.opencontainers.image.version=29.2
# Sat, 19 Dec 2026 03:24:31 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="b5d2a40c3503c0f2e930e69eb349b50cdf6a52dbcbc56c7efc8c0942dd27d0b1" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc2 		libssl3t64 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:24:31 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:3d0a3b938dbde42d53c7398f89cef5fd98fb2322448babf9dd2500842137b4b4`  
		Last Modified: Sat, 19 Dec 2026 01:22:08 GMT  
		Size: 49.6 MB (49571706 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84155c863691b275da663e1ea3c4764ecb49c4208fae340dc646b0c05e385708`  
		Last Modified: Sat, 19 Dec 2026 03:24:50 GMT  
		Size: 71.6 MB (71552168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:29-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:bc6260696390b9ce12974e7cfa1747b4a43a9d7cde38867a3944a8aeeddd399d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.3 MB (3320309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea729580019dac57ffb2e6aa892008508be9150cb9df25a333a694e59d5efe8f`

```dockerfile
```

-	Layers:
	-	`sha256:fce81346bcdcef36788794d20082f62a0e6b80add8bbed0ddcb09af118545e87`  
		Last Modified: Sat, 19 Dec 2026 03:24:49 GMT  
		Size: 3.3 MB (3306386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67a47075b8b601faf41d29347c90b073286056fa948658b6f3199cd88954ba0b`  
		Last Modified: Sat, 19 Dec 2026 03:24:49 GMT  
		Size: 13.9 KB (13923 bytes)  
		MIME: application/vnd.in-toto+json
