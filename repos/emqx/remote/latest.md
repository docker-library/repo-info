## `emqx:latest`

```console
$ docker pull emqx@sha256:450fb37e7b14ee233f4eb9fb450b53519fa306bf62bd1b28e65d5b7d234fabb9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:latest` - linux; amd64

```console
$ docker pull emqx@sha256:eb96ab67e820c7b976c87594c1f3df74b4173b469c0d1ada80aa58b76793a0ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.6 MB (108559273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6990163d7eb3197a9ca9d22cd1c2061088842ac440d90bcbf4a49b6dc75a7b6a`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:15 GMT
ENV EMQX_VERSION=5.8.8
# Sat, 19 Dec 2026 02:13:15 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Sat, 19 Dec 2026 02:13:15 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Sat, 19 Dec 2026 02:13:15 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:15 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:15 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:15 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:15 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:15 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:15 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:15 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:15 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dae7b02b32964b5c850711bfe197637f40459914ad8a1405f79a85d9ab3d23d`  
		Last Modified: Sat, 19 Dec 2026 02:13:31 GMT  
		Size: 78.6 MB (78628397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdfb0e9a38638bfcdcfdb393acc7816cfade4cc162fb61499a3f84bef5dab37d`  
		Last Modified: Sat, 19 Dec 2026 02:13:29 GMT  
		Size: 1.0 KB (1029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:latest` - unknown; unknown

```console
$ docker pull emqx@sha256:7a59e1d76ddcfabddc77f9eccbab38a9b5f77764786066f0e100d23d53613909
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2441224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23bbfa2ea5c3b5cebc7bb6181db539bd7e5e1762d71094a5ce91720e488f1729`

```dockerfile
```

-	Layers:
	-	`sha256:56671ad4cf7aa86e42a3b380c3451e8f31d03d3a6b4c6daa1f9c2266ca9613bc`  
		Last Modified: Sat, 19 Dec 2026 02:13:29 GMT  
		Size: 2.4 MB (2428738 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a87d65e3cfe9664b1ab18cc2d6455c248d01d76cf2afbdb55aa456b7c6676972`  
		Last Modified: Sat, 19 Dec 2026 02:13:29 GMT  
		Size: 12.5 KB (12486 bytes)  
		MIME: application/vnd.in-toto+json

### `emqx:latest` - linux; arm64 variant v8

```console
$ docker pull emqx@sha256:1c5fddb8de3113e1b163770e3642c2b20795ae885b7bce100616fecc60a9c20d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.8 MB (106824583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dce2564803406cfd3c1e7f2ffe4f9029bfb4a089cda2e6a60419c9511cf56fc`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:12 GMT
ENV EMQX_VERSION=5.8.8
# Sat, 19 Dec 2026 02:13:12 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Sat, 19 Dec 2026 02:13:12 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Sat, 19 Dec 2026 02:13:12 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:12 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:12 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:12 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:12 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:12 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:12 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:12 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:12 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d46c222fab40ee686ced49e3ab6f58e74658a4b8cc59fd3bb0d805c4318e9f60`  
		Last Modified: Sat, 19 Dec 2026 02:13:28 GMT  
		Size: 76.5 MB (76539231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a91d91d00e3586ebce1a32d0133dca2271f3b99311d84e5bc408121dc3bb04d1`  
		Last Modified: Sat, 19 Dec 2026 02:13:25 GMT  
		Size: 1.0 KB (1029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:latest` - unknown; unknown

```console
$ docker pull emqx@sha256:92267a526938339af1cd2766d3b929582765f956ff240d63b72dd6f101b3b988
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2441637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e76ca4d4dd3a276370fcf07c442088dfec1dfb1c8ff9f3799b29cade08f3f934`

```dockerfile
```

-	Layers:
	-	`sha256:53c884fc7731b5234040165d7d5d34d7f6b77fed7b06a3be7eb50d197bb9eb6a`  
		Last Modified: Sat, 19 Dec 2026 02:13:26 GMT  
		Size: 2.4 MB (2429047 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4e27ec8f2478b7aac1b41dbc977243bf4ba29d357af4fcb658776e42ca245cad`  
		Last Modified: Sat, 19 Dec 2026 02:13:25 GMT  
		Size: 12.6 KB (12590 bytes)  
		MIME: application/vnd.in-toto+json
