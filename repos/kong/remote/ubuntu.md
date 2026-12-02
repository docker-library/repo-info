## `kong:ubuntu`

```console
$ docker pull kong@sha256:68befe568d7fa6b97106cce18c619659529a065c6ae9d7717b77e906bf216e9e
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
$ docker pull kong@sha256:61492466fced40c78b85a195c02239ed568fe42da7dc30590357c723253672a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.3 MB (121266840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff53f011b9f8cca3cacfe3b7ae1b4e6ee6c8813104ffb776060460f6679b3244`
-	Entrypoint: `["\/docker-entrypoint.sh"]`
-	Default Command: `["kong","docker-start"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:16:02 GMT
LABEL maintainer=Kong Docker Maintainers <docker@konghq.com> (@team-gateway-bot)
# Wed, 02 Dec 2026 05:16:02 GMT
ARG ASSET=ce
# Wed, 02 Dec 2026 05:16:02 GMT
ENV ASSET=ce
# Wed, 02 Dec 2026 05:16:02 GMT
ARG EE_PORTS
# Wed, 02 Dec 2026 05:16:02 GMT
COPY kong.deb /tmp/kong.deb # buildkit
# Wed, 02 Dec 2026 05:16:02 GMT
ARG KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:02 GMT
ENV KONG_VERSION=3.9.5
# Wed, 02 Dec 2026 05:16:02 GMT
ARG KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3
# Wed, 02 Dec 2026 05:16:02 GMT
ARG KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
# Wed, 02 Dec 2026 05:16:22 GMT
# ARGS: ASSET=ce EE_PORTS= KONG_VERSION=3.9.5 KONG_AMD64_SHA=f3204676a00035cbf9ae8289fc62877b97d15a277959635f3af50e100299f1d3 KONG_ARM64_SHA=7a7827b989979ef72463a3bd987c74e3d8849c99dee66481dd3e78ba0833722d
RUN set -ex;     arch=$(dpkg --print-architecture);     case "${arch}" in       amd64) KONG_SHA256=$KONG_AMD64_SHA ;;       arm64) KONG_SHA256=$KONG_ARM64_SHA ;;     esac;     apt-get update     && if [ "$ASSET" = "ce" ] ; then       apt-get install -y --no-install-recommends curl ca-certificates       && UBUNTU_CODENAME=$(cat /etc/os-release | grep UBUNTU_CODENAME | cut -d = -f 2)       && KONG_REPO=$(echo ${KONG_VERSION%.*} | sed 's/\.//')       && curl -fL https://packages.konghq.com/public/gateway-$KONG_REPO/deb/ubuntu/pool/$UBUNTU_CODENAME/main/k/ko/kong_$KONG_VERSION/kong_${KONG_VERSION}_$arch.deb -o /tmp/kong.deb       && apt-get purge -y curl       && echo "$KONG_SHA256  /tmp/kong.deb" | sha256sum -c -       || exit 1;     else       apt-get upgrade -y ;     fi;     apt-get install -y --no-install-recommends unzip git     && apt install --yes --no-install-recommends /tmp/kong.deb     && rm -rf /var/lib/apt/lists/*     && rm -rf /tmp/kong.deb     && chown kong:0 /usr/local/bin/kong     && chown -R kong:0 /usr/local/kong     && ln -sf /usr/local/openresty/bin/resty /usr/local/bin/resty     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/luajit     && ln -sf /usr/local/openresty/luajit/bin/luajit /usr/local/bin/lua     && ln -sf /usr/local/openresty/nginx/sbin/nginx /usr/local/bin/nginx     && if [ "$ASSET" = "ce" ] ; then       kong version ;     fi # buildkit
# Wed, 02 Dec 2026 05:16:22 GMT
COPY docker-entrypoint.sh /docker-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:16:22 GMT
USER kong
# Wed, 02 Dec 2026 05:16:22 GMT
ENTRYPOINT ["/docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:16:22 GMT
EXPOSE map[8000/tcp:{} 8001/tcp:{} 8443/tcp:{} 8444/tcp:{}]
# Wed, 02 Dec 2026 05:16:22 GMT
STOPSIGNAL SIGQUIT
# Wed, 02 Dec 2026 05:16:22 GMT
HEALTHCHECK &{["CMD-SHELL" "kong health"] "10s" "10s" "0s" "0s" '\n'}
# Wed, 02 Dec 2026 05:16:22 GMT
CMD ["kong" "docker-start"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0b29d7a3bf97aca208efdc73854a2e1da95ff8ab25876451acb852d4fc4d1b2`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:683fb531dda8c10ca6edf5f99c323263a6daeefca25de98896730cb7cb49de73`  
		Last Modified: Wed, 02 Dec 2026 05:16:43 GMT  
		Size: 92.3 MB (92301174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02660fce15881f005efeccc363197a1173a543d38c8a5db6fa7fce2168e770da`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 1.2 KB (1162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `kong:ubuntu` - unknown; unknown

```console
$ docker pull kong@sha256:f25f02f8fe4a4800832b3eaab0f430a78623840c029629d5aefcdbaaacc2b868
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5467608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71d9460deda06f74d5ff228db82da021c5d761c8a3f638f8e7f69a64e75fb73e`

```dockerfile
```

-	Layers:
	-	`sha256:aadd9d0632c7de17e695b7dd99141bebabf172725af8eb62be1a5a7eac60f916`  
		Last Modified: Wed, 02 Dec 2026 05:16:41 GMT  
		Size: 5.5 MB (5451250 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5558642082884db3ca783f198e2b892a80ced35f02224375d845f02bcdd2bc2a`  
		Last Modified: Wed, 02 Dec 2026 05:16:40 GMT  
		Size: 16.4 KB (16358 bytes)  
		MIME: application/vnd.in-toto+json
