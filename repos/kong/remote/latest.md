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
