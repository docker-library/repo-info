## `erlang:27-slim`

```console
$ docker pull erlang@sha256:b44e4371c4b4187eb08d678d734eaee072deae1e40ac145c645e2902dfc677b6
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

### `erlang:27-slim` - linux; amd64

```console
$ docker pull erlang@sha256:b8e19d19b0572045ea1eb551c352a577d74442c6d7d2bcd555b427f108d799e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.8 MB (124801832 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:add6cfbbc60894e6b5bf3129edc1195af8514183937446d7a18e8f4ecea119c1`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:08 GMT
ENV OTP_VERSION=27.3.4.21 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:43:08 GMT
LABEL org.opencontainers.image.version=27.3.4.21
# Sat, 19 Dec 2026 02:43:08 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="4bb23047fde3ee05acf6c3285e71aca8a601d01f970a51cc09d92b216423e989" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:08 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd9e39ef1f853a525663d197890151e2a7e24564492777d59cc45624cd2b888d`  
		Last Modified: Sat, 19 Dec 2026 02:43:26 GMT  
		Size: 76.3 MB (76268056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:27-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:b2fd50fe30c62948520c354530563f2365e73a1501f26f3f34156038aa1a57c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3850426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc1d237b05a8dd493f27576f3c47d31a4922482ceca78a396beaf97d28d396c8`

```dockerfile
```

-	Layers:
	-	`sha256:99687ad9cdd911363da5fb2345a67dcc28136c198ec7208453f7e85b1e7e4ade`  
		Last Modified: Sat, 19 Dec 2026 02:43:24 GMT  
		Size: 3.8 MB (3836787 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb7df94a9e83988d2032a5191b57a8095b6af5ee8219b46a51fd2a9c6b8bd3e4`  
		Last Modified: Sat, 19 Dec 2026 02:43:23 GMT  
		Size: 13.6 KB (13639 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:27-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:02ab19cc940a791f4e89c2047dd78b7c2e42766aeef4d4421a5287ba5a0c8283
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.6 MB (109613629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aefc001655bf90b82da2ca8ca8c433aae7c79a451aacae89cc30b43d04e57ea8`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:22:08 GMT
ENV OTP_VERSION=27.3.4.21 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 03:22:08 GMT
LABEL org.opencontainers.image.version=27.3.4.21
# Sat, 19 Dec 2026 03:22:08 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="4bb23047fde3ee05acf6c3285e71aca8a601d01f970a51cc09d92b216423e989" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:22:08 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6423f066e417bc810861f3fb58ea08a7bc332c0046d76008ff7f68af976cdd58`  
		Last Modified: Sat, 19 Dec 2026 03:22:21 GMT  
		Size: 65.4 MB (65371992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:27-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:b0a3afb13bc9989ff902b1a4e47625a8e949a7da01f945b160e9d6f43a5b9e84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3852739 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d8f0565c65dc1e30b138222c2e1edc9b29f8e403b6628d14f8661285be57f88`

```dockerfile
```

-	Layers:
	-	`sha256:662f7dcc6e453dca748d9e5cdf281273418cec5e9b862f8166e2be3e15cb8c2c`  
		Last Modified: Sat, 19 Dec 2026 03:22:19 GMT  
		Size: 3.8 MB (3839020 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c6b55131e690bf2e8ba73432bbbd22eecc71ff40e7fdf94590822aa28632a52`  
		Last Modified: Sat, 19 Dec 2026 03:22:19 GMT  
		Size: 13.7 KB (13719 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:27-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:4dcb1ea277410537e4b16ae63ab12e1a773bbf29b25bdeb42b43274c4c3e9093
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.4 MB (122438891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01aa538fa0461139a6a6b0bd83ed390431766661b8eb6eb71b695dbba36eb3ad`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:47:13 GMT
ENV OTP_VERSION=27.3.4.21 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:47:13 GMT
LABEL org.opencontainers.image.version=27.3.4.21
# Sat, 19 Dec 2026 02:47:13 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="4bb23047fde3ee05acf6c3285e71aca8a601d01f970a51cc09d92b216423e989" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:13 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1181d09383b3c9ae84352747a07dd4c3d0b73ac4ff8d3c048944d17523511a`  
		Last Modified: Sat, 19 Dec 2026 02:47:28 GMT  
		Size: 74.0 MB (74007554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:27-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:dca647bc7ee5e944fdcaaca4be0347de8f8351cbfbd400390999870e5bc1bee0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3850791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e8d43e7120dd890b089963522e9ee13447b8abc218b1e956dae6b7e6113b62e`

```dockerfile
```

-	Layers:
	-	`sha256:15a2ac015085b0f01631e7d5da5e73804ca8e74b5a3c1a48375c1868268bb32b`  
		Last Modified: Sat, 19 Dec 2026 02:47:26 GMT  
		Size: 3.8 MB (3837048 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eed2ef7b86ceee9b9809602dae4d4556c7bc0fb7c0a32adea78e3e834407070b`  
		Last Modified: Sat, 19 Dec 2026 02:47:26 GMT  
		Size: 13.7 KB (13743 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:27-slim` - linux; 386

```console
$ docker pull erlang@sha256:03a3334cebc1a40e8979eb96ba622f61e57edaedf039e16782c4cb152c276971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.9 MB (115933838 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd871c2aca1417f870d51b9861b82bcc52c6be9b758f815635adc17653fd609a`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:10 GMT
ENV OTP_VERSION=27.3.4.21 REBAR3_VERSION=3.27.0
# Sat, 19 Dec 2026 02:45:10 GMT
LABEL org.opencontainers.image.version=27.3.4.21
# Sat, 19 Dec 2026 02:45:10 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/releases/download/OTP-${OTP_VERSION}/otp_src_${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="4bb23047fde3ee05acf6c3285e71aca8a601d01f970a51cc09d92b216423e989" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="985cae6e957334cfa549190b9f5efb9185c184a18fc181c87b8dde096ba79f38" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:10 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae755df500992f70d6eda033e803e3b8240ce037363fed33795578a39fde5de5`  
		Last Modified: Sat, 19 Dec 2026 02:45:23 GMT  
		Size: 66.4 MB (66418101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:27-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:96edf9993e617b2097629c40bfba1e5f92c81fb54271f9724f62e45426b01295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3847463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4aba438bc59d8aa588235e14979f9cd37485974c2f5dfb3066d52f8a0db1110`

```dockerfile
```

-	Layers:
	-	`sha256:36fb96a0430bb0d7d4558e4be18e293fb9a06a59d61d5b0fd3140909899eaa9a`  
		Last Modified: Sat, 19 Dec 2026 02:45:22 GMT  
		Size: 3.8 MB (3833856 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:546b7ec561aa65d7af8c4c00a979462a5df1416d486ab50c77f35e6c7fe42914`  
		Last Modified: Sat, 19 Dec 2026 02:45:21 GMT  
		Size: 13.6 KB (13607 bytes)  
		MIME: application/vnd.in-toto+json
