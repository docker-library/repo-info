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
$ docker pull emqx@sha256:ead2e4941fe37a64dccad9dcc60702b456e720563d3138f64d8c5fe308804639
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5` - linux; amd64

```console
$ docker pull emqx@sha256:314c5dab0c1cbf759c1f25c1cf568546d9ecad95c09978198bbb36f641c9dd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.5 MB (108468132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0473a3a4e3649e51fc7e647410057f6352f771549ef9951a52712b30ac2f7015`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
ENV EMQX_VERSION=5.8.8
# Tue, 24 Nov 2026 04:13:35 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Tue, 24 Nov 2026 04:13:35 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Tue, 24 Nov 2026 04:13:35 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:35 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:35 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:35 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:35 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:35 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:35 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bddfb0a9c247e28c520fa0ea453955f4bcf7fbd2d13f846e686ce0ff5c2a5f7a`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 78.6 MB (78624887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e86c2be53b12ece45c45fa326ebad925c28cdb3f8d54ab168ec0e79bad7585f0`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5` - unknown; unknown

```console
$ docker pull emqx@sha256:84f633dce2c206e3346e74ce47806955d8d5a552700ad66a568bab1b473fac48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2420932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1079024ee529d3b18a3a8b9e00c2d8a748f3a83c82f9edada2b5f56b1dcd84f9`

```dockerfile
```

-	Layers:
	-	`sha256:097d6eaeb9fc6cec003b78aa6740e08383c896ea9ee31de4ca88fd57ec3d82bd`  
		Last Modified: Tue, 24 Nov 2026 04:13:48 GMT  
		Size: 2.4 MB (2408446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:194bdaec26165c451258f98389397a247d1bc94a44d7de9992d34b9309f6ba8b`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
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
$ docker pull emqx@sha256:7192c0825fead8886f5643d2f5f296296f1bec7bcfdbc29aef8f577c2bd46cfa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.7` - linux; amd64

```console
$ docker pull emqx@sha256:e321ae3ce2708053b70fd522c05106898a0af39d77bfa436fc6f9250422b61d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125223365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274640597488370d23e0c599f3ae849306936618f9f83cab3843527f38c718f1`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:13:36 GMT
ENV EMQX_VERSION=5.7.2
# Tue, 24 Nov 2026 04:13:36 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Tue, 24 Nov 2026 04:13:36 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Tue, 24 Nov 2026 04:13:36 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:36 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:36 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:36 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:36 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:36 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:36 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:36 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:36 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ce35971d03a943f5079f312d2e2a8c64d288a5ee0a4745f8766f809d7a37ec0`  
		Last Modified: Tue, 24 Nov 2026 04:13:53 GMT  
		Size: 97.0 MB (96974342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8779353ef49a6a87dbfee2d78ccc3fd7e07ff78d6c9250187b4f4bb778a35bdf`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7` - unknown; unknown

```console
$ docker pull emqx@sha256:3a0fc69e567fee97d486a5f885b1f97c60718f66ae1e946037926d84aaa8bd5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2767432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ab2cf96e09991931a4e041c37d817fd7c25e940e7b2c1de5ee700781c2d09d8`

```dockerfile
```

-	Layers:
	-	`sha256:59176c79aff36f4dd863e258c4d699a682fa36fbc0171c531cf9fd207fa13b67`  
		Last Modified: Tue, 24 Nov 2026 04:13:51 GMT  
		Size: 2.8 MB (2755524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d507a521d244e57a677582b7e515047bf83b33744a6b48665e6abafa8c1859`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 11.9 KB (11908 bytes)  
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
$ docker pull emqx@sha256:7192c0825fead8886f5643d2f5f296296f1bec7bcfdbc29aef8f577c2bd46cfa
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.7.2` - linux; amd64

```console
$ docker pull emqx@sha256:e321ae3ce2708053b70fd522c05106898a0af39d77bfa436fc6f9250422b61d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.2 MB (125223365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:274640597488370d23e0c599f3ae849306936618f9f83cab3843527f38c718f1`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:13:36 GMT
ENV EMQX_VERSION=5.7.2
# Tue, 24 Nov 2026 04:13:36 GMT
ENV AMD64_SHA256=1f32fb90ca5e7b3d2a447a82d4e3d22397e25bc97800bdcb1deb6d2a685c1c35
# Tue, 24 Nov 2026 04:13:36 GMT
ENV ARM64_SHA256=6bfa8c774a9f7b2957a6519e428c96d58ac4f748ddd0b40dd2b429d270fcf9c0
# Tue, 24 Nov 2026 04:13:36 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:36 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:36 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:36 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:36 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:36 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:36 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:36 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:36 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ce35971d03a943f5079f312d2e2a8c64d288a5ee0a4745f8766f809d7a37ec0`  
		Last Modified: Tue, 24 Nov 2026 04:13:53 GMT  
		Size: 97.0 MB (96974342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8779353ef49a6a87dbfee2d78ccc3fd7e07ff78d6c9250187b4f4bb778a35bdf`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.7.2` - unknown; unknown

```console
$ docker pull emqx@sha256:3a0fc69e567fee97d486a5f885b1f97c60718f66ae1e946037926d84aaa8bd5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.8 MB (2767432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9ab2cf96e09991931a4e041c37d817fd7c25e940e7b2c1de5ee700781c2d09d8`

```dockerfile
```

-	Layers:
	-	`sha256:59176c79aff36f4dd863e258c4d699a682fa36fbc0171c531cf9fd207fa13b67`  
		Last Modified: Tue, 24 Nov 2026 04:13:51 GMT  
		Size: 2.8 MB (2755524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26d507a521d244e57a677582b7e515047bf83b33744a6b48665e6abafa8c1859`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 11.9 KB (11908 bytes)  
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
$ docker pull emqx@sha256:ead2e4941fe37a64dccad9dcc60702b456e720563d3138f64d8c5fe308804639
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.8` - linux; amd64

```console
$ docker pull emqx@sha256:314c5dab0c1cbf759c1f25c1cf568546d9ecad95c09978198bbb36f641c9dd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.5 MB (108468132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0473a3a4e3649e51fc7e647410057f6352f771549ef9951a52712b30ac2f7015`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
ENV EMQX_VERSION=5.8.8
# Tue, 24 Nov 2026 04:13:35 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Tue, 24 Nov 2026 04:13:35 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Tue, 24 Nov 2026 04:13:35 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:35 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:35 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:35 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:35 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:35 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:35 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bddfb0a9c247e28c520fa0ea453955f4bcf7fbd2d13f846e686ce0ff5c2a5f7a`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 78.6 MB (78624887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e86c2be53b12ece45c45fa326ebad925c28cdb3f8d54ab168ec0e79bad7585f0`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.8` - unknown; unknown

```console
$ docker pull emqx@sha256:84f633dce2c206e3346e74ce47806955d8d5a552700ad66a568bab1b473fac48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2420932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1079024ee529d3b18a3a8b9e00c2d8a748f3a83c82f9edada2b5f56b1dcd84f9`

```dockerfile
```

-	Layers:
	-	`sha256:097d6eaeb9fc6cec003b78aa6740e08383c896ea9ee31de4ca88fd57ec3d82bd`  
		Last Modified: Tue, 24 Nov 2026 04:13:48 GMT  
		Size: 2.4 MB (2408446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:194bdaec26165c451258f98389397a247d1bc94a44d7de9992d34b9309f6ba8b`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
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
$ docker pull emqx@sha256:ead2e4941fe37a64dccad9dcc60702b456e720563d3138f64d8c5fe308804639
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:5.8.8` - linux; amd64

```console
$ docker pull emqx@sha256:314c5dab0c1cbf759c1f25c1cf568546d9ecad95c09978198bbb36f641c9dd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.5 MB (108468132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0473a3a4e3649e51fc7e647410057f6352f771549ef9951a52712b30ac2f7015`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
ENV EMQX_VERSION=5.8.8
# Tue, 24 Nov 2026 04:13:35 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Tue, 24 Nov 2026 04:13:35 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Tue, 24 Nov 2026 04:13:35 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:35 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:35 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:35 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:35 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:35 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:35 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bddfb0a9c247e28c520fa0ea453955f4bcf7fbd2d13f846e686ce0ff5c2a5f7a`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 78.6 MB (78624887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e86c2be53b12ece45c45fa326ebad925c28cdb3f8d54ab168ec0e79bad7585f0`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:5.8.8` - unknown; unknown

```console
$ docker pull emqx@sha256:84f633dce2c206e3346e74ce47806955d8d5a552700ad66a568bab1b473fac48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2420932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1079024ee529d3b18a3a8b9e00c2d8a748f3a83c82f9edada2b5f56b1dcd84f9`

```dockerfile
```

-	Layers:
	-	`sha256:097d6eaeb9fc6cec003b78aa6740e08383c896ea9ee31de4ca88fd57ec3d82bd`  
		Last Modified: Tue, 24 Nov 2026 04:13:48 GMT  
		Size: 2.4 MB (2408446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:194bdaec26165c451258f98389397a247d1bc94a44d7de9992d34b9309f6ba8b`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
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
$ docker pull emqx@sha256:ead2e4941fe37a64dccad9dcc60702b456e720563d3138f64d8c5fe308804639
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `emqx:latest` - linux; amd64

```console
$ docker pull emqx@sha256:314c5dab0c1cbf759c1f25c1cf568546d9ecad95c09978198bbb36f641c9dd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.5 MB (108468132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0473a3a4e3649e51fc7e647410057f6352f771549ef9951a52712b30ac2f7015`
-	Entrypoint: `["\/usr\/bin\/docker-entrypoint.sh"]`
-	Default Command: `["\/opt\/emqx\/bin\/emqx","foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:13:35 GMT
ENV EMQX_VERSION=5.8.8
# Tue, 24 Nov 2026 04:13:35 GMT
ENV AMD64_SHA256=cf48d49f80db3d447a8015c222ef7d4686289f799695c7740c153ae6b0185523
# Tue, 24 Nov 2026 04:13:35 GMT
ENV ARM64_SHA256=7ff020a2b9acc488bb26578e966ef212b75b8418fd8d0b7ec193f9af411e1e68
# Tue, 24 Nov 2026 04:13:35 GMT
ENV LC_ALL=C.UTF-8 LANG=C.UTF-8
# Tue, 24 Nov 2026 04:13:35 GMT
RUN set -eu;     apt-get update;     apt-get install -y --no-install-recommends ca-certificates procps curl;     arch=$(dpkg --print-architecture);     if [ ${arch} = "amd64" ]; then sha256="$AMD64_SHA256"; fi;     if [ ${arch} = "arm64" ]; then sha256="$ARM64_SHA256"; fi;     . /etc/os-release;     pkg="emqx-${EMQX_VERSION}-${ID}${VERSION_ID}-${arch}.tar.gz";     curl -f -O -L https://www.emqx.com/en/downloads/broker/v${EMQX_VERSION}/${pkg};     echo "$sha256 *$pkg" | sha256sum -c;     mkdir /opt/emqx;     tar zxf $pkg -C /opt/emqx;     find /opt/emqx -name 'swagger*.js.map' -exec rm {} +;     ln -s /opt/emqx/bin/* /usr/local/bin/;     groupadd -r -g 1000 emqx;     useradd -r -m -u 1000 -g emqx emqx;     chown -R emqx:emqx /opt/emqx;     rm -f $pkg;     rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
WORKDIR /opt/emqx
# Tue, 24 Nov 2026 04:13:35 GMT
USER emqx
# Tue, 24 Nov 2026 04:13:35 GMT
VOLUME [/opt/emqx/log /opt/emqx/data]
# Tue, 24 Nov 2026 04:13:35 GMT
EXPOSE map[18083/tcp:{} 1883/tcp:{} 4370/tcp:{} 5369/tcp:{} 8083/tcp:{} 8084/tcp:{} 8883/tcp:{}]
# Tue, 24 Nov 2026 04:13:35 GMT
COPY docker-entrypoint.sh /usr/bin/ # buildkit
# Tue, 24 Nov 2026 04:13:35 GMT
ENTRYPOINT ["/usr/bin/docker-entrypoint.sh"]
# Tue, 24 Nov 2026 04:13:35 GMT
CMD ["/opt/emqx/bin/emqx" "foreground"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bddfb0a9c247e28c520fa0ea453955f4bcf7fbd2d13f846e686ce0ff5c2a5f7a`  
		Last Modified: Tue, 24 Nov 2026 04:13:50 GMT  
		Size: 78.6 MB (78624887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e86c2be53b12ece45c45fa326ebad925c28cdb3f8d54ab168ec0e79bad7585f0`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
		Size: 1.0 KB (1031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `emqx:latest` - unknown; unknown

```console
$ docker pull emqx@sha256:84f633dce2c206e3346e74ce47806955d8d5a552700ad66a568bab1b473fac48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2420932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1079024ee529d3b18a3a8b9e00c2d8a748f3a83c82f9edada2b5f56b1dcd84f9`

```dockerfile
```

-	Layers:
	-	`sha256:097d6eaeb9fc6cec003b78aa6740e08383c896ea9ee31de4ca88fd57ec3d82bd`  
		Last Modified: Tue, 24 Nov 2026 04:13:48 GMT  
		Size: 2.4 MB (2408446 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:194bdaec26165c451258f98389397a247d1bc94a44d7de9992d34b9309f6ba8b`  
		Last Modified: Tue, 24 Nov 2026 04:13:47 GMT  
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
