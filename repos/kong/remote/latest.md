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
