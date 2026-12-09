## `caddy:latest`

```console
$ docker pull caddy@sha256:05d7be1eb161002c57802c6e55758fb833decec4de0ad085a91306d42c7dba41
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `caddy:latest` - linux; amd64

```console
$ docker pull caddy@sha256:fc9cbc100585871d18d4e451cca7021785c90a7006087427ae5ceb3e4efe6424
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.8 MB (24793574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5813f7eb9b94fac4970f9f576695fe1ed1d53d41586fd3eaa350caf7c4627d9c`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:37:06 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Thu, 05 Nov 2026 19:37:07 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Thu, 05 Nov 2026 19:37:08 GMT
ENV CADDY_VERSION=v2.11.9
# Thu, 05 Nov 2026 19:37:08 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Thu, 05 Nov 2026 19:37:08 GMT
ENV XDG_CONFIG_HOME=/config
# Thu, 05 Nov 2026 19:37:08 GMT
ENV XDG_DATA_HOME=/data
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.title=Caddy
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Thu, 05 Nov 2026 19:37:08 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Thu, 05 Nov 2026 19:37:08 GMT
EXPOSE map[80/tcp:{}]
# Thu, 05 Nov 2026 19:37:08 GMT
EXPOSE map[443/tcp:{}]
# Thu, 05 Nov 2026 19:37:08 GMT
EXPOSE map[443/udp:{}]
# Thu, 05 Nov 2026 19:37:08 GMT
EXPOSE map[2019/tcp:{}]
# Thu, 05 Nov 2026 19:37:08 GMT
WORKDIR /srv
# Thu, 05 Nov 2026 19:37:08 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4d6974dbf71e422d13654405f502ff60ea306943b999003c012ecc6dd93d317`  
		Last Modified: Thu, 05 Nov 2026 19:37:15 GMT  
		Size: 2.8 MB (2798840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3a802d3a0a957e15ac518be2f3f3e786b9965895265888c3390753c81d1c085`  
		Last Modified: Thu, 05 Nov 2026 19:37:15 GMT  
		Size: 7.5 KB (7501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5000c332a1cc372a1a248c2923696c0bc7817d213f2db0f4161fc18a3fc17cd7`  
		Last Modified: Thu, 05 Nov 2026 19:37:16 GMT  
		Size: 18.1 MB (18133528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:38891e0175dd27a9b2c2a9e7314b356b0477f0002302bbeb51ccc87491f83abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.6 KB (334614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a48c1497cac67279989d2b2c55010f2ed2546887974c8dfeee774c8cb204f5d`

```dockerfile
```

-	Layers:
	-	`sha256:f4183d0ed1bf0fc5c8a612569bbfe4bd35053c401ddec3523acf17101a388fd5`  
		Last Modified: Thu, 05 Nov 2026 19:37:15 GMT  
		Size: 316.2 KB (316187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed4aeb1ef3c37f8dd726324c7a8739e6a1dcf890a00af32bf17ea28558f0b0bb`  
		Last Modified: Thu, 05 Nov 2026 19:37:15 GMT  
		Size: 18.4 KB (18427 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; arm variant v6

```console
$ docker pull caddy@sha256:212f01d1a8a6ff8d848e22ddc91d43cdcef8f5b8e7d18594aa85a30115ca41ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.5 MB (23532911 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a54869734a59eb6140c1c0e1686989169883d135bae700f099485ad567d44fd`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:41:28 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Thu, 05 Nov 2026 19:41:28 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Thu, 05 Nov 2026 19:41:30 GMT
ENV CADDY_VERSION=v2.11.9
# Thu, 05 Nov 2026 19:41:30 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Thu, 05 Nov 2026 19:41:30 GMT
ENV XDG_CONFIG_HOME=/config
# Thu, 05 Nov 2026 19:41:30 GMT
ENV XDG_DATA_HOME=/data
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.title=Caddy
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Thu, 05 Nov 2026 19:41:30 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Thu, 05 Nov 2026 19:41:30 GMT
EXPOSE map[80/tcp:{}]
# Thu, 05 Nov 2026 19:41:30 GMT
EXPOSE map[443/tcp:{}]
# Thu, 05 Nov 2026 19:41:30 GMT
EXPOSE map[443/udp:{}]
# Thu, 05 Nov 2026 19:41:30 GMT
EXPOSE map[2019/tcp:{}]
# Thu, 05 Nov 2026 19:41:30 GMT
WORKDIR /srv
# Thu, 05 Nov 2026 19:41:30 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b032c41a3f37c20bfbbc5c02d80ac1d74846dcca8292944f71ffc3e571d74039`  
		Last Modified: Thu, 05 Nov 2026 19:41:36 GMT  
		Size: 2.7 MB (2723792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad9547352a067c36add6f0267fe01a01d5a7272d184cec563e5b391ba81d6b5a`  
		Last Modified: Thu, 05 Nov 2026 19:41:36 GMT  
		Size: 7.5 KB (7497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41347bcfb960525416b4aa5dc92ed5a6642a8b4f1fc88681b7ae5672c39c796d`  
		Last Modified: Thu, 05 Nov 2026 19:41:36 GMT  
		Size: 17.2 MB (17243189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:672af181d37f6b649753d980faf7e6d8a2e8a739d6e441ddc962381c37be9779
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **18.4 KB (18352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de2ca18e608ca50b5e8690c26e3fd4c6f7f258b1afd34d32a7f3c24e5bbe7691`

```dockerfile
```

-	Layers:
	-	`sha256:4c979094997c0847f42a662c996716270eb21bc75bf49ffb6b214092aa22d878`  
		Last Modified: Thu, 05 Nov 2026 19:41:36 GMT  
		Size: 18.4 KB (18352 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; arm variant v7

```console
$ docker pull caddy@sha256:cd089201b7f688bdf591b1b4294dfa387e5a3a044b57865b56216c061e6fda3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.1 MB (23095171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0136f3837b1859a48381caaa7a6f53f2da85b25b1adfeaf7cef6708408714f42`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:50:36 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Thu, 05 Nov 2026 19:50:37 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Thu, 05 Nov 2026 19:50:38 GMT
ENV CADDY_VERSION=v2.11.9
# Thu, 05 Nov 2026 19:50:38 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Thu, 05 Nov 2026 19:50:38 GMT
ENV XDG_CONFIG_HOME=/config
# Thu, 05 Nov 2026 19:50:38 GMT
ENV XDG_DATA_HOME=/data
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.title=Caddy
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Thu, 05 Nov 2026 19:50:38 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Thu, 05 Nov 2026 19:50:38 GMT
EXPOSE map[80/tcp:{}]
# Thu, 05 Nov 2026 19:50:38 GMT
EXPOSE map[443/tcp:{}]
# Thu, 05 Nov 2026 19:50:38 GMT
EXPOSE map[443/udp:{}]
# Thu, 05 Nov 2026 19:50:38 GMT
EXPOSE map[2019/tcp:{}]
# Thu, 05 Nov 2026 19:50:38 GMT
WORKDIR /srv
# Thu, 05 Nov 2026 19:50:38 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a166a66fdc739206063f62e681970e08ba059fa3163fa262b70fb81fcfe4761`  
		Last Modified: Thu, 05 Nov 2026 19:50:45 GMT  
		Size: 2.6 MB (2596789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09ec4c244040dd0e735cb528353cba336a6ceef0f3241442c54d044a2f1197b0`  
		Last Modified: Thu, 05 Nov 2026 19:50:45 GMT  
		Size: 7.5 KB (7501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9550363f7cbbd45d15eafb78902a00fa7d74873beaac1f9c1985d37e20ae766`  
		Last Modified: Thu, 05 Nov 2026 19:50:46 GMT  
		Size: 17.2 MB (17223116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:cdad65debfa201ba12eac0f452aad5497e2596a5c9d6a298ff6d70a834c9dcc4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.2 KB (334170 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ccd8525f6d8eb6e2b42fa5108df775493bf1b8dbcdeab8bfa8738822b2564fb`

```dockerfile
```

-	Layers:
	-	`sha256:778f6cc2977df769e3835bc1e2fd1d41441671a6ada992c9cc767484ea3f918b`  
		Last Modified: Thu, 05 Nov 2026 19:50:45 GMT  
		Size: 315.6 KB (315605 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:66ed8d131b04dbd685453c1abcce6f93735705155d2d367a83622a865fdce656`  
		Last Modified: Thu, 05 Nov 2026 19:50:45 GMT  
		Size: 18.6 KB (18565 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; arm64 variant v8

```console
$ docker pull caddy@sha256:9ee998103a2bc0d4392bbe9738b4069da1562d6920b3cd8088cfd098a8270120
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.5 MB (23506604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e5bf6e6409f03049c41cf4b4c29fbd27b21c8551a900bdbceef3c3a5890b9df`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:40:31 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Thu, 05 Nov 2026 19:40:32 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Thu, 05 Nov 2026 19:40:33 GMT
ENV CADDY_VERSION=v2.11.9
# Thu, 05 Nov 2026 19:40:33 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Thu, 05 Nov 2026 19:40:33 GMT
ENV XDG_CONFIG_HOME=/config
# Thu, 05 Nov 2026 19:40:33 GMT
ENV XDG_DATA_HOME=/data
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.title=Caddy
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Thu, 05 Nov 2026 19:40:33 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Thu, 05 Nov 2026 19:40:33 GMT
EXPOSE map[80/tcp:{}]
# Thu, 05 Nov 2026 19:40:33 GMT
EXPOSE map[443/tcp:{}]
# Thu, 05 Nov 2026 19:40:33 GMT
EXPOSE map[443/udp:{}]
# Thu, 05 Nov 2026 19:40:33 GMT
EXPOSE map[2019/tcp:{}]
# Thu, 05 Nov 2026 19:40:33 GMT
WORKDIR /srv
# Thu, 05 Nov 2026 19:40:33 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87e497759aee7d9c950b851bea6e1d811959081c4a4b3cf5f39a93d29116fc15`  
		Last Modified: Thu, 05 Nov 2026 19:40:40 GMT  
		Size: 2.8 MB (2814386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:020ddb702a1f9fc85a74366f5fd4a440005584a112914474e7407f8f648ec0ce`  
		Last Modified: Thu, 05 Nov 2026 19:40:39 GMT  
		Size: 7.5 KB (7502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01380b75b6b6cab3c9576b3e6b5f55a8fb00a4d253f0850a2813b9f5c463537`  
		Last Modified: Thu, 05 Nov 2026 19:40:40 GMT  
		Size: 16.5 MB (16494089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:5c48a4d71b017c280e7abe835f5061dc2e5810e9acda233cbf8ea8ee9140c430
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.3 KB (334251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5417f3f26c9b7aa20c12f4afcc5379faed6bb44e1e75938e8be61ab7bcef182e`

```dockerfile
```

-	Layers:
	-	`sha256:f16e2332dea40ed100dbf0dd2e463e1d81c4f223782921abdc7d59ced61466b4`  
		Last Modified: Thu, 05 Nov 2026 19:40:39 GMT  
		Size: 315.6 KB (315641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44b8117ba1513a48392bc77a4f637e4cd7a8fbe58d071a54706fa392be767e68`  
		Last Modified: Thu, 05 Nov 2026 19:40:39 GMT  
		Size: 18.6 KB (18610 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; ppc64le

```console
$ docker pull caddy@sha256:daf0543b754a882d589852bdb8c502e20b5b5d287ebb43eb27338accf9e14abf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.3 MB (23293958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4734ee1f429285b2c58b9693de4ff7f9fbd190ff0634552680c1f12ee898839`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Fri, 06 Nov 2026 06:51:25 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Fri, 06 Nov 2026 06:51:26 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Fri, 06 Nov 2026 06:51:29 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 06 Nov 2026 06:51:29 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Fri, 06 Nov 2026 06:51:29 GMT
ENV XDG_CONFIG_HOME=/config
# Fri, 06 Nov 2026 06:51:29 GMT
ENV XDG_DATA_HOME=/data
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.title=Caddy
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 06 Nov 2026 06:51:29 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 06 Nov 2026 06:51:29 GMT
EXPOSE map[80/tcp:{}]
# Fri, 06 Nov 2026 06:51:29 GMT
EXPOSE map[443/tcp:{}]
# Fri, 06 Nov 2026 06:51:29 GMT
EXPOSE map[443/udp:{}]
# Fri, 06 Nov 2026 06:51:29 GMT
EXPOSE map[2019/tcp:{}]
# Fri, 06 Nov 2026 06:51:29 GMT
WORKDIR /srv
# Fri, 06 Nov 2026 06:51:29 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46561711c7dc7b44ab9d6f7d142119493478d897957e8f83a64a72d8a20d6f88`  
		Last Modified: Fri, 06 Nov 2026 06:51:41 GMT  
		Size: 2.9 MB (2932208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1627da4ffb594d7ff3fd27f559ef6255db4982cbe9c13221954fc5e39ece836f`  
		Last Modified: Fri, 06 Nov 2026 06:51:41 GMT  
		Size: 7.5 KB (7499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53e96d93bf12a7311dc3d880e999742b1b2bfc4cd8c79dd13d171ccc730daa79`  
		Last Modified: Fri, 06 Nov 2026 06:51:42 GMT  
		Size: 16.5 MB (16532299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:18b2dfd8e4d44f3542ffe0736745fe4d053b7d0001f340f7564d4232e173b7e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 KB (334095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3be145fd43eda78cf289097f754c1a19fcb62eed1eb74ef54ddf9e1242270a5f`

```dockerfile
```

-	Layers:
	-	`sha256:775a220d05a105b0e8b09d1da60bd8533604b98da040f94f480cca6c76c44a05`  
		Last Modified: Fri, 06 Nov 2026 06:51:41 GMT  
		Size: 315.6 KB (315594 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:968d7e3c18c67f460b10df005b54478a192d0b0162dc9df4ff37508b4693cf83`  
		Last Modified: Fri, 06 Nov 2026 06:51:41 GMT  
		Size: 18.5 KB (18501 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; riscv64

```console
$ docker pull caddy@sha256:c1452cfb7312272d50f6e234f1c477f9a9ef130ef5642b3ca9ed0a7fdcb01287
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.8 MB (23764743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f1dd18ecc29b016c5fb2851ebf70cbe370edae9bc34a07efe78bca6990d0ad1`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Fri, 13 Nov 2026 05:08:08 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Fri, 13 Nov 2026 05:08:10 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Fri, 13 Nov 2026 05:08:16 GMT
ENV CADDY_VERSION=v2.11.9
# Fri, 13 Nov 2026 05:08:16 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Fri, 13 Nov 2026 05:08:16 GMT
ENV XDG_CONFIG_HOME=/config
# Fri, 13 Nov 2026 05:08:16 GMT
ENV XDG_DATA_HOME=/data
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.title=Caddy
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Fri, 13 Nov 2026 05:08:16 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Fri, 13 Nov 2026 05:08:16 GMT
EXPOSE map[80/tcp:{}]
# Fri, 13 Nov 2026 05:08:16 GMT
EXPOSE map[443/tcp:{}]
# Fri, 13 Nov 2026 05:08:16 GMT
EXPOSE map[443/udp:{}]
# Fri, 13 Nov 2026 05:08:16 GMT
EXPOSE map[2019/tcp:{}]
# Fri, 13 Nov 2026 05:08:16 GMT
WORKDIR /srv
# Fri, 13 Nov 2026 05:08:16 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1428fdda486130d2b783f293e77973f81612a52500a18b67fe5d49375a8b9fea`  
		Last Modified: Fri, 13 Nov 2026 05:09:16 GMT  
		Size: 2.9 MB (2930587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c58cf66f8f7577362df0d7751d1513c43b1605f69d49772a539a471744563ac`  
		Last Modified: Fri, 13 Nov 2026 05:09:15 GMT  
		Size: 7.5 KB (7506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ea4536cde59e564e52c5e7a0ac48c6faa1de863ad67cd6496d53adbcd7e662c`  
		Last Modified: Fri, 13 Nov 2026 05:09:18 GMT  
		Size: 17.2 MB (17246008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:4b7dec6e4cdda411fad0072f3f4c302a7209cff6c17ac77a9f12128930ec6e22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 KB (334091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3d7ae1eefeef621156eed70e02f961e114358fb94e1d4cb666f24aa74e4ad6b`

```dockerfile
```

-	Layers:
	-	`sha256:854aa67eb34df97e7d0ead8b3b4882f714876ae92735b7ed9234c889262c3f7b`  
		Last Modified: Fri, 13 Nov 2026 05:09:15 GMT  
		Size: 315.6 KB (315590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:553bb6886b376ea951c91cdc192fa2807352a53ee0bd68f8d84d9ef225ea0355`  
		Last Modified: Fri, 13 Nov 2026 05:09:15 GMT  
		Size: 18.5 KB (18501 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - linux; s390x

```console
$ docker pull caddy@sha256:5af946f6ff07e72b22b7cfffea4a7a6afb954fd4f336cdc1a33787b4b39ed9c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.1 MB (24140243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59b48dda171b09b0cc36e1572b2b49a7407e7b90c06e3fe9bfbe9f644575be83`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 22:06:49 GMT
RUN apk add --no-cache 	ca-certificates 	curl 	libcap 	mailcap # buildkit
# Thu, 05 Nov 2026 22:06:50 GMT
RUN set -eux; 	mkdir -p 		/config/caddy 		/data/caddy 		/etc/caddy 		/usr/share/caddy 	; 	chmod 1777 /config/caddy /data/caddy; 	wget -O /etc/caddy/Caddyfile "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"; 	wget -O /usr/share/caddy/index.html "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html" # buildkit
# Thu, 05 Nov 2026 22:06:52 GMT
ENV CADDY_VERSION=v2.11.9
# Thu, 05 Nov 2026 22:06:52 GMT
RUN set -eux; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		x86_64)  binArch='amd64'; checksum='0e85544340290a16ce4bfb76fe7d65e9de1bf3a6e67f5ccfff30b30d27ea4c73e078077b7bf3e58ae60b6b12e44327705287059c775bca5782e8ee85ea7edd75' ;; 		armhf)   binArch='armv6'; checksum='bfd9b415660caccaf5efbba2a8828eb9e61e31609ee6a62d532e70ef1f419e2ba420fdfd1e16c13e4896c33557813f87fddc849de57400eac34c4635f413bc0c' ;; 		armv7)   binArch='armv7'; checksum='ea042518bfb5eec5070a3119430263ae920b2d1e878c733a80d3d0ced1168afe5816362f295de46915d651a67f31f4d8a67ac67326f507d90cda71274b8ee689' ;; 		aarch64) binArch='arm64'; checksum='9e5e76d7888542924de2c25353ae87c5f77e2a22c5b1198633cae13688922282e05383d142599205c88d8d80eee5e967d291214d7abce4835329a191b20dd6e0' ;; 		ppc64el|ppc64le) binArch='ppc64le'; checksum='9b95cfa058e9651c0738179c6c18d0a93eb9c491e5c9ed3d95f30b23e1c9324e739bbf91a3ac0ebf91aaff89e25de1cff22f127484be937c0089b079266cd37f' ;; 		riscv64) binArch='riscv64'; checksum='52c9750b091a297766f2faaa01955eb894b614f4b94a9a418632d67f65f942e5363681869de0a6434d87482ac611f5c228282c23c6a90349085bb17aa3eff686' ;; 		s390x)   binArch='s390x'; checksum='213186130eeab27bc8fff06f4a6cffb253b36f719166c6cb12c539b4432186d6f7938847547a4e5cf47b1525424fdc74813950f08b928f788b7402127eb30e6b' ;; 		*) echo >&2 "error: unsupported architecture ($apkArch)"; exit 1 ;;	esac; 	wget -O /tmp/caddy.tar.gz "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_linux_${binArch}.tar.gz"; 	echo "$checksum  /tmp/caddy.tar.gz" | sha512sum -c; 	tar x -z -f /tmp/caddy.tar.gz -C /usr/bin caddy; 	rm -f /tmp/caddy.tar.gz; 	setcap cap_net_bind_service=+p /usr/bin/caddy; 	chmod +x /usr/bin/caddy; 	caddy version # buildkit
# Thu, 05 Nov 2026 22:06:52 GMT
ENV XDG_CONFIG_HOME=/config
# Thu, 05 Nov 2026 22:06:52 GMT
ENV XDG_DATA_HOME=/data
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.title=Caddy
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Thu, 05 Nov 2026 22:06:52 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Thu, 05 Nov 2026 22:06:52 GMT
EXPOSE map[80/tcp:{}]
# Thu, 05 Nov 2026 22:06:52 GMT
EXPOSE map[443/tcp:{}]
# Thu, 05 Nov 2026 22:06:52 GMT
EXPOSE map[443/udp:{}]
# Thu, 05 Nov 2026 22:06:52 GMT
EXPOSE map[2019/tcp:{}]
# Thu, 05 Nov 2026 22:06:52 GMT
WORKDIR /srv
# Thu, 05 Nov 2026 22:06:52 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a7317850de71a4bee83a440da46045fb0169d5a53e057b0e5738a911ae16fb6`  
		Last Modified: Thu, 05 Nov 2026 22:07:09 GMT  
		Size: 2.9 MB (2914747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b4fddf90ed6794e3e3d7e752840ab797e4285b80a717adca8e45060eb88cfff`  
		Last Modified: Thu, 05 Nov 2026 22:07:08 GMT  
		Size: 7.5 KB (7498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd8c25af912dae30e47d635bdeaf62ce6f311eb6e5134afe3ef90c2f7f12f258`  
		Last Modified: Thu, 05 Nov 2026 22:07:09 GMT  
		Size: 17.5 MB (17497296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `caddy:latest` - unknown; unknown

```console
$ docker pull caddy@sha256:dea9f745c1354f8ad1c7593c72de63700980e2b1acf07e5130f9314e01a3d360
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.0 KB (333965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b13d0bb414fec56163915afb908023bc7984abc8462236c55a404c8cc82d960d`

```dockerfile
```

-	Layers:
	-	`sha256:da468b3c9bbafabaaf66f6ab27a9319035394fc6a054004219c1a004d5a9919c`  
		Last Modified: Thu, 05 Nov 2026 22:07:08 GMT  
		Size: 315.5 KB (315536 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da51a89a0d36e11c1c6c23d1da6e8063d8955c7a9610a15f9346e76e455dfd8b`  
		Last Modified: Thu, 05 Nov 2026 22:07:08 GMT  
		Size: 18.4 KB (18429 bytes)  
		MIME: application/vnd.in-toto+json

### `caddy:latest` - windows version 10.0.26100.34029; amd64

```console
$ docker pull caddy@sha256:56b4f51ca8537cd0280b55b800e808ecc6a462ed0bbea894389728c1db83b379
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2437163038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73bddba8786b1ddcaf0be961df52923ce6758526efb07f50fc2b215bf90807e2`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:45 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:11:57 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Tue, 08 Dec 2026 22:11:59 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 22:12:07 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Tue, 08 Dec 2026 22:12:08 GMT
ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 22:12:08 GMT
ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 22:12:09 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 22:12:10 GMT
LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 22:12:10 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 22:12:11 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 22:12:12 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 22:12:13 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 22:12:13 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 22:12:14 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 22:12:15 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:12:17 GMT
EXPOSE 443
# Tue, 08 Dec 2026 22:12:18 GMT
EXPOSE 443/udp
# Tue, 08 Dec 2026 22:12:18 GMT
EXPOSE 2019
# Tue, 08 Dec 2026 22:12:23 GMT
RUN caddy version
# Tue, 08 Dec 2026 22:12:24 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a6d173cd20b7c97555929c37b893fd1e140eb10695cd481c10b844b3794f4be`  
		Last Modified: Tue, 08 Dec 2026 22:12:34 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:258bf6ce3707ec5f6a4e3d09e925d371924a2bfb9f4444d2f1c4d55d8b6bf271`  
		Last Modified: Tue, 08 Dec 2026 22:12:34 GMT  
		Size: 371.8 KB (371823 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9669d96fec46308d9853f777df97c8333b4f97ecfbec21834cfd0d85d9b3f475`  
		Last Modified: Tue, 08 Dec 2026 22:12:33 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a4462d91be43c2968ecb2f235e68ea8bc9f611fabf2200038bafd670794363e2`  
		Last Modified: Tue, 08 Dec 2026 22:12:36 GMT  
		Size: 18.9 MB (18861015 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:05766305243e718693d4d35822bf2e8303c973ef98b11bbc10228a82a3cbaf85`  
		Last Modified: Tue, 08 Dec 2026 22:12:33 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5f424a2861656c144020be5c2529ed2dc1ce3a5ed56ba9d3a49471c90998593b`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cfe2dbb38073a1563d116d1730e6ec19eaeb5a5af6910b1191bd45df5f251197`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1299 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9afb34cc5313ad0dada3cf2389a6ede6600273bb41fd63c98fffdd725b978e89`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:07147229af0b0ec8bfc01ba73862db00c82f780fc065899df1eadb4a9c5ef809`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1305 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6a26f6d79e28d67f5f83089fac4790398d01d076a0412261bf5f801cbee816f9`  
		Last Modified: Tue, 08 Dec 2026 22:12:32 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b5b1f5161285a901bd70babe81fb147060e39ca540fa4efdbab9308b8f116d3d`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e0d7b1cb59058ffbef6863b5839e28e1d8539bb119d129ded7b30e8e8254af52`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:073599160eb39cb3869264a10afa4d92fb28e168b646399644b591df3479da72`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:92e9bf6e2cb26e6bb391c23ad47eb5bc9a3c46362f6bd799461f7300d5f1a597`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d418871041b5cdf3359e685c91f3c413789054652d0417751c89bb85f6f1b271`  
		Last Modified: Tue, 08 Dec 2026 22:12:30 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:49615f2b31be8cb18063c7115acaff8cea347b381d1a43955daa5c119d158bd2`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1257 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ab001ae4b2e338d547de319fad0ea999243948e39f97e362579300b2d104488`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:195e4cdb5295a343085ea5e43bdfa3502e49330e1db573eb43244fc36eb4cf2c`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1256 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2ed4b4c2a54e8c6217ea4a3a123b9824e9b52627838d741d4e8277c8e019bc1f`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 351.9 KB (351888 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:dd67eeeaeb84e6a3a406830eabed4e9f0a3179c707945561f950ef755ccc151c`  
		Last Modified: Tue, 08 Dec 2026 22:12:29 GMT  
		Size: 1.3 KB (1332 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `caddy:latest` - windows version 10.0.20348.6016; amd64

```console
$ docker pull caddy@sha256:e8f15b2318c0e58604e049b5bc510e584168d0c4779ab84df239b72ca73d16b9
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2280848210 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0575d01e147af4806e6beaa2e41f353075594da374dd2695135b8945f461ad07`
-	Default Command: `["caddy","run","--config","\/etc\/caddy\/Caddyfile","--adapter","caddyfile"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:10:39 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:29:16 GMT
RUN mkdir /config;     mkdir /data;     mkdir /etc/caddy;     mkdir /usr/share/caddy;     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/config/Caddyfile"         -OutFile "/etc/caddy/Caddyfile";     Invoke-WebRequest         -Uri "https://github.com/caddyserver/dist/raw/33ae08ff08d168572df2956ed14fbc4949880d94/welcome/index.html"         -OutFile "/usr/share/caddy/index.html"
# Tue, 08 Dec 2026 22:29:17 GMT
ENV CADDY_VERSION=v2.11.9
# Tue, 08 Dec 2026 22:29:26 GMT
RUN Invoke-WebRequest         -Uri "https://github.com/caddyserver/caddy/releases/download/v2.11.9/caddy_2.11.9_windows_amd64.zip"         -OutFile "/caddy.zip";     if (!(Get-FileHash -Path /caddy.zip -Algorithm SHA512).Hash.ToLower().Equals('98753d5d42650383d00619ac70917a217141f9e92314185bf6c1b8b439cfcfdf8393da0ebb4675c8cb3b23d29a19aabe99dc5aca64fa1bfc3a1ba22509b06871')) { exit 1; };     Expand-Archive -Path "/caddy.zip" -DestinationPath "/" -Force;     Remove-Item "/caddy.zip" -Force
# Tue, 08 Dec 2026 22:29:27 GMT
ENV XDG_CONFIG_HOME=c:/config
# Tue, 08 Dec 2026 22:29:27 GMT
ENV XDG_DATA_HOME=c:/data
# Tue, 08 Dec 2026 22:29:28 GMT
LABEL org.opencontainers.image.version=v2.11.9
# Tue, 08 Dec 2026 22:29:28 GMT
LABEL org.opencontainers.image.title=Caddy
# Tue, 08 Dec 2026 22:29:29 GMT
LABEL org.opencontainers.image.description=a powerful, enterprise-ready, open source web server with automatic HTTPS written in Go
# Tue, 08 Dec 2026 22:29:29 GMT
LABEL org.opencontainers.image.url=https://caddyserver.com
# Tue, 08 Dec 2026 22:29:30 GMT
LABEL org.opencontainers.image.documentation=https://caddyserver.com/docs
# Tue, 08 Dec 2026 22:29:31 GMT
LABEL org.opencontainers.image.vendor=Light Code Labs
# Tue, 08 Dec 2026 22:29:32 GMT
LABEL org.opencontainers.image.licenses=Apache-2.0
# Tue, 08 Dec 2026 22:29:33 GMT
LABEL org.opencontainers.image.source=https://github.com/caddyserver/caddy-docker
# Tue, 08 Dec 2026 22:29:34 GMT
EXPOSE 80
# Tue, 08 Dec 2026 22:29:35 GMT
EXPOSE 443
# Tue, 08 Dec 2026 22:29:35 GMT
EXPOSE 443/udp
# Tue, 08 Dec 2026 22:29:36 GMT
EXPOSE 2019
# Tue, 08 Dec 2026 22:29:41 GMT
RUN caddy version
# Tue, 08 Dec 2026 22:29:41 GMT
CMD ["caddy" "run" "--config" "/etc/caddy/Caddyfile" "--adapter" "caddyfile"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f284ca22099d03fd49df0e7a8a956508f5196331a52bbc879e0752f8840a3dfc`  
		Last Modified: Tue, 08 Dec 2026 22:13:10 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0f11ce1f9aff0cea738d8e87280c0b2109dfa0a93d63bbbe115e79ae3bb6fe6f`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 362.5 KB (362500 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b648d15ee059f934e955e264286252e1b00947254c171569b03bfb705edf9125`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9ed609c74ef990e45fb56416a57dfdc03817428201d5327b6b4aa8fa96510fa0`  
		Last Modified: Tue, 08 Dec 2026 22:29:53 GMT  
		Size: 18.8 MB (18842486 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:51bf5151f8578fecdb52850466f58ad9acf16bce4564a1f258e24fef982c93a5`  
		Last Modified: Tue, 08 Dec 2026 22:29:51 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:90e3b2d088996636cdf5dbc63c9ad69deec51eb5b63cb4d443f9d8314e4e6a8b`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:641c6a19e36370ad434191a2694618cfe3da74a1e2401f7b176c17af21a2639d`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:919ab782666160c7dc641e71121a7ba8d2782894e2ded9986fd07711253e096e`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:eb4f8e5c9bcdc3de6738ddc40dd1f02a300074c5485c9db950c76b748d451987`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3510edc1c59fb7deaae5d036890ab7d773409d20c851a370371eb0d747276b78`  
		Last Modified: Tue, 08 Dec 2026 22:29:49 GMT  
		Size: 1.3 KB (1322 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:8c5dd4aba0a3b8efb1cf6b14d5883f7a423c2f6cce73dc67a4c056dd05da6499`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f96fcdea49ffb51c29f7339d267803bc0ddf64a0a904c9269a4c45a071f6f0b`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1326 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:fbbb4a628338424b2e2fab3da37b86925e81f348155f85826b714ee490f5e7a0`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d19a569a889d1076425231d37fdee27ebd64fff3f468230174c7511e83d77322`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fe44d31265194411576302d0c1bcf20ccbd89ddba7b37d178d6a2e922d84137`  
		Last Modified: Tue, 08 Dec 2026 22:29:47 GMT  
		Size: 1.3 KB (1298 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:40852b95293437d58f51946e2b3f1938c46764608d7a2a97a616432da47a0a14`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1323 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:5a3fcbe4fa9ca2a9a75c5c716a0d4595e89a6c147d5aa98bf5950e1ddd15cbdf`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:46c3b9b7ab841cd50128574d7f41fec00fd503ccea15b6c7b618f6c5e05da196`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1317 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1395004c320896553893fb1e92e1c12d2e2bfb822c11940c4f29af4f2ec29fb3`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 342.9 KB (342881 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d2f0f2f6d924871d158b2f2326590d87ed5a3fd41a402343bb88cc398ebb5474`  
		Last Modified: Tue, 08 Dec 2026 22:29:46 GMT  
		Size: 1.3 KB (1339 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
