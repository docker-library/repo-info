<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `kong`

-	[`kong:3`](#kong3)
-	[`kong:3.4`](#kong34)
-	[`kong:3.4-ubuntu`](#kong34-ubuntu)
-	[`kong:3.4.2`](#kong342)
-	[`kong:3.4.2-ubuntu`](#kong342-ubuntu)
-	[`kong:3.8`](#kong38)
-	[`kong:3.8-ubuntu`](#kong38-ubuntu)
-	[`kong:3.8.0`](#kong380)
-	[`kong:3.8.0-ubuntu`](#kong380-ubuntu)
-	[`kong:3.9`](#kong39)
-	[`kong:3.9-ubuntu`](#kong39-ubuntu)
-	[`kong:3.9.5`](#kong395)
-	[`kong:3.9.5-ubuntu`](#kong395-ubuntu)
-	[`kong:latest`](#konglatest)
-	[`kong:ubuntu`](#kongubuntu)

## `kong:3`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.4`

```console
$ docker pull kong@sha256:6191ddb4bbeb6632bbf5192c93bdcfa9fd76ab03855e156152b369490cf3112b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4` - linux; amd64

```console
$ docker pull kong@sha256:66c837974b46d607b8f293876d57d8f7c8bef7e772c68dd36d52842be23c9dca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.7 MB (92687601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c370d26fd60b241f774ce2a998b87ecb6ba8c2daa9f559ce4045e3f1f693eea`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:15 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:15 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:15 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:44:29 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
USER kong
# Wed, 16 Dec 2026 02:44:29 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:29 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:29 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:29 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:29 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43641876d3741f80a3cbf133f45c8717213269f031d866da93471f91f2a33371`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d746015e34bb62366ec6580b5c9b2652bcce57aa927c6a6b24bc0aa4250627be`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 62.8 MB (62809115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55ed8444afc1626f29b6e2c834d5d5efd25211a71e22f93745b84e89d6bb54b`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4` - unknown; unknown

```console
$ docker pull kong@sha256:e6783b4f3b28dcfe7817c1ef52d1e7752adb344ef18c879307986277577669e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6096873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aacfa538ab80d680372032aa3ccae93205e10999ca6557ea4fc8d7c80616b9b7`

```dockerfile
```

-	Layers:
	-	`sha256:bb7e299f88f28352f13a7b7c28b7d59449a13d64e304ee2580218f02af237e51`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 6.1 MB (6081527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08d989e595be3b204133e72a08d39d9d92461e5577372e820acc52b74ddfd734`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.4` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:0c67b4a675e09a87efbdae1f075657c14d9c838278a3fae2eacb6aadc05dc86e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89108801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0669394e0560c9aa96c25068c95c108e5a242c5ae703f7f350f47711d5cae4e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:37 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:37 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:37 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:45:55 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
USER kong
# Wed, 16 Dec 2026 02:45:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:55 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:55 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:55 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:55 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfcb44433cd362211da62d7ec1dcac9e4033c14b1ee64161b8cab7d3f7d27e4`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e13ca9495417331d8ca51f2e75e7d13222ae4494377f018c17b29c725848bfa`  
		Last Modified: Wed, 16 Dec 2026 02:46:15 GMT  
		Size: 61.3 MB (61297149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd85f07a51d034d3b9373f4afc14b372b0e2ef56753df2a6a7dd890682a06f2`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 1.2 KB (1156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4` - unknown; unknown

```console
$ docker pull kong@sha256:e41b103ce34b7bf2d4bb1ecc48c89d5de892ec1fa017ccb9cb76235d6cbf4846
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6075056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79c167a36eb23dc5d94891f7f9c878f1c04ccb1c3a0aba0af6580be7cc54b4b`

```dockerfile
```

-	Layers:
	-	`sha256:4e7aab701b29a895de24cf3a8f35f43a2444cb6400a737ae8bc62949a9dc08de`  
		Last Modified: Wed, 16 Dec 2026 02:46:14 GMT  
		Size: 6.1 MB (6059606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2e90f6ba16136d45168006d9fbf9de3e9f54f67f76bf7ed0779ceea4872b9bf`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 15.4 KB (15450 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.4-ubuntu`

```console
$ docker pull kong@sha256:6191ddb4bbeb6632bbf5192c93bdcfa9fd76ab03855e156152b369490cf3112b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:66c837974b46d607b8f293876d57d8f7c8bef7e772c68dd36d52842be23c9dca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.7 MB (92687601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c370d26fd60b241f774ce2a998b87ecb6ba8c2daa9f559ce4045e3f1f693eea`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:15 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:15 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:15 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:44:29 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
USER kong
# Wed, 16 Dec 2026 02:44:29 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:29 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:29 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:29 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:29 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43641876d3741f80a3cbf133f45c8717213269f031d866da93471f91f2a33371`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d746015e34bb62366ec6580b5c9b2652bcce57aa927c6a6b24bc0aa4250627be`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 62.8 MB (62809115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55ed8444afc1626f29b6e2c834d5d5efd25211a71e22f93745b84e89d6bb54b`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:e6783b4f3b28dcfe7817c1ef52d1e7752adb344ef18c879307986277577669e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6096873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aacfa538ab80d680372032aa3ccae93205e10999ca6557ea4fc8d7c80616b9b7`

```dockerfile
```

-	Layers:
	-	`sha256:bb7e299f88f28352f13a7b7c28b7d59449a13d64e304ee2580218f02af237e51`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 6.1 MB (6081527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08d989e595be3b204133e72a08d39d9d92461e5577372e820acc52b74ddfd734`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.4-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:0c67b4a675e09a87efbdae1f075657c14d9c838278a3fae2eacb6aadc05dc86e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89108801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0669394e0560c9aa96c25068c95c108e5a242c5ae703f7f350f47711d5cae4e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:37 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:37 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:37 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:45:55 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
USER kong
# Wed, 16 Dec 2026 02:45:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:55 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:55 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:55 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:55 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfcb44433cd362211da62d7ec1dcac9e4033c14b1ee64161b8cab7d3f7d27e4`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e13ca9495417331d8ca51f2e75e7d13222ae4494377f018c17b29c725848bfa`  
		Last Modified: Wed, 16 Dec 2026 02:46:15 GMT  
		Size: 61.3 MB (61297149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd85f07a51d034d3b9373f4afc14b372b0e2ef56753df2a6a7dd890682a06f2`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 1.2 KB (1156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:e41b103ce34b7bf2d4bb1ecc48c89d5de892ec1fa017ccb9cb76235d6cbf4846
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6075056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79c167a36eb23dc5d94891f7f9c878f1c04ccb1c3a0aba0af6580be7cc54b4b`

```dockerfile
```

-	Layers:
	-	`sha256:4e7aab701b29a895de24cf3a8f35f43a2444cb6400a737ae8bc62949a9dc08de`  
		Last Modified: Wed, 16 Dec 2026 02:46:14 GMT  
		Size: 6.1 MB (6059606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2e90f6ba16136d45168006d9fbf9de3e9f54f67f76bf7ed0779ceea4872b9bf`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 15.4 KB (15450 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.4.2`

```console
$ docker pull kong@sha256:6191ddb4bbeb6632bbf5192c93bdcfa9fd76ab03855e156152b369490cf3112b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4.2` - linux; amd64

```console
$ docker pull kong@sha256:66c837974b46d607b8f293876d57d8f7c8bef7e772c68dd36d52842be23c9dca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.7 MB (92687601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c370d26fd60b241f774ce2a998b87ecb6ba8c2daa9f559ce4045e3f1f693eea`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:15 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:15 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:15 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:44:29 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
USER kong
# Wed, 16 Dec 2026 02:44:29 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:29 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:29 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:29 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:29 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43641876d3741f80a3cbf133f45c8717213269f031d866da93471f91f2a33371`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d746015e34bb62366ec6580b5c9b2652bcce57aa927c6a6b24bc0aa4250627be`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 62.8 MB (62809115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55ed8444afc1626f29b6e2c834d5d5efd25211a71e22f93745b84e89d6bb54b`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2` - unknown; unknown

```console
$ docker pull kong@sha256:e6783b4f3b28dcfe7817c1ef52d1e7752adb344ef18c879307986277577669e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6096873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aacfa538ab80d680372032aa3ccae93205e10999ca6557ea4fc8d7c80616b9b7`

```dockerfile
```

-	Layers:
	-	`sha256:bb7e299f88f28352f13a7b7c28b7d59449a13d64e304ee2580218f02af237e51`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 6.1 MB (6081527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08d989e595be3b204133e72a08d39d9d92461e5577372e820acc52b74ddfd734`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.4.2` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:0c67b4a675e09a87efbdae1f075657c14d9c838278a3fae2eacb6aadc05dc86e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89108801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0669394e0560c9aa96c25068c95c108e5a242c5ae703f7f350f47711d5cae4e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:37 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:37 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:37 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:45:55 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
USER kong
# Wed, 16 Dec 2026 02:45:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:55 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:55 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:55 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:55 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfcb44433cd362211da62d7ec1dcac9e4033c14b1ee64161b8cab7d3f7d27e4`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e13ca9495417331d8ca51f2e75e7d13222ae4494377f018c17b29c725848bfa`  
		Last Modified: Wed, 16 Dec 2026 02:46:15 GMT  
		Size: 61.3 MB (61297149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd85f07a51d034d3b9373f4afc14b372b0e2ef56753df2a6a7dd890682a06f2`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 1.2 KB (1156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2` - unknown; unknown

```console
$ docker pull kong@sha256:e41b103ce34b7bf2d4bb1ecc48c89d5de892ec1fa017ccb9cb76235d6cbf4846
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6075056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79c167a36eb23dc5d94891f7f9c878f1c04ccb1c3a0aba0af6580be7cc54b4b`

```dockerfile
```

-	Layers:
	-	`sha256:4e7aab701b29a895de24cf3a8f35f43a2444cb6400a737ae8bc62949a9dc08de`  
		Last Modified: Wed, 16 Dec 2026 02:46:14 GMT  
		Size: 6.1 MB (6059606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2e90f6ba16136d45168006d9fbf9de3e9f54f67f76bf7ed0779ceea4872b9bf`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 15.4 KB (15450 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.4.2-ubuntu`

```console
$ docker pull kong@sha256:6191ddb4bbeb6632bbf5192c93bdcfa9fd76ab03855e156152b369490cf3112b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4.2-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:66c837974b46d607b8f293876d57d8f7c8bef7e772c68dd36d52842be23c9dca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.7 MB (92687601 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c370d26fd60b241f774ce2a998b87ecb6ba8c2daa9f559ce4045e3f1f693eea`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:15 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:15 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:15 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:15 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:44:15 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:44:29 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:29 GMT
USER kong
# Wed, 16 Dec 2026 02:44:29 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:29 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:29 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:29 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:29 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43641876d3741f80a3cbf133f45c8717213269f031d866da93471f91f2a33371`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 123.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d746015e34bb62366ec6580b5c9b2652bcce57aa927c6a6b24bc0aa4250627be`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 62.8 MB (62809115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55ed8444afc1626f29b6e2c834d5d5efd25211a71e22f93745b84e89d6bb54b`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:e6783b4f3b28dcfe7817c1ef52d1e7752adb344ef18c879307986277577669e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6096873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aacfa538ab80d680372032aa3ccae93205e10999ca6557ea4fc8d7c80616b9b7`

```dockerfile
```

-	Layers:
	-	`sha256:bb7e299f88f28352f13a7b7c28b7d59449a13d64e304ee2580218f02af237e51`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 6.1 MB (6081527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08d989e595be3b204133e72a08d39d9d92461e5577372e820acc52b74ddfd734`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.4.2-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:0c67b4a675e09a87efbdae1f075657c14d9c838278a3fae2eacb6aadc05dc86e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89108801 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0669394e0560c9aa96c25068c95c108e5a242c5ae703f7f350f47711d5cae4e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:37 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:37 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:37 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:37 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ENV KONG_VERSION=3.4.2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Wed, 16 Dec 2026 02:45:37 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Wed, 16 Dec 2026 02:45:55 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:55 GMT
USER kong
# Wed, 16 Dec 2026 02:45:55 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:55 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:55 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:55 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:55 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfcb44433cd362211da62d7ec1dcac9e4033c14b1ee64161b8cab7d3f7d27e4`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e13ca9495417331d8ca51f2e75e7d13222ae4494377f018c17b29c725848bfa`  
		Last Modified: Wed, 16 Dec 2026 02:46:15 GMT  
		Size: 61.3 MB (61297149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcd85f07a51d034d3b9373f4afc14b372b0e2ef56753df2a6a7dd890682a06f2`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 1.2 KB (1156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:e41b103ce34b7bf2d4bb1ecc48c89d5de892ec1fa017ccb9cb76235d6cbf4846
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6075056 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c79c167a36eb23dc5d94891f7f9c878f1c04ccb1c3a0aba0af6580be7cc54b4b`

```dockerfile
```

-	Layers:
	-	`sha256:4e7aab701b29a895de24cf3a8f35f43a2444cb6400a737ae8bc62949a9dc08de`  
		Last Modified: Wed, 16 Dec 2026 02:46:14 GMT  
		Size: 6.1 MB (6059606 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2e90f6ba16136d45168006d9fbf9de3e9f54f67f76bf7ed0779ceea4872b9bf`  
		Last Modified: Wed, 16 Dec 2026 02:46:13 GMT  
		Size: 15.4 KB (15450 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.8`

```console
$ docker pull kong@sha256:3ecd325774abf9cc11cc1364811defe22260f466d55f8fafc4d50fc9c27082fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8` - linux; amd64

```console
$ docker pull kong@sha256:ffedb8fd56a60d614a30c3a8cd163e90b0466a327c62679b72f62ec0a48568e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.9 MB (117866707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9f8c727a23c84570ccd76dce190b03093500e9ccf83d036d221f210d828cae2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:12 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:12 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:12 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:44:30 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
USER kong
# Wed, 16 Dec 2026 02:44:30 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:30 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:30 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:30 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:30 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb8743af472bffcca5a015e2af478710727ef3b3ab1a3bc7100a5b20c529a8f2`  
		Last Modified: Wed, 16 Dec 2026 02:44:49 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd24e70cdd1f944af38faec318a82308c3e09995b5c40ffbf76d2c231e0539c9`  
		Last Modified: Wed, 16 Dec 2026 02:44:52 GMT  
		Size: 88.0 MB (87988213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e337b858d2c6df88e5bf29aacd6ccdb626f2073b8af87ed58a3a8c1360b0c0`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8` - unknown; unknown

```console
$ docker pull kong@sha256:a807a0877bcf350f9e5dfb31d2bd679b775f364800c092cd818077562c3d0f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5394728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edbe93160d0c36ccb035b0e1de6b80f915d1318515543ce62c9d82694b8452c0`

```dockerfile
```

-	Layers:
	-	`sha256:5d0f13d2a031608760fc2893012b92b0bc721878ae40d46cf8015801c643f45e`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 5.4 MB (5379382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:352b2292a4780821fc9d090deda7e5313b1f5e97f1e4a55b1462fc8015954d2a`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.8` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:86fd64f4716765777457ff1b1017d223ad3339dd0ddd6b05812eac981d872fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115113638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb5d4345c49f7fca89f2c1d062e250e43128eb2945f1b7e57bf2d1a67c8125bf`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:27 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:27 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:27 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:45:48 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
USER kong
# Wed, 16 Dec 2026 02:45:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:48 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:48 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:48 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:48 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e53da2710c5b8a27420e0523de85523a383b7f0b5ff70ddd8d0366e2815193cf`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c7796b49159d1f62d08a4ef6468ab58a9091c01d6c2c9c7fefa2a98f7712d2`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 87.3 MB (87301989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9562bd4d27df31febbc19a0f678e1aa96f52efcb9e7e35626385752608cd4f40`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8` - unknown; unknown

```console
$ docker pull kong@sha256:cd70dc70700b72848808f5091da7f0a9b5279e20069ec724ce11ee3ffe16806a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92d6b7a6cf630df13ba4fdba515dc18d0b4b4332bffac165d59d802f189229d7`

```dockerfile
```

-	Layers:
	-	`sha256:478d456d8bc0c5cade4809a706a0684e54319ae58e72324054cceaf89d4b1fb1`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 5.4 MB (5385708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fd5c963ec3be56ec81cc7ad21d3c2c25a374bdebc64421506c98dececc70fbe`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 15.4 KB (15449 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.8-ubuntu`

```console
$ docker pull kong@sha256:3ecd325774abf9cc11cc1364811defe22260f466d55f8fafc4d50fc9c27082fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:ffedb8fd56a60d614a30c3a8cd163e90b0466a327c62679b72f62ec0a48568e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.9 MB (117866707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9f8c727a23c84570ccd76dce190b03093500e9ccf83d036d221f210d828cae2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:12 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:12 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:12 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:44:30 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
USER kong
# Wed, 16 Dec 2026 02:44:30 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:30 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:30 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:30 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:30 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb8743af472bffcca5a015e2af478710727ef3b3ab1a3bc7100a5b20c529a8f2`  
		Last Modified: Wed, 16 Dec 2026 02:44:49 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd24e70cdd1f944af38faec318a82308c3e09995b5c40ffbf76d2c231e0539c9`  
		Last Modified: Wed, 16 Dec 2026 02:44:52 GMT  
		Size: 88.0 MB (87988213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e337b858d2c6df88e5bf29aacd6ccdb626f2073b8af87ed58a3a8c1360b0c0`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:a807a0877bcf350f9e5dfb31d2bd679b775f364800c092cd818077562c3d0f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5394728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edbe93160d0c36ccb035b0e1de6b80f915d1318515543ce62c9d82694b8452c0`

```dockerfile
```

-	Layers:
	-	`sha256:5d0f13d2a031608760fc2893012b92b0bc721878ae40d46cf8015801c643f45e`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 5.4 MB (5379382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:352b2292a4780821fc9d090deda7e5313b1f5e97f1e4a55b1462fc8015954d2a`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.8-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:86fd64f4716765777457ff1b1017d223ad3339dd0ddd6b05812eac981d872fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115113638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb5d4345c49f7fca89f2c1d062e250e43128eb2945f1b7e57bf2d1a67c8125bf`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:27 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:27 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:27 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:45:48 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
USER kong
# Wed, 16 Dec 2026 02:45:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:48 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:48 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:48 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:48 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e53da2710c5b8a27420e0523de85523a383b7f0b5ff70ddd8d0366e2815193cf`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c7796b49159d1f62d08a4ef6468ab58a9091c01d6c2c9c7fefa2a98f7712d2`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 87.3 MB (87301989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9562bd4d27df31febbc19a0f678e1aa96f52efcb9e7e35626385752608cd4f40`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:cd70dc70700b72848808f5091da7f0a9b5279e20069ec724ce11ee3ffe16806a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92d6b7a6cf630df13ba4fdba515dc18d0b4b4332bffac165d59d802f189229d7`

```dockerfile
```

-	Layers:
	-	`sha256:478d456d8bc0c5cade4809a706a0684e54319ae58e72324054cceaf89d4b1fb1`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 5.4 MB (5385708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fd5c963ec3be56ec81cc7ad21d3c2c25a374bdebc64421506c98dececc70fbe`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 15.4 KB (15449 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.8.0`

```console
$ docker pull kong@sha256:3ecd325774abf9cc11cc1364811defe22260f466d55f8fafc4d50fc9c27082fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8.0` - linux; amd64

```console
$ docker pull kong@sha256:ffedb8fd56a60d614a30c3a8cd163e90b0466a327c62679b72f62ec0a48568e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.9 MB (117866707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9f8c727a23c84570ccd76dce190b03093500e9ccf83d036d221f210d828cae2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:12 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:12 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:12 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:44:30 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
USER kong
# Wed, 16 Dec 2026 02:44:30 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:30 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:30 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:30 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:30 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb8743af472bffcca5a015e2af478710727ef3b3ab1a3bc7100a5b20c529a8f2`  
		Last Modified: Wed, 16 Dec 2026 02:44:49 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd24e70cdd1f944af38faec318a82308c3e09995b5c40ffbf76d2c231e0539c9`  
		Last Modified: Wed, 16 Dec 2026 02:44:52 GMT  
		Size: 88.0 MB (87988213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e337b858d2c6df88e5bf29aacd6ccdb626f2073b8af87ed58a3a8c1360b0c0`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0` - unknown; unknown

```console
$ docker pull kong@sha256:a807a0877bcf350f9e5dfb31d2bd679b775f364800c092cd818077562c3d0f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5394728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edbe93160d0c36ccb035b0e1de6b80f915d1318515543ce62c9d82694b8452c0`

```dockerfile
```

-	Layers:
	-	`sha256:5d0f13d2a031608760fc2893012b92b0bc721878ae40d46cf8015801c643f45e`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 5.4 MB (5379382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:352b2292a4780821fc9d090deda7e5313b1f5e97f1e4a55b1462fc8015954d2a`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.8.0` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:86fd64f4716765777457ff1b1017d223ad3339dd0ddd6b05812eac981d872fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115113638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb5d4345c49f7fca89f2c1d062e250e43128eb2945f1b7e57bf2d1a67c8125bf`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:27 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:27 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:27 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:45:48 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
USER kong
# Wed, 16 Dec 2026 02:45:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:48 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:48 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:48 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:48 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e53da2710c5b8a27420e0523de85523a383b7f0b5ff70ddd8d0366e2815193cf`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c7796b49159d1f62d08a4ef6468ab58a9091c01d6c2c9c7fefa2a98f7712d2`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 87.3 MB (87301989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9562bd4d27df31febbc19a0f678e1aa96f52efcb9e7e35626385752608cd4f40`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0` - unknown; unknown

```console
$ docker pull kong@sha256:cd70dc70700b72848808f5091da7f0a9b5279e20069ec724ce11ee3ffe16806a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92d6b7a6cf630df13ba4fdba515dc18d0b4b4332bffac165d59d802f189229d7`

```dockerfile
```

-	Layers:
	-	`sha256:478d456d8bc0c5cade4809a706a0684e54319ae58e72324054cceaf89d4b1fb1`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 5.4 MB (5385708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fd5c963ec3be56ec81cc7ad21d3c2c25a374bdebc64421506c98dececc70fbe`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 15.4 KB (15449 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.8.0-ubuntu`

```console
$ docker pull kong@sha256:3ecd325774abf9cc11cc1364811defe22260f466d55f8fafc4d50fc9c27082fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8.0-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:ffedb8fd56a60d614a30c3a8cd163e90b0466a327c62679b72f62ec0a48568e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.9 MB (117866707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9f8c727a23c84570ccd76dce190b03093500e9ccf83d036d221f210d828cae2`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:12 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:12 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:12 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:12 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:44:12 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:44:30 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:30 GMT
USER kong
# Wed, 16 Dec 2026 02:44:30 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:30 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:30 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:30 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:30 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb8743af472bffcca5a015e2af478710727ef3b3ab1a3bc7100a5b20c529a8f2`  
		Last Modified: Wed, 16 Dec 2026 02:44:49 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd24e70cdd1f944af38faec318a82308c3e09995b5c40ffbf76d2c231e0539c9`  
		Last Modified: Wed, 16 Dec 2026 02:44:52 GMT  
		Size: 88.0 MB (87988213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e337b858d2c6df88e5bf29aacd6ccdb626f2073b8af87ed58a3a8c1360b0c0`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:a807a0877bcf350f9e5dfb31d2bd679b775f364800c092cd818077562c3d0f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5394728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edbe93160d0c36ccb035b0e1de6b80f915d1318515543ce62c9d82694b8452c0`

```dockerfile
```

-	Layers:
	-	`sha256:5d0f13d2a031608760fc2893012b92b0bc721878ae40d46cf8015801c643f45e`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 5.4 MB (5379382 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:352b2292a4780821fc9d090deda7e5313b1f5e97f1e4a55b1462fc8015954d2a`  
		Last Modified: Wed, 16 Dec 2026 02:44:50 GMT  
		Size: 15.3 KB (15346 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.8.0-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:86fd64f4716765777457ff1b1017d223ad3339dd0ddd6b05812eac981d872fa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115113638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb5d4345c49f7fca89f2c1d062e250e43128eb2945f1b7e57bf2d1a67c8125bf`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:27 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:27 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:27 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:27 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ENV KONG_VERSION=3.8.0
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Wed, 16 Dec 2026 02:45:27 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Wed, 16 Dec 2026 02:45:48 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:48 GMT
USER kong
# Wed, 16 Dec 2026 02:45:48 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:48 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:48 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:48 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:48 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e53da2710c5b8a27420e0523de85523a383b7f0b5ff70ddd8d0366e2815193cf`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c7796b49159d1f62d08a4ef6468ab58a9091c01d6c2c9c7fefa2a98f7712d2`  
		Last Modified: Wed, 16 Dec 2026 02:46:11 GMT  
		Size: 87.3 MB (87301989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9562bd4d27df31febbc19a0f678e1aa96f52efcb9e7e35626385752608cd4f40`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:cd70dc70700b72848808f5091da7f0a9b5279e20069ec724ce11ee3ffe16806a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5401157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92d6b7a6cf630df13ba4fdba515dc18d0b4b4332bffac165d59d802f189229d7`

```dockerfile
```

-	Layers:
	-	`sha256:478d456d8bc0c5cade4809a706a0684e54319ae58e72324054cceaf89d4b1fb1`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 5.4 MB (5385708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4fd5c963ec3be56ec81cc7ad21d3c2c25a374bdebc64421506c98dececc70fbe`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 15.4 KB (15449 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.9`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.9` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.9-ubuntu`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.9-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.9.5`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9.5` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.9.5` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:3.9.5-ubuntu`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9.5-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:3.9.5-ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:latest`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:latest` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:latest` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:latest` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:latest` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json

## `kong:ubuntu`

```console
$ docker pull kong@sha256:f39e2df1b00f104c8c430f423e6753b669a901da7bb420803524dafdf6594683
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:53b30021ac5f7feaa61f7024403b70b582d918f391a67e4031406e1a74891b62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.5 MB (120522277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4050f186b0a34bbdad63ea55f5efcca6f56974127eb291b8c75729de01cb589b`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:44:05 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:44:05 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:44:05 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:44:05 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:44:05 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:44:24 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:44:24 GMT
USER kong
# Wed, 16 Dec 2026 02:44:24 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:44:24 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:44:24 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:44:24 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:44:24 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4692259b5380b9bf24bbee5a777eddb12926d0c0ba91dcab3cc5d3cc540b062`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ad82f832bafaac89da3b389b795743bf15af509c15c6ed2710a0c0c797bc50`  
		Last Modified: Wed, 16 Dec 2026 02:44:48 GMT  
		Size: 90.7 MB (90725165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0983b8de52dc1af0b69668cfc34cbaa1e06e3dac0dfbc566a322950f9c97cee3`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:eb69f08d8f5d4393847901767071022892dfd7a02b7ddb846e4dab37e0e925fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5497424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aebc7aa8d15442dfe56a40aef9f798b6e00f2aeed68af993659e728d68f3bec7`

```dockerfile
```

-	Layers:
	-	`sha256:adf1d4130e7acb3440cb29dd62575ef84f6bbffe8a41c8e0be217753c55ff27d`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 5.5 MB (5481206 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93e29b9d96863d1c676575b6d3fd993459533cec37cac273f3ffef69fe812d31`  
		Last Modified: Wed, 16 Dec 2026 02:44:46 GMT  
		Size: 16.2 KB (16218 bytes)  
		MIME: application/vnd.in-toto+json

### `kong:ubuntu` - linux; arm64 variant v8

```console
$ docker pull kong@sha256:dbabf057d2ff7909aba55a19aef4de23cc6299bd26165ef51a194664e63a156d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (119004784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:192ce517ab56615bd19eadedb7e0b750e966b2bd842e5bc777a0ef9a6a0e329e`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:26 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 16 Dec 2026 02:45:26 GMT
ARG ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ENV ASSET=ce
# Wed, 16 Dec 2026 02:45:26 GMT
ARG EE_PORTS
# Wed, 16 Dec 2026 02:45:26 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ENV KONG_VERSION=3.9.5
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 16 Dec 2026 02:45:26 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 16 Dec 2026 02:45:45 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:45:45 GMT
USER kong
# Wed, 16 Dec 2026 02:45:45 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:45 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 16 Dec 2026 02:45:45 GMT
STOPSIGNAL SIGQUIT
# Wed, 16 Dec 2026 02:45:45 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 16 Dec 2026 02:45:45 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ea8ee33cebf828e6634eed619d25f257090f4a44a3495aa3342c89cdc4812`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccebad7309bff0b8aec84b91a5bb2186aeb352f44092f6c58bda17d2ef72702f`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 90.0 MB (90035778 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5b054aa8f28a0492216f0eb4d9dad19448d675d1c300f3e3d44554f3b76f585`  
		Last Modified: Wed, 16 Dec 2026 02:46:07 GMT  
		Size: 1.2 KB (1161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:607dd6598e4e2c27958761c203aa3e56ce2658dddb84f8de63d44132bcaacd81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5504731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a85a314959ce1b84542617a1e87b98416e85ade4c4a8fcb541c7805528d013`

```dockerfile
```

-	Layers:
	-	`sha256:81cc4c84a25bde4693d4cf7bb46731490c07809ddd8eba01fae21da14d070128`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 5.5 MB (5488373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9af83b6626c26f71e85daba71706b5a9e718a3a1b86a0946ed52fe1a8bf1c77`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json
