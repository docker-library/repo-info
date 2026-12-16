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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:a6bed82003d56a884daa317231148415d238917705b06e0057b4416d8f1ed15a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4` - linux; amd64

```console
$ docker pull kong@sha256:e6b828f116926874a7c5db1eebd41955da64a64a3edb2a599e8b2bc8d885308a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92885770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db4cfc1b85f793b69538d4c016c16063e84219381b28c96eed3328e08bfb53c0`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:43 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:43 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:43 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ENV KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Fri, 20 Nov 2026 03:23:58 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
USER kong
# Fri, 20 Nov 2026 03:23:58 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:58 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:58 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:58 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:58 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9d0e07632718722bcb43709e04386d9dae5eabb27ad17285306726a4362c1f`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57fc6603667cd10033ac9cff65e8dae279f62343453a6884911fc1a1b6c0bf3`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 62.8 MB (62814670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d988a432762623050670dc1fe32f4f361077d084a1dcbc200f453197103283d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4` - unknown; unknown

```console
$ docker pull kong@sha256:5b837894da202c19e20bd0c7baffcfc39579a10db05785db73efa32b16b7b42b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6062041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a0f47259e0589aec6fdb4d2bfc1397553bcae8a9ba16a88eb11ce7c3c8a400`

```dockerfile
```

-	Layers:
	-	`sha256:c8281a6226a2b2cbc20a72e077eb5116b95818bc053a6582ff3e421950d6d34d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 6.0 MB (6046695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:351f453ba0fea1e03ebeb19391c83b14c2051017f2388d1ef56d40c2d7f651f2`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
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
$ docker pull kong@sha256:a6bed82003d56a884daa317231148415d238917705b06e0057b4416d8f1ed15a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:e6b828f116926874a7c5db1eebd41955da64a64a3edb2a599e8b2bc8d885308a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92885770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db4cfc1b85f793b69538d4c016c16063e84219381b28c96eed3328e08bfb53c0`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:43 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:43 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:43 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ENV KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Fri, 20 Nov 2026 03:23:58 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
USER kong
# Fri, 20 Nov 2026 03:23:58 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:58 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:58 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:58 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:58 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9d0e07632718722bcb43709e04386d9dae5eabb27ad17285306726a4362c1f`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57fc6603667cd10033ac9cff65e8dae279f62343453a6884911fc1a1b6c0bf3`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 62.8 MB (62814670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d988a432762623050670dc1fe32f4f361077d084a1dcbc200f453197103283d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:5b837894da202c19e20bd0c7baffcfc39579a10db05785db73efa32b16b7b42b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6062041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a0f47259e0589aec6fdb4d2bfc1397553bcae8a9ba16a88eb11ce7c3c8a400`

```dockerfile
```

-	Layers:
	-	`sha256:c8281a6226a2b2cbc20a72e077eb5116b95818bc053a6582ff3e421950d6d34d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 6.0 MB (6046695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:351f453ba0fea1e03ebeb19391c83b14c2051017f2388d1ef56d40c2d7f651f2`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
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
$ docker pull kong@sha256:a6bed82003d56a884daa317231148415d238917705b06e0057b4416d8f1ed15a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4.2` - linux; amd64

```console
$ docker pull kong@sha256:e6b828f116926874a7c5db1eebd41955da64a64a3edb2a599e8b2bc8d885308a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92885770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db4cfc1b85f793b69538d4c016c16063e84219381b28c96eed3328e08bfb53c0`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:43 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:43 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:43 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ENV KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Fri, 20 Nov 2026 03:23:58 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
USER kong
# Fri, 20 Nov 2026 03:23:58 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:58 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:58 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:58 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:58 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9d0e07632718722bcb43709e04386d9dae5eabb27ad17285306726a4362c1f`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57fc6603667cd10033ac9cff65e8dae279f62343453a6884911fc1a1b6c0bf3`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 62.8 MB (62814670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d988a432762623050670dc1fe32f4f361077d084a1dcbc200f453197103283d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2` - unknown; unknown

```console
$ docker pull kong@sha256:5b837894da202c19e20bd0c7baffcfc39579a10db05785db73efa32b16b7b42b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6062041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a0f47259e0589aec6fdb4d2bfc1397553bcae8a9ba16a88eb11ce7c3c8a400`

```dockerfile
```

-	Layers:
	-	`sha256:c8281a6226a2b2cbc20a72e077eb5116b95818bc053a6582ff3e421950d6d34d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 6.0 MB (6046695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:351f453ba0fea1e03ebeb19391c83b14c2051017f2388d1ef56d40c2d7f651f2`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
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
$ docker pull kong@sha256:a6bed82003d56a884daa317231148415d238917705b06e0057b4416d8f1ed15a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.4.2-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:e6b828f116926874a7c5db1eebd41955da64a64a3edb2a599e8b2bc8d885308a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **92.9 MB (92885770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db4cfc1b85f793b69538d4c016c16063e84219381b28c96eed3328e08bfb53c0`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:43 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:43 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:43 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:43 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ENV KONG_VERSION=3.4.2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2
# Fri, 20 Nov 2026 03:23:43 GMT
ARG KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
# Fri, 20 Nov 2026 03:23:58 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.4.2 KONG_AMD64_SHA=b6bf56a5088660e7cac748a005af8d977be7177e64b0abfe1e7f77d797cdc0e2 KONG_ARM64_SHA=8bca79a6337a6299316cca4e2f9a766df09268359292686498db18a48d883689
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:58 GMT
USER kong
# Fri, 20 Nov 2026 03:23:58 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:58 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:58 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:58 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:58 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e9d0e07632718722bcb43709e04386d9dae5eabb27ad17285306726a4362c1f`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57fc6603667cd10033ac9cff65e8dae279f62343453a6884911fc1a1b6c0bf3`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 62.8 MB (62814670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d988a432762623050670dc1fe32f4f361077d084a1dcbc200f453197103283d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 1.2 KB (1158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.4.2-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:5b837894da202c19e20bd0c7baffcfc39579a10db05785db73efa32b16b7b42b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.1 MB (6062041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3a0f47259e0589aec6fdb4d2bfc1397553bcae8a9ba16a88eb11ce7c3c8a400`

```dockerfile
```

-	Layers:
	-	`sha256:c8281a6226a2b2cbc20a72e077eb5116b95818bc053a6582ff3e421950d6d34d`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
		Size: 6.0 MB (6046695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:351f453ba0fea1e03ebeb19391c83b14c2051017f2388d1ef56d40c2d7f651f2`  
		Last Modified: Fri, 20 Nov 2026 03:24:12 GMT  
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
$ docker pull kong@sha256:999216386c697a8dc04d7bdd0d1036db712796c1f3f7b0982a07edb404072573
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8` - linux; amd64

```console
$ docker pull kong@sha256:fe16fd2e42e826f5e7c08803ec31f7aada79317de299c7f39d3736eed2c1db43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118051927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de247a5b9ebdb487125dd39e6b5a345da0b57d627a0ca503c1bcbf3cdc5450c1`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:40 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:40 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:40 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ENV KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Fri, 20 Nov 2026 03:23:59 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
USER kong
# Fri, 20 Nov 2026 03:23:59 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:59 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:59 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:59 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:59 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e3673009f4fbac4937e9f93d22ea8aecc43f2001a0d8468fd2be0269a58189a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84a1bccb219f2ea7e1e07270e6303fe11b2b9285da680fbd5f8c0f4e39ec536`  
		Last Modified: Fri, 20 Nov 2026 03:24:17 GMT  
		Size: 88.0 MB (87980830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c662f2cd6afd4b67c7fa52c2dd69d26f0861f6a5f9ff7b997effb8185c7a85e`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8` - unknown; unknown

```console
$ docker pull kong@sha256:2202b882fd7aa27882962f161329d958b3ca48da5b0a671c063ad05fc6539870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5361837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68c2aa7f71aec8f94148fae87e5b58b3996eaa50d911b845f635dd1a50d3d67d`

```dockerfile
```

-	Layers:
	-	`sha256:8c69afb464378bd6b16d602898cd541a5d0ee55662fc6808d435ca2e9e70e44c`  
		Last Modified: Fri, 20 Nov 2026 03:24:15 GMT  
		Size: 5.3 MB (5346492 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94d17570f91ad96a77061c7095c4e61ea3ce3962a4554e6948f8349f64d0be8a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 15.3 KB (15345 bytes)  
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
$ docker pull kong@sha256:999216386c697a8dc04d7bdd0d1036db712796c1f3f7b0982a07edb404072573
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:fe16fd2e42e826f5e7c08803ec31f7aada79317de299c7f39d3736eed2c1db43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118051927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de247a5b9ebdb487125dd39e6b5a345da0b57d627a0ca503c1bcbf3cdc5450c1`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:40 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:40 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:40 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ENV KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Fri, 20 Nov 2026 03:23:59 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
USER kong
# Fri, 20 Nov 2026 03:23:59 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:59 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:59 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:59 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:59 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e3673009f4fbac4937e9f93d22ea8aecc43f2001a0d8468fd2be0269a58189a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84a1bccb219f2ea7e1e07270e6303fe11b2b9285da680fbd5f8c0f4e39ec536`  
		Last Modified: Fri, 20 Nov 2026 03:24:17 GMT  
		Size: 88.0 MB (87980830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c662f2cd6afd4b67c7fa52c2dd69d26f0861f6a5f9ff7b997effb8185c7a85e`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:2202b882fd7aa27882962f161329d958b3ca48da5b0a671c063ad05fc6539870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5361837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68c2aa7f71aec8f94148fae87e5b58b3996eaa50d911b845f635dd1a50d3d67d`

```dockerfile
```

-	Layers:
	-	`sha256:8c69afb464378bd6b16d602898cd541a5d0ee55662fc6808d435ca2e9e70e44c`  
		Last Modified: Fri, 20 Nov 2026 03:24:15 GMT  
		Size: 5.3 MB (5346492 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94d17570f91ad96a77061c7095c4e61ea3ce3962a4554e6948f8349f64d0be8a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 15.3 KB (15345 bytes)  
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
$ docker pull kong@sha256:999216386c697a8dc04d7bdd0d1036db712796c1f3f7b0982a07edb404072573
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8.0` - linux; amd64

```console
$ docker pull kong@sha256:fe16fd2e42e826f5e7c08803ec31f7aada79317de299c7f39d3736eed2c1db43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118051927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de247a5b9ebdb487125dd39e6b5a345da0b57d627a0ca503c1bcbf3cdc5450c1`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:40 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:40 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:40 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ENV KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Fri, 20 Nov 2026 03:23:59 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
USER kong
# Fri, 20 Nov 2026 03:23:59 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:59 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:59 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:59 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:59 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e3673009f4fbac4937e9f93d22ea8aecc43f2001a0d8468fd2be0269a58189a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84a1bccb219f2ea7e1e07270e6303fe11b2b9285da680fbd5f8c0f4e39ec536`  
		Last Modified: Fri, 20 Nov 2026 03:24:17 GMT  
		Size: 88.0 MB (87980830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c662f2cd6afd4b67c7fa52c2dd69d26f0861f6a5f9ff7b997effb8185c7a85e`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0` - unknown; unknown

```console
$ docker pull kong@sha256:2202b882fd7aa27882962f161329d958b3ca48da5b0a671c063ad05fc6539870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5361837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68c2aa7f71aec8f94148fae87e5b58b3996eaa50d911b845f635dd1a50d3d67d`

```dockerfile
```

-	Layers:
	-	`sha256:8c69afb464378bd6b16d602898cd541a5d0ee55662fc6808d435ca2e9e70e44c`  
		Last Modified: Fri, 20 Nov 2026 03:24:15 GMT  
		Size: 5.3 MB (5346492 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94d17570f91ad96a77061c7095c4e61ea3ce3962a4554e6948f8349f64d0be8a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 15.3 KB (15345 bytes)  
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
$ docker pull kong@sha256:999216386c697a8dc04d7bdd0d1036db712796c1f3f7b0982a07edb404072573
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.8.0-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:fe16fd2e42e826f5e7c08803ec31f7aada79317de299c7f39d3736eed2c1db43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.1 MB (118051927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de247a5b9ebdb487125dd39e6b5a345da0b57d627a0ca503c1bcbf3cdc5450c1`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Fri, 20 Nov 2026 03:23:40 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Fri, 20 Nov 2026 03:23:40 GMT
ARG ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ENV ASSET=ce
# Fri, 20 Nov 2026 03:23:40 GMT
ARG EE_PORTS
# Fri, 20 Nov 2026 03:23:40 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ENV KONG_VERSION=3.8.0
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987
# Fri, 20 Nov 2026 03:23:40 GMT
ARG KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
# Fri, 20 Nov 2026 03:23:59 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.8.0 KONG_AMD64_SHA=d7f3bb1b34128ebefc7c1dadf552b88903631d33e479715545c1e1b8f9468987 KONG_ARM64_SHA=21a35f15c1ee96996da8739c9bcc937e164b5a075db64c0a7e17b5443af458bf
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Fri, 20 Nov 2026 03:23:59 GMT
USER kong
# Fri, 20 Nov 2026 03:23:59 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Fri, 20 Nov 2026 03:23:59 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Fri, 20 Nov 2026 03:23:59 GMT
STOPSIGNAL SIGQUIT
# Fri, 20 Nov 2026 03:23:59 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Fri, 20 Nov 2026 03:23:59 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e3673009f4fbac4937e9f93d22ea8aecc43f2001a0d8468fd2be0269a58189a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84a1bccb219f2ea7e1e07270e6303fe11b2b9285da680fbd5f8c0f4e39ec536`  
		Last Modified: Fri, 20 Nov 2026 03:24:17 GMT  
		Size: 88.0 MB (87980830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c662f2cd6afd4b67c7fa52c2dd69d26f0861f6a5f9ff7b997effb8185c7a85e`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 1.2 KB (1157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.8.0-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:2202b882fd7aa27882962f161329d958b3ca48da5b0a671c063ad05fc6539870
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5361837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68c2aa7f71aec8f94148fae87e5b58b3996eaa50d911b845f635dd1a50d3d67d`

```dockerfile
```

-	Layers:
	-	`sha256:8c69afb464378bd6b16d602898cd541a5d0ee55662fc6808d435ca2e9e70e44c`  
		Last Modified: Fri, 20 Nov 2026 03:24:15 GMT  
		Size: 5.3 MB (5346492 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94d17570f91ad96a77061c7095c4e61ea3ce3962a4554e6948f8349f64d0be8a`  
		Last Modified: Fri, 20 Nov 2026 03:24:14 GMT  
		Size: 15.3 KB (15345 bytes)  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9.5` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:3.9.5-ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:3.9.5-ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:latest` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:latest` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
$ docker pull kong@sha256:4b9d225428bbb20c82a10df3436844811e3f64b4a866df05e6b1eb38f7c17041
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `kong:ubuntu` - linux; amd64

```console
$ docker pull kong@sha256:5866385081be63f6a8b7fd88ccf4105254183e8223e4ff51eff769bda6e0ddae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.9 MB (122924277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcc3c9aa5eab278f727ed2f1151c3aae5da6eab8d549173ca0d78169341cbffd`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:06 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:06 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:06 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:06 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:06 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:23 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:23 GMT
USER kong
# Wed, 02 Dec 2026 05:16:23 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:23 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:23 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:23 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:23 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1ec9dc1edb9a78cae2afdc93f5c9f92354a5118f4fed9423d79b4d9cc63e16a`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de4aa725b4a64bd63e29d6a65f1af2b0bd5c4cdcbf22961acb08638bc8442d3e`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 93.1 MB (93129171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06c9f6d647fb536054d588cf7ef0ceb8de25c101caaf599e6bdc2cfb588f6545`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 1.2 KB (1160 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:4f5a760ccf0ad71a82093b74e20c3f3a0b13dac096d595d88ffb7b77d33b42a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5460301 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8873aedbd9d2df0fe99922aa4b8f57f5c9e0bf1d68ecbe5958db012ccaae9e48`

```dockerfile
```

-	Layers:
	-	`sha256:fad7842c0e6e5c618ef48d78d7eb8b42dc80ab69e5fb85f3c3082512921b96db`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.4 MB (5444083 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6b1f070007a1b0f722d4657726f32f64f09070283bc925ce124cd7ab3dac0da8`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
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
