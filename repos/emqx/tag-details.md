<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `emqx`

-	[`emqx:5`](#emqx5)
-	[`emqx:5.7`](#emqx57)
-	[`emqx:5.7.2`](#emqx572)
-	[`emqx:5.8`](#emqx58)
-	[`emqx:5.8.8`](#emqx588)
-	[`emqx:latest`](#emqxlatest)

## `emqx:5`

```console
$ docker pull emqx@sha256:450fb37e7b14ee233f4eb9fb450b53519fa306bf62bd1b28e65d5b7d234fabb9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5` - linux; amd64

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

### `emqx:5` - unknown; unknown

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

### `emqx:5` - linux; arm64 variant v8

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

### `emqx:5` - unknown; unknown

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

## `emqx:5.7`

```console
$ docker pull emqx@sha256:e2db16323364bae9472151b0251ffb327f69380614a6640007e96d53adc8b131
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.7` - linux; amd64

```console
$ docker pull emqx@sha256:d77933bd5782b3b377ca3e64db429d46aa4694cfcada986ed06480ba8057ab3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125229230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b59cd154c78c870f55ea9b8ce01b36266f0ae3786f905f12df83729d1aadca1f`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:13:23 GMT
ENV EMQX_VERSION=5.7.2
# Sat, 19 Dec 2026 02:13:23 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Sat, 19 Dec 2026 02:13:23 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Sat, 19 Dec 2026 02:13:23 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:23 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:23 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:23 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:23 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:23 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:23 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:23 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:23 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2b72c3fe93f830a48f6913dc3d238b2304b20241d2e34b4a56e53790e6337e6`  
		Last Modified: Sat, 19 Dec 2026 02:13:41 GMT  
		Size: 97.0 MB (96974387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce6f974a554e5fa88e05b3d69b83f7c1305f7479eb60dfcd4e578a872f6c53c`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 1.0 KB (1028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7` - unknown; unknown

```console
$ docker pull emqx@sha256:e07bd2aafc95c3e630aa66def45f3d88e0f2d68adba2312709fcb843e57f83e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00da5c605d24c50952752d9844ff5430486e3f8d2284af56fcc3505e99014485`

```dockerfile
```

-	Layers:
	-	`sha256:1ad68e2a127612ad8a27f63273e1807678abbb4c487c74743de55ca367bdbbcb`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 2.8 MB (2775713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d6e1e091afb23e7f038fe28c6ef222ab177b9c340c8b7ec4242e2ee8934bf9b`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 11.9 KB (11907 bytes)  
		MIME: application/vnd.in-toto+json

### `emqx:5.7` - linux; arm64 variant v8

```console
$ docker pull emqx@sha256:83fe275893c64ed4f1b8e64d71e3d388080cadf394893cdba970f3432f456787
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.7 MB (121698534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:190a281d1f069ba7b32177dffb02ada97141daae620b3f8693869768448848b5`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
ENV EMQX_VERSION=5.7.2
# Sat, 19 Dec 2026 02:13:11 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Sat, 19 Dec 2026 02:13:11 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Sat, 19 Dec 2026 02:13:11 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:11 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:11 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:11 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:11 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:11 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:11 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:11 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:11 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d41f1bb62b3e19474222076195c5b9ee6b3ac0eeec39e3a1e872a0c26ed8e2e`  
		Last Modified: Sat, 19 Dec 2026 02:13:29 GMT  
		Size: 93.5 MB (93543356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e39efcefd1ace9dc5618f3f0b787a07c606defbc243f31bdb7b1a202b8ae2c64`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7` - unknown; unknown

```console
$ docker pull emqx@sha256:3f22d1c19fa13917648b7b351d5d075747bebf89eab9adf07ddc63911da5b2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d6b9dc93d4e03695ed19c8eba4b37167f3eb145825067e22aad5bf6d1313a1d`

```dockerfile
```

-	Layers:
	-	`sha256:d5c5d7c15321ca956148fc8d8bb4a1b0c5e7f3bee159859124c7fa3b9c723bc2`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 2.8 MB (2775969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71c501f78a83e465dde318b9c00f776e0ed7aeea079003da8041e7683ae5d17e`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 12.0 KB (11988 bytes)  
		MIME: application/vnd.in-toto+json

## `emqx:5.7.2`

```console
$ docker pull emqx@sha256:e2db16323364bae9472151b0251ffb327f69380614a6640007e96d53adc8b131
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.7.2` - linux; amd64

```console
$ docker pull emqx@sha256:d77933bd5782b3b377ca3e64db429d46aa4694cfcada986ed06480ba8057ab3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125229230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b59cd154c78c870f55ea9b8ce01b36266f0ae3786f905f12df83729d1aadca1f`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:13:23 GMT
ENV EMQX_VERSION=5.7.2
# Sat, 19 Dec 2026 02:13:23 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Sat, 19 Dec 2026 02:13:23 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Sat, 19 Dec 2026 02:13:23 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:23 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:23 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:23 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:23 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:23 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:23 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:23 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:23 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2b72c3fe93f830a48f6913dc3d238b2304b20241d2e34b4a56e53790e6337e6`  
		Last Modified: Sat, 19 Dec 2026 02:13:41 GMT  
		Size: 97.0 MB (96974387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce6f974a554e5fa88e05b3d69b83f7c1305f7479eb60dfcd4e578a872f6c53c`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 1.0 KB (1028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7.2` - unknown; unknown

```console
$ docker pull emqx@sha256:e07bd2aafc95c3e630aa66def45f3d88e0f2d68adba2312709fcb843e57f83e4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00da5c605d24c50952752d9844ff5430486e3f8d2284af56fcc3505e99014485`

```dockerfile
```

-	Layers:
	-	`sha256:1ad68e2a127612ad8a27f63273e1807678abbb4c487c74743de55ca367bdbbcb`  
		Last Modified: Sat, 19 Dec 2026 02:13:38 GMT  
		Size: 2.8 MB (2775713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d6e1e091afb23e7f038fe28c6ef222ab177b9c340c8b7ec4242e2ee8934bf9b`  
		Last Modified: Sat, 19 Dec 2026 02:13:39 GMT  
		Size: 11.9 KB (11907 bytes)  
		MIME: application/vnd.in-toto+json

### `emqx:5.7.2` - linux; arm64 variant v8

```console
$ docker pull emqx@sha256:83fe275893c64ed4f1b8e64d71e3d388080cadf394893cdba970f3432f456787
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.7 MB (121698534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:190a281d1f069ba7b32177dffb02ada97141daae620b3f8693869768448848b5`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:13:11 GMT
ENV EMQX_VERSION=5.7.2
# Sat, 19 Dec 2026 02:13:11 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Sat, 19 Dec 2026 02:13:11 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Sat, 19 Dec 2026 02:13:11 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Sat, 19 Dec 2026 02:13:11 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Sat, 19 Dec 2026 02:13:11 GMT
WORKDIR /opt/emqx
# Sat, 19 Dec 2026 02:13:11 GMT
USER emqx
# Sat, 19 Dec 2026 02:13:11 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Sat, 19 Dec 2026 02:13:11 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Sat, 19 Dec 2026 02:13:11 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Sat, 19 Dec 2026 02:13:11 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:13:11 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d41f1bb62b3e19474222076195c5b9ee6b3ac0eeec39e3a1e872a0c26ed8e2e`  
		Last Modified: Sat, 19 Dec 2026 02:13:29 GMT  
		Size: 93.5 MB (93543356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e39efcefd1ace9dc5618f3f0b787a07c606defbc243f31bdb7b1a202b8ae2c64`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7.2` - unknown; unknown

```console
$ docker pull emqx@sha256:3f22d1c19fa13917648b7b351d5d075747bebf89eab9adf07ddc63911da5b2cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2787957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d6b9dc93d4e03695ed19c8eba4b37167f3eb145825067e22aad5bf6d1313a1d`

```dockerfile
```

-	Layers:
	-	`sha256:d5c5d7c15321ca956148fc8d8bb4a1b0c5e7f3bee159859124c7fa3b9c723bc2`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 2.8 MB (2775969 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71c501f78a83e465dde318b9c00f776e0ed7aeea079003da8041e7683ae5d17e`  
		Last Modified: Sat, 19 Dec 2026 02:13:27 GMT  
		Size: 12.0 KB (11988 bytes)  
		MIME: application/vnd.in-toto+json

## `emqx:5.8`

```console
$ docker pull emqx@sha256:450fb37e7b14ee233f4eb9fb450b53519fa306bf62bd1b28e65d5b7d234fabb9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.8` - linux; amd64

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

### `emqx:5.8` - unknown; unknown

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

### `emqx:5.8` - linux; arm64 variant v8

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

### `emqx:5.8` - unknown; unknown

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

## `emqx:5.8.8`

```console
$ docker pull emqx@sha256:450fb37e7b14ee233f4eb9fb450b53519fa306bf62bd1b28e65d5b7d234fabb9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.8.8` - linux; amd64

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

### `emqx:5.8.8` - unknown; unknown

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

### `emqx:5.8.8` - linux; arm64 variant v8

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

### `emqx:5.8.8` - unknown; unknown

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
