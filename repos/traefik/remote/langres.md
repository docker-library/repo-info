## `traefik:langres`

```console
$ docker pull traefik@sha256:8771d62653c04d3de87c50268eae1a37506c4b3e70fa7a16cd2bfb5e45c38ee3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `traefik:langres` - linux; amd64

```console
$ docker pull traefik@sha256:885346c5cf14de082cf1d80445b603d2d4568f6fa2cd8f2265021ec1504ae9aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55486322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff655697110828c86fd0c76c881eb97f0097c6a6d33df3106215c24901baa14d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:25 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:27 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:27 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:27 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:27 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:27 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c774fdce90342021491e9168564201e7f421e4be4faefdbd2b3cae52be2d7a8`  
		Last Modified: Mon, 07 Dec 2026 19:35:47 GMT  
		Size: 412.0 KB (412031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a966060d35f2db7bf2aa583382011fa4c61b63923d6a445a36343264e6786c6c`  
		Last Modified: Mon, 07 Dec 2026 19:35:48 GMT  
		Size: 51.2 MB (51220249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3340336b8de466e8fa680f758607dc9b0692ac4af7d8774990a33c8d1da54a2`  
		Last Modified: Mon, 07 Dec 2026 19:35:47 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:366fbf174c6b851b68b7d37177ff4c56c76a1342e22013d6ddc0554973b4ee81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.6 KB (847626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2095aaea8d063cda5bb5d97270b5727187f1c32d2b85178a741e6300cb2f324e`

```dockerfile
```

-	Layers:
	-	`sha256:083788cfb23fc47d5c7222ae2688414e5c4f2727476cafd38daf271b55b98141`  
		Last Modified: Mon, 07 Dec 2026 19:35:47 GMT  
		Size: 835.6 KB (835619 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9ec71a7c198daeb6437cc9689c1a518d4158cb32c7ab8559ff8ddb276e7ad2e`  
		Last Modified: Mon, 07 Dec 2026 19:35:47 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm variant v6

```console
$ docker pull traefik@sha256:d519097a71dfe3850c1fb314330fe9d1a90ba470cc40e252501e500f7ea83de4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50883309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3491d054ee7e035345493807c6394628319bc3e4d85e6fd72fb2d559a302ba54`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:40 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:43 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:43 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:43 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:43 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:43 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:43 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b2233dcf15ce781b835b52b80618fb134aa2271568680fb37bbb5c8e02965be`  
		Last Modified: Mon, 07 Dec 2026 19:37:52 GMT  
		Size: 413.7 KB (413736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82bc2ab0ab72a2580060e6338dd2d763464a2d3b5d6b9d118d44266c939640f7`  
		Last Modified: Mon, 07 Dec 2026 19:37:54 GMT  
		Size: 46.9 MB (46910802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11cd59c26a71fc7c7050b6e553d5e0f336ea490a4f89d852e31f64966d0dadec`  
		Last Modified: Mon, 07 Dec 2026 19:37:52 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:c70621966eb8b809c4f2afb904b16f8ff70c9dadb14bc9f3529921ae379abc1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 KB (11893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:041386fb42c3be417ad8840ea668626055e39dd58fcb88e86939ef9b0a8a7a73`

```dockerfile
```

-	Layers:
	-	`sha256:d1f4b22fe8e311c7a0f80fd6b8c9843cd0b8835aaaf6c9ab277d43b28b92b564`  
		Last Modified: Mon, 07 Dec 2026 19:37:52 GMT  
		Size: 11.9 KB (11893 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:d018047b863e216cf171ef51e65a98bdfa80f8ee5736d0c544e45da5acc18163
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50156789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ef6343be6660238e070ec722238c6ab6bfd8175a7fd6aaec0239ab66c9c7983`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:34 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:37 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:37 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:37 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:37 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:37 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:37 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d19fcaf8743949fd7841f768600c77a3cd20da3ac1208277fd222ed0a00785c`  
		Last Modified: Mon, 07 Dec 2026 19:37:58 GMT  
		Size: 415.6 KB (415563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81590ddbd16639abec38555915216e52c519ec2f7483c016cc9db67702a205bb`  
		Last Modified: Mon, 07 Dec 2026 19:37:59 GMT  
		Size: 45.6 MB (45550263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca2e801ce197372121e81025dec4dc150de6484110471f2918601dfdeb3942c`  
		Last Modified: Mon, 07 Dec 2026 19:37:58 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:071527a4f7979b414417e2475b96f5d497bf43329f1d31e6bde8a2bc093b5c0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.2 KB (847175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bd1799097ed9d9c0c8ab0dc4e74c8335e01eb8d1d7fd7c4fd0ccdcf8a995b87`

```dockerfile
```

-	Layers:
	-	`sha256:7f0ea26e2d767f957c334e39f1eccd16bb82eeff85a0289283429a19f52b2a8f`  
		Last Modified: Mon, 07 Dec 2026 19:37:58 GMT  
		Size: 835.0 KB (835037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bf3fc8ba46be82990b9620ceada560796be879128325a90f947b022c9ef689d2`  
		Last Modified: Mon, 07 Dec 2026 19:37:58 GMT  
		Size: 12.1 KB (12138 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; ppc64le

```console
$ docker pull traefik@sha256:8a3a489367eb87b63fd2503ee3a6d4d5fecda72efa75f97e7dff23872d75ca55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48571757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44eabf966973a30bf7d80cd5a96ddbecae1b9f4367f3cda0bf319b2243b4a9d4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:00 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:36:07 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:36:07 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:36:07 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe32879777e336470b3b1dbab579540165148917fef9a5d8084a462789b5a57d`  
		Last Modified: Mon, 07 Dec 2026 19:36:59 GMT  
		Size: 416.1 KB (416069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dc94af482d826103c2d46425cc9128a109ba9fa8ee5dc7b00d9c3e8e210be38`  
		Last Modified: Mon, 07 Dec 2026 19:37:01 GMT  
		Size: 44.3 MB (44333399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48cd40b592aa528947f460a20e35b13731dc5aca879c04a0346b6674ff925b8`  
		Last Modified: Mon, 07 Dec 2026 19:36:43 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:27bc137140c20c95c744cf26ef25bb980d8118c4de3ff13de9fc910cb48396b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1beddec8c19094b59d718176bc36c7a2a6670337bf4b7bbf0363852809b6b64e`

```dockerfile
```

-	Layers:
	-	`sha256:f240869c9f7e616fc279d6b8b8eb6b7e3fa0a95edf45847ed289205a6745dfa7`  
		Last Modified: Mon, 07 Dec 2026 19:36:59 GMT  
		Size: 835.0 KB (835008 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b21ddf434201cd427fa0257b250562cd91eb582efdcabdc1b19f62758c094d5f`  
		Last Modified: Mon, 07 Dec 2026 19:36:59 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; riscv64

```console
$ docker pull traefik@sha256:24cb1fc18e8667de1451c83c46ec1a2855e7b09787bed56f9c63baada81dae89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53225615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddbeecdbd68c19ccb208f06c99df0fade5a46125c2d0f9a1a42c31794284eaff`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:19 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:44:27 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:44:27 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89de1ac074b1d074adeb8ff1079ffeba407bdcac8adc04e63181a150f80c1344`  
		Last Modified: Mon, 07 Dec 2026 19:42:14 GMT  
		Size: 412.5 KB (412528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:514eb7e064f2471d08d72bb73301d2306b20f39536aad78adfd57fbbacceb37f`  
		Last Modified: Mon, 07 Dec 2026 19:48:16 GMT  
		Size: 49.2 MB (49232108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98a45c0cf189fc1973da1e6d23285629ea0b031462dfb8bf763895a900341ec4`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:ee481a51cddcf240dd806281da84f79b581f6730bb50c850ea22259dcb6a1ab7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:074afbf999015d2c4367fb01614457bac01020a8fb356ca69435f7131b5ec9d7`

```dockerfile
```

-	Layers:
	-	`sha256:e3c003caa70a2cea41b5f024f0e6131fb7cdbe1287b9f326108e04744fc217d7`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 835.0 KB (835004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c37a387b505fca18b96b87e14c8c133a04bf38e526b8939e116a2da4111d1af5`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; s390x

```console
$ docker pull traefik@sha256:be8ed14e2604781fe07bde2cf1a47c19c0bc5472b7c9895417ad945ac6ddfdd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.5 MB (53506134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d78bba9fa667d782865547a761e2c482a118e0db6067387a4049a34f1f2e8e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:49 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:52 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:52 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:52 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:075cd07391bdd464d965cea809eb8c7dfbbf8208a1fda46fec89340cce8540aa`  
		Last Modified: Mon, 07 Dec 2026 19:36:37 GMT  
		Size: 413.4 KB (413434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9280c22ef766a57a4f3a7a86e679cc95074eacc89049b6d227bf65920ebf9e6d`  
		Last Modified: Mon, 07 Dec 2026 19:36:41 GMT  
		Size: 49.4 MB (49371661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68cfbcbb7119da88ca5d5edd33e3f8a1f046e364c3aaa0ce6bec3ca904d8b824`  
		Last Modified: Mon, 07 Dec 2026 19:36:39 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:ec776acf64cbc4dd9139e00d0a9ed4fffa6fc588c0eada404087fe85e850904d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.0 KB (846973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89de6138955a45a45854234f2ef9c15db97b27613b56b35f3b2a3871b1886f69`

```dockerfile
```

-	Layers:
	-	`sha256:69e0bccb2bd7a8dbd9f8b714ed8151f8f48faf93a1481a5a24565ca4ea34f8de`  
		Last Modified: Mon, 07 Dec 2026 19:36:39 GMT  
		Size: 835.0 KB (834966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9b580d1ceaeeceee45977e668d8cf92c2acfced9b9020a6c51be617671074c9`  
		Last Modified: Mon, 07 Dec 2026 19:36:39 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json
