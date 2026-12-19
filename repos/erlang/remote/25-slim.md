## `erlang:25-slim`

```console
$ docker pull erlang@sha256:605c2cce3eaeb45acc742e2edec693d77d2f60dacf9b60f3c4a61298dd28721b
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

### `erlang:25-slim` - linux; amd64

```console
$ docker pull erlang@sha256:d0ec1ea2ef89a10959b5dba7e617fdb956db55249c80f2df5a2ae65668d3bb87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.9 MB (116873294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fbc22c9bd11d5ae2b6f78881c55ebb99e3a88293fb1e36e6a79d4314f2c9a51`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:54 GMT
ENV OTP_VERSION=25.3.2.21 REBAR3_VERSION=3.24.0
# Sat, 19 Dec 2026 02:44:54 GMT
LABEL org.opencontainers.image.version=25.3.2.21
# Sat, 19 Dec 2026 02:44:54 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/archive/OTP-${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="6761432927a9be4f5c13c4019acd6fa3d2f4363198f790947328023aece1986f" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="391b0eaa2825bb427fef1e55a0d166493059175f57a33b00346b84a20398216c" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:54 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5c1520c0fa524c669303c61111a2e0ee8ee0e02c1c331b198f9f7fb497d9e34`  
		Last Modified: Sat, 19 Dec 2026 02:45:07 GMT  
		Size: 68.3 MB (68339518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:25-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:9c49c2fd7e20a55ed5fe14ca050422380a5f5a63bf496d179dfce19f727ab144
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3851556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e7231b6c7c4df18286639d13c68f2c96f4a461e1e29baf9af892a13dbaf7e9ce`

```dockerfile
```

-	Layers:
	-	`sha256:265eaa30c028659912a03a6ddc268e86ccd3e5a0f575aa7aaebc4dbcb3684a68`  
		Last Modified: Sat, 19 Dec 2026 02:45:06 GMT  
		Size: 3.8 MB (3837994 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0794426277e6f92b38803936eef2f1d8fbb11d2eabcc299b23a00ab82d38103`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 13.6 KB (13562 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:25-slim` - linux; arm variant v7

```console
$ docker pull erlang@sha256:3682d4fdd24d68ff7dd985b917dfd134dfb806fd6a09633b223d258774865ce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **103.5 MB (103530582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94149d9acba1fdaadfb76e11ec3c34ae877b5052fc88877449d248d4d861fd0d`
-	Default Command: `["erl"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:20:49 GMT
ENV OTP_VERSION=25.3.2.21 REBAR3_VERSION=3.24.0
# Tue, 24 Nov 2026 05:20:49 GMT
LABEL org.opencontainers.image.version=25.3.2.21
# Tue, 24 Nov 2026 05:20:49 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/archive/OTP-${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="6761432927a9be4f5c13c4019acd6fa3d2f4363198f790947328023aece1986f" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="391b0eaa2825bb427fef1e55a0d166493059175f57a33b00346b84a20398216c" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:49 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072e9bdfbfb25a62fb989e10622c878e4e93fee763d772c36c532da401b46399`  
		Last Modified: Tue, 24 Nov 2026 05:21:01 GMT  
		Size: 59.3 MB (59307379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:25-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:facdf632677e8c1c152f88e92bbcaad44010496f465b10ec2bc8e70de5de3717
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3842007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39e27e9451d8a77d6ce8dc8b42aca6748c5b10db11b81b1e38cfaf0a7e0a467b`

```dockerfile
```

-	Layers:
	-	`sha256:417122ecf077e73311c4d638cc81ea3070f5144cdeb4dc3152cf70ba3bb15bc7`  
		Last Modified: Tue, 24 Nov 2026 05:21:00 GMT  
		Size: 3.8 MB (3828365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:803d6940fb8e14af92ea4ae8133f7b16b15b67e6e00a4117786c86a8e50ae58c`  
		Last Modified: Tue, 24 Nov 2026 05:21:00 GMT  
		Size: 13.6 KB (13642 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:25-slim` - linux; arm64 variant v8

```console
$ docker pull erlang@sha256:9aa26f380258c3f9d6014b2f103c377944526e9441c315b037abe8022df38242
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114873610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b86dbf6264eb3fad692b7e30f9e89abb18175b83dbfb5e20ebe4ad2af85e965`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:48:55 GMT
ENV OTP_VERSION=25.3.2.21 REBAR3_VERSION=3.24.0
# Sat, 19 Dec 2026 02:48:55 GMT
LABEL org.opencontainers.image.version=25.3.2.21
# Sat, 19 Dec 2026 02:48:55 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/archive/OTP-${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="6761432927a9be4f5c13c4019acd6fa3d2f4363198f790947328023aece1986f" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="391b0eaa2825bb427fef1e55a0d166493059175f57a33b00346b84a20398216c" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:55 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0465561cd2ec2da422a10d18b06afd435d91be2786303d648244ced10f06b7f`  
		Last Modified: Sat, 19 Dec 2026 02:49:09 GMT  
		Size: 66.4 MB (66442273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:25-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:4581c31cca30eccfd8d8b1636fa63bb135c5b72eaa815e76c41c3353a8951036
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3851921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6172bcd54911ccdfdbc6d32bf1de3b45f5078eb49d9da3a583c05b08a48ccb64`

```dockerfile
```

-	Layers:
	-	`sha256:972953cd8e22b91dfcc194bde34c09fc8628ccd8e6d7b2cbb3445e535b89a59d`  
		Last Modified: Sat, 19 Dec 2026 02:49:07 GMT  
		Size: 3.8 MB (3838255 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8c87991167c890f56799918bf8c79a57bf7ae6176222c0f177b312e8fc58f663`  
		Last Modified: Sat, 19 Dec 2026 02:49:07 GMT  
		Size: 13.7 KB (13666 bytes)  
		MIME: application/vnd.in-toto+json

### `erlang:25-slim` - linux; 386

```console
$ docker pull erlang@sha256:80ea30dba044c2e35f2319d47ad7bf7c52ee7f0b4fc3a8184f69b4a4fd5091b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.8 MB (109828813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6208224d22ea206edc279e9ceebc890a3fad1d7b225695fe44ff7f2ab8430611`
-	Default Command: `["erl"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:47:13 GMT
ENV OTP_VERSION=25.3.2.21 REBAR3_VERSION=3.24.0
# Sat, 19 Dec 2026 02:47:13 GMT
LABEL org.opencontainers.image.version=25.3.2.21
# Sat, 19 Dec 2026 02:47:13 GMT
RUN set -xe 	&& OTP_DOWNLOAD_URL="https://github.com/erlang/otp/archive/OTP-${OTP_VERSION}.tar.gz" 	&& OTP_DOWNLOAD_SHA256="6761432927a9be4f5c13c4019acd6fa3d2f4363198f790947328023aece1986f" 	&& fetchDeps=' 		curl 		ca-certificates' 	&& apt-get update 	&& apt-get install -y --no-install-recommends $fetchDeps 	&& curl -fSL -o otp-src.tar.gz "$OTP_DOWNLOAD_URL" 	&& echo "$OTP_DOWNLOAD_SHA256  otp-src.tar.gz" | sha256sum -c - 	&& runtimeDeps=' 		libodbc1 		libssl3 		libsctp1 	' 	&& buildDeps=' 		autoconf 		dpkg-dev 		gcc 		g++ 		make 		libncurses-dev 		unixodbc-dev 		libssl-dev 		libsctp-dev 	' 	&& apt-get install -y --no-install-recommends $runtimeDeps 	&& apt-get install -y --no-install-recommends $buildDeps 	&& export ERL_TOP="/usr/src/otp_src_${OTP_VERSION%%@*}" 	&& mkdir -vp $ERL_TOP 	&& tar -xzf otp-src.tar.gz -C $ERL_TOP --strip-components=1 	&& rm otp-src.tar.gz 	&& ( cd $ERL_TOP 	  && ./otp_build autoconf 	  && gnuArch="$(dpkg-architecture --query DEB_HOST_GNU_TYPE)" 	  && ./configure --build="$gnuArch" 	  && make -j$(nproc) 	  && make install ) 	&& find /usr/local -name examples | xargs rm -rf 	&& REBAR3_DOWNLOAD_URL="https://github.com/erlang/rebar3/archive/${REBAR3_VERSION}.tar.gz" 	&& REBAR3_DOWNLOAD_SHA256="391b0eaa2825bb427fef1e55a0d166493059175f57a33b00346b84a20398216c" 	&& mkdir -p /usr/src/rebar3-src 	&& curl -fSL -o rebar3-src.tar.gz "$REBAR3_DOWNLOAD_URL" 	&& echo "$REBAR3_DOWNLOAD_SHA256 rebar3-src.tar.gz" | sha256sum -c - 	&& tar -xzf rebar3-src.tar.gz -C /usr/src/rebar3-src --strip-components=1 	&& rm rebar3-src.tar.gz 	&& cd /usr/src/rebar3-src 	&& HOME=$PWD ./bootstrap 	&& install -v ./rebar3 /usr/local/bin/ 	&& rm -rf /usr/src/rebar3-src 	&& apt-get purge -y --auto-remove $buildDeps $fetchDeps 	&& rm -rf $ERL_TOP /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:13 GMT
CMD ["erl"]
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c53b5102ae94673baee55822cf70d1572d57a9ad3cec472cf368269ee5a527ee`  
		Last Modified: Sat, 19 Dec 2026 02:47:25 GMT  
		Size: 60.3 MB (60313076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `erlang:25-slim` - unknown; unknown

```console
$ docker pull erlang@sha256:0bc57abf3e07b0f5c0a6468dbc975c64c1b388d2664589b65ff66c062f986a08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3848593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07be5ee61e7d3d9970c06289e65976d4044d8ea80697d50b27b765b8a9be7623`

```dockerfile
```

-	Layers:
	-	`sha256:b333c73a0510214195361046389ded97692d041305952faed75d3a3b94bb0b84`  
		Last Modified: Sat, 19 Dec 2026 02:47:24 GMT  
		Size: 3.8 MB (3835063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d40db099131092a8ab32bc70f55e8b21187d59a8d57de0988079365608f4deb3`  
		Last Modified: Sat, 19 Dec 2026 02:47:24 GMT  
		Size: 13.5 KB (13530 bytes)  
		MIME: application/vnd.in-toto+json
