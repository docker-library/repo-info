## `docker:29-dind`

```console
$ docker pull docker@sha256:d29f030233d47ad2b60f7853bbcb7a1ac9af90763a2b024f94795799d299ca13
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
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

### `docker:29-dind` - linux; amd64

```console
$ docker pull docker@sha256:d4d8c35cb1c8c6a6ca8e6d964ae88b30e6b47046eb433f2a86397702e056850c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.5 MB (115470171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9a06d592b06f8dc4883405a20f661d5785b92c652f9fc077f05001b24281e13`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:57 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 02:12:57 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 02:12:57 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 02:12:59 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 02:12:59 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 02:12:59 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 02:13:00 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 02:13:00 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 02:13:01 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 02:13:01 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 02:13:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:13:01 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 02:13:01 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 02:13:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:13:01 GMT
CMD ["sh"]
# Wed, 16 Dec 2026 03:15:10 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Wed, 16 Dec 2026 03:15:10 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Wed, 16 Dec 2026 03:15:11 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Wed, 16 Dec 2026 03:15:13 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Wed, 16 Dec 2026 03:15:14 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Wed, 16 Dec 2026 03:15:14 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Wed, 16 Dec 2026 03:15:14 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:15:14 GMT
VOLUME [/var/lib/docker]
# Wed, 16 Dec 2026 03:15:14 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Wed, 16 Dec 2026 03:15:14 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Wed, 16 Dec 2026 03:15:14 GMT
CMD []
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c41fb06268a90a057fddfa5ce39e666631c1412ade117818818623e61f26667`  
		Last Modified: Wed, 16 Dec 2026 02:13:08 GMT  
		Size: 8.6 MB (8568024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ace60afa32652585cbce02336959b37d238d481edc68035f749976a2c31fbc0`  
		Last Modified: Wed, 16 Dec 2026 02:13:07 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d93431a2b4dbcbe6c54ef8006e76c5f21fad9ac936aac5e230c04c9e0bc27b8b`  
		Last Modified: Wed, 16 Dec 2026 02:13:08 GMT  
		Size: 11.3 MB (11275947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3872be361f136e4c5457a456e0a0c04b5fdc2c010073cf16426778eb0ead1b10`  
		Last Modified: Wed, 16 Dec 2026 02:13:08 GMT  
		Size: 24.1 MB (24051285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b39c762daae8d2d24e341c0a8dad713463d7e65e1ec6890a7d76d45529f4045`  
		Last Modified: Wed, 16 Dec 2026 02:13:09 GMT  
		Size: 11.8 MB (11849681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c6bb1d036a36911c3f2d25ba112e4cd90ea1c9828027540b4924ae8d2fd6c5c`  
		Last Modified: Wed, 16 Dec 2026 02:13:09 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115fa98e1dbece30ea9f28bceb84ac3aab399feaee5104f3a42d4aca11b2bcaa`  
		Last Modified: Wed, 16 Dec 2026 02:13:09 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cea192cd8a993b49faae9ce21d3f2c7989dc42d14390a6aac216d7d3da6cb144`  
		Last Modified: Wed, 16 Dec 2026 02:13:10 GMT  
		Size: 112.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3146664cc9201c6d026640229697d22b87b699359a049a2f18f008fb262eb8e0`  
		Last Modified: Wed, 16 Dec 2026 03:15:23 GMT  
		Size: 1.5 MB (1504856 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2980db554ab3ae52aed99fc6b3ee81b9aa6a47dbcc12483b5a5f7ff5a68c29f3`  
		Last Modified: Wed, 16 Dec 2026 03:15:23 GMT  
		Size: 81.1 KB (81077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1436b17e8a7a09913323fde97b70167a091aa62ec9e2f0bd197171313d57cea`  
		Last Modified: Wed, 16 Dec 2026 03:15:23 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:652dd0ebdc664f724bf2de839d09137d0c6f25f503a8da8e4a5ee0d7c74e8bde`  
		Last Modified: Wed, 16 Dec 2026 03:15:25 GMT  
		Size: 54.3 MB (54257248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ab97f69495065b2ef9396aaee6d01f0a6b559483a702b9479475c1484f72533`  
		Last Modified: Wed, 16 Dec 2026 03:15:24 GMT  
		Size: 1.7 KB (1691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08b24bfea0009f18e0442c7ff39d6d7f5af26695d57b2c4a7918d741783e1770`  
		Last Modified: Wed, 16 Dec 2026 03:15:24 GMT  
		Size: 3.4 KB (3371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:59a5c7dfd138ffd1473fe3b1959b620cf98f078b205f16fa1e8af0018c7d9e57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.3 KB (37334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1177f68c325c6b7b4dc31ad524cb56b6114c1451045cea682fa6ed3eb72d015`

```dockerfile
```

-	Layers:
	-	`sha256:dc7c5ee224689ac52d8543e60f77069003811d76e2e04237f845a2f46b584665`  
		Last Modified: Wed, 16 Dec 2026 03:15:23 GMT  
		Size: 37.3 KB (37334 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm variant v6

```console
$ docker pull docker@sha256:fa00110451320104d719a31bf5006bd397ae3ddf185aee28f868c3a3211c2e35
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.2 MB (109192092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:294b52d522d422b2b2e247d8ecf2d69461b91da983bcdb61e40912d9ec6d65e1`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:03 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 02:12:03 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 02:12:03 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 02:12:08 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 02:12:08 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 02:12:08 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 02:12:11 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 02:12:11 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 02:12:13 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 02:12:13 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 02:12:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:13 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 02:12:13 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 02:12:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:13 GMT
CMD ["sh"]
# Wed, 16 Dec 2026 03:19:19 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Wed, 16 Dec 2026 03:19:19 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Wed, 16 Dec 2026 03:19:19 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Wed, 16 Dec 2026 03:19:23 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Wed, 16 Dec 2026 03:19:23 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Wed, 16 Dec 2026 03:19:23 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Wed, 16 Dec 2026 03:19:23 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:19:23 GMT
VOLUME [/var/lib/docker]
# Wed, 16 Dec 2026 03:19:23 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Wed, 16 Dec 2026 03:19:23 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Wed, 16 Dec 2026 03:19:23 GMT
CMD []
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2af393e1f0bd2fa5b316e671de8c2d9b842c8afdc8815f267dc3d87ea7a542a8`  
		Last Modified: Wed, 16 Dec 2026 02:12:20 GMT  
		Size: 8.5 MB (8489427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:062ef8094b50e632e3f40e7f6497c74bebae794d6cee004962f4a99b816c9ffb`  
		Last Modified: Wed, 16 Dec 2026 02:12:19 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b5c8eb22f674eac8ee85320035f9f78d9cd42019fe8b01858dcc2e106e09bca`  
		Last Modified: Wed, 16 Dec 2026 02:12:20 GMT  
		Size: 10.7 MB (10695903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7131643cb3409a13414ce21bf0d55b39416250402567544ccf61e59e0ad1aa7f`  
		Last Modified: Wed, 16 Dec 2026 02:12:20 GMT  
		Size: 22.7 MB (22652645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81259bddb4f5fa35ed652d90a11f09d42ca6a2fe1bf4d5137b4b9adba3c5f16c`  
		Last Modified: Wed, 16 Dec 2026 02:12:21 GMT  
		Size: 11.2 MB (11247194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23cc3ba4450798f49de37e790df62bca66f3cbb7782bea10a4b5b6d35863ff82`  
		Last Modified: Wed, 16 Dec 2026 02:12:21 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b8ce00cb071e954a6f2a7dc9a51c2a975409474ab36d016a9e7e01dcbaef8a0`  
		Last Modified: Wed, 16 Dec 2026 02:12:21 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbff0ad16f905996e44b5f2a1f684b6d7744d19f23889a79444fff19b38b768`  
		Last Modified: Wed, 16 Dec 2026 02:12:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b750873c3133d9ccb2a51ee1fdb066e0648c6967ed61936dddefef59dea45d`  
		Last Modified: Wed, 16 Dec 2026 03:19:33 GMT  
		Size: 1.5 MB (1503250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a5022cf5f65df5f51cda34bc842f54bd227650694593008bf2eb11f2bf330ac`  
		Last Modified: Wed, 16 Dec 2026 03:19:33 GMT  
		Size: 79.8 KB (79776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1550b65eaac106922e3684f6c59278b1fe1049e27324d2f0e5cdf9e25cc47aeb`  
		Last Modified: Wed, 16 Dec 2026 03:19:33 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84bfac222ceda604259abb1e4e28bbded9cb816b9bb7021c87da0eeae84211a8`  
		Last Modified: Wed, 16 Dec 2026 03:19:34 GMT  
		Size: 50.9 MB (50936223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0edac23303ac4d02a426c8b5e535168c32f08f0286438f129de03113eca16a9b`  
		Last Modified: Wed, 16 Dec 2026 03:19:34 GMT  
		Size: 1.7 KB (1690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9f8e707e415b3e65bfa53c65353c2b83d4c0a379592e0d160e7497cae7a3d91`  
		Last Modified: Wed, 16 Dec 2026 03:19:34 GMT  
		Size: 3.4 KB (3370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:e37683b9f1c6e303bb8134c2cb0557eaa6574de4446b5236cf7c82a3d62d8a1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.5 KB (37513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ea9f4c89b89a1ee6e4dda4fcb513152f4c0823dde41602ce261ce0519f53bd7`

```dockerfile
```

-	Layers:
	-	`sha256:245d50df016af8eb07d396ec96f3d608f9ac294ada8ac963659ca4461f1d3908`  
		Last Modified: Wed, 16 Dec 2026 03:19:32 GMT  
		Size: 37.5 KB (37513 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm variant v7

```console
$ docker pull docker@sha256:17a70676b2df80de8f48c5ce45fd2204a57dda12170084988f63457870d697ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.8 MB (107830922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b63808f9ee4ad610fa45a82c3a2a7ab8f6ae3c8661c1f8abe79f763325e7fa`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:30:03 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:30:03 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:30:03 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:30:06 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:30:06 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:30:06 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:30:10 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:30:10 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:30:12 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:30:12 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:30:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:30:12 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:30:12 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:30:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:12 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:10:08 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:10:09 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:10:09 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:10:13 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:10:13 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:10:13 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:10:13 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:10:13 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:10:13 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:10:13 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:10:13 GMT
CMD []
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f8118e468c84c415a5f4dd55812e1a089171e3123f35ec29d5ab37ed672f248`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 7.7 MB (7736978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ec8f9a0ff7ed619847653d3483c7fefd18b5b96f0d5ef5ea1285e490d84edda`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bcd1f7b7edac4d3a562c5dab48c788f3b906a2399e2dfd7e975adf8dd1a2615`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 10.7 MB (10685366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f91df0dfb777f17f1833263ec2d44e8b34da01e73239dc0eb7ffa2b339ed3a3`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 22.6 MB (22631750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55e5f31ac97ee38a89bdeb5a015e565466dfa0ba72f4d74b116fc677d946a0ce`  
		Last Modified: Fri, 11 Dec 2026 00:30:20 GMT  
		Size: 11.2 MB (11236655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3629d16324c6e209a3eed62c02206905c5be1085c7281c0d71dbf1b54051f1e`  
		Last Modified: Fri, 11 Dec 2026 00:30:20 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01257a6dca16249aa742c69a43f1c98ea3315966447769f704ecb7490f03a49d`  
		Last Modified: Fri, 11 Dec 2026 00:30:20 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48e3a8218bd2eb1f3c8b9a2a38fbd12dc7b1c5aec725a4bbff4584f7a6d65ec0`  
		Last Modified: Fri, 11 Dec 2026 00:30:21 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7fc05b41c4915a7c0c8835e1cf66848e1c97b42061ec1d45bb707c6a48efcf9`  
		Last Modified: Fri, 11 Dec 2026 01:10:22 GMT  
		Size: 1.4 MB (1390768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3212f190627b2470ec87c1e7341185c02df6e9ec9219735e3581d57326a4f8d7`  
		Last Modified: Fri, 11 Dec 2026 01:10:22 GMT  
		Size: 76.2 KB (76162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a49a763276173b9c8615f543931b2f940c5209d0b00fbd8b840135e51e4464aa`  
		Last Modified: Fri, 11 Dec 2026 01:10:22 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84f179b96d7e2c9bffc68236e1e99ff720a1e02555fa2e71092fa84a82449a76`  
		Last Modified: Fri, 11 Dec 2026 01:10:23 GMT  
		Size: 50.8 MB (50779493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01ff35ccfbdfe2061647028a1da04c1ff66e085f53eb4f2868ba97fd24d0620`  
		Last Modified: Fri, 11 Dec 2026 01:10:23 GMT  
		Size: 1.7 KB (1688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a96f33e233dbc8a9e6bb727944c99ef909c7389ff780bd5ed68613602d862dc`  
		Last Modified: Fri, 11 Dec 2026 01:10:23 GMT  
		Size: 3.4 KB (3369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:142a146d9ae9d0fcd354cf03f6b8e94a556a3e27b8800d79d6c2e51ee96ce978
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.5 KB (37513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff0233cdaef07b20765338a7d71acc3fe25046b4ce93b61ec6528dc33539dbe7`

```dockerfile
```

-	Layers:
	-	`sha256:fed7e342cb1d4a5db4f738ef7a9ce33bb467136792754e4dbb6bd335cc977e03`  
		Last Modified: Fri, 11 Dec 2026 01:10:22 GMT  
		Size: 37.5 KB (37513 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm64 variant v8

```console
$ docker pull docker@sha256:ecf921bd820a6edfee3770395c87f67160766a1c50caefd546e578e58c987da1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.6 MB (106638230 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:318e3a43b515b758b691fa9c37ea4f9c42db5fc3e205cf6caf33d1983cfb56a5`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:12:50 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 02:12:50 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 02:12:50 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 02:12:53 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 02:12:53 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 02:12:53 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 02:12:54 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 02:12:54 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 02:12:55 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 02:12:55 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 02:12:55 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:55 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 02:12:55 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 02:12:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:55 GMT
CMD ["sh"]
# Wed, 16 Dec 2026 03:42:41 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Wed, 16 Dec 2026 03:42:42 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Wed, 16 Dec 2026 03:42:42 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Wed, 16 Dec 2026 03:42:45 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Wed, 16 Dec 2026 03:42:45 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Wed, 16 Dec 2026 03:42:45 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Wed, 16 Dec 2026 03:42:45 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:42:45 GMT
VOLUME [/var/lib/docker]
# Wed, 16 Dec 2026 03:42:45 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Wed, 16 Dec 2026 03:42:45 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Wed, 16 Dec 2026 03:42:45 GMT
CMD []
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb246bfc1f1e1bad00eb5bd09ff327fdb9c811d2486cc25177ac1d119b082c47`  
		Last Modified: Wed, 16 Dec 2026 02:13:01 GMT  
		Size: 8.6 MB (8633028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e15e5bdd39795cf1b2a5f3328d8267e84a01a775cd721803df62454e8c9628`  
		Last Modified: Wed, 16 Dec 2026 02:13:01 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f4f989e572a241aa905034053f25c939d8c7b63d2674eff2db6ec2346ca642`  
		Last Modified: Wed, 16 Dec 2026 02:13:01 GMT  
		Size: 10.2 MB (10180785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cac19dbcc89b0a1dfc6c3e4db25a76c168a47801b951475365d9ef913a73eb45`  
		Last Modified: Wed, 16 Dec 2026 02:13:02 GMT  
		Size: 21.7 MB (21735591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1d21f869016f3c156aa86f317c5d5612713d727827aba42741d91b954109210`  
		Last Modified: Wed, 16 Dec 2026 02:13:03 GMT  
		Size: 10.7 MB (10743867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462ea10d341928150bce529aa3a8c4bd86459eb78ac41670daabb30a506ff319`  
		Last Modified: Wed, 16 Dec 2026 02:13:02 GMT  
		Size: 538.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85c023ba28e457b14aa4ecb5a43af0e20999e468c6444d98ff4568fac8cfae27`  
		Last Modified: Wed, 16 Dec 2026 02:13:03 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9a54f9a5868d301f3f9255185f599668c40118d6fa1fd87b215ab61721f0cf1`  
		Last Modified: Wed, 16 Dec 2026 02:13:03 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86487b1f531a24344731a9e1b42befa4183daab3f5357d5b005cc2f090b2755b`  
		Last Modified: Wed, 16 Dec 2026 03:42:54 GMT  
		Size: 1.8 MB (1750459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26a46b6564d4e91ef9419b358bfca095aab679536c32ca721e56bfcb40b31c0f`  
		Last Modified: Wed, 16 Dec 2026 03:42:53 GMT  
		Size: 90.4 KB (90405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:233f74472679cbf956c73b6398b0aba464a5efa6738ecad2c57d87084e0becd3`  
		Last Modified: Wed, 16 Dec 2026 03:42:54 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66328237303025f079aee998b0211a94e1db5cf8782c8bdb9b1c3fbad58e3785`  
		Last Modified: Wed, 16 Dec 2026 03:42:55 GMT  
		Size: 49.3 MB (49286651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69a6391c768f1933305661594b5af76f14ce0c2d4c920fd6a28d6873c91cd5aa`  
		Last Modified: Wed, 16 Dec 2026 03:42:55 GMT  
		Size: 1.7 KB (1688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec1ae939690a50702bcd90a88c276e360b57fc76cd0789ae0dc68ff0c5c101e`  
		Last Modified: Wed, 16 Dec 2026 03:42:55 GMT  
		Size: 3.4 KB (3366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:2834e94bc239db3c91b99c63f55bddb14afbabd63a47e36662585baacaace5e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.6 KB (37570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44a263bf630bd4ac8cefa7d63eecad02a4bce157f4edae6c6a20fa2c1e454fd4`

```dockerfile
```

-	Layers:
	-	`sha256:34022337da27e666bced958bc56113a3154f66aa1047b62ddd60d8dd887f3296`  
		Last Modified: Wed, 16 Dec 2026 03:42:53 GMT  
		Size: 37.6 KB (37570 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; ppc64le

```console
$ docker pull docker@sha256:0ba8bacfb3a8d5dc411ff4fe610fcfdaa920de15c3538666c9c33a65376121a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **107.4 MB (107445813 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb2e1bbcfb0ac55b1a3028ddb50a017602a91f81eefdc753bf3f2d72b50b3992`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:42:29 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:42:30 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:42:30 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:42:35 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:42:35 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:42:35 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:42:38 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:42:38 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:42:40 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:42:40 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:42:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:42:41 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:42:41 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:42:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:42:41 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:09:00 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:09:02 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:09:02 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:09:08 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:09:09 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:09:09 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:09:10 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:09:10 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:09:10 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:09:10 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:09:10 GMT
CMD []
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53cbb6d80ad49da74d013a033d89bebbbb7db39f6fad323d1bb9ce81474a8c00`  
		Last Modified: Fri, 11 Dec 2026 00:42:51 GMT  
		Size: 9.0 MB (9024098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffb40d16c42add3f34e0caf30874523573da6a43fe8cf5b31a2535cf04c4d628`  
		Last Modified: Fri, 11 Dec 2026 00:42:51 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a453b17e9ce1c529843e8e5bd79636bc92c136757451856cf9438a5e97fbda0`  
		Last Modified: Fri, 11 Dec 2026 00:42:51 GMT  
		Size: 10.2 MB (10214523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f06b3a07f9c7c403acdab89eca899bf3ff9512c7c074867f347aa2c22200c38`  
		Last Modified: Fri, 11 Dec 2026 00:42:52 GMT  
		Size: 21.8 MB (21776146 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2511d8f6737c0392d72c32343519719cbb9c0801a864148d2a30020ac1007033`  
		Last Modified: Fri, 11 Dec 2026 00:42:52 GMT  
		Size: 10.8 MB (10800230 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:326b5a23be46ff3f8c04771c29d740dce5de4e5b599eb481e6883156ae077f79`  
		Last Modified: Fri, 11 Dec 2026 00:42:53 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88ba5394470c704f15e145197c0b1b9aaf958ef8eb3be67ebd021fcb63fc141e`  
		Last Modified: Fri, 11 Dec 2026 00:42:53 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1ee30804672a576b24f356441526305d9d7fbbef9e2af120d77d07b261aef87`  
		Last Modified: Fri, 11 Dec 2026 00:42:53 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73f99952adbfa349cc616783ddcdf72615ac7bb4dc5d7d6debf3351602f9aef4`  
		Last Modified: Fri, 11 Dec 2026 01:09:26 GMT  
		Size: 1.8 MB (1846391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47befc76b75165e1b7beb0d2d9222d303a3b2b70189a54f5a11f50a54122fee7`  
		Last Modified: Fri, 11 Dec 2026 01:09:26 GMT  
		Size: 92.3 KB (92268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7637589fa43ffba18f61e01e99048332ed34d5cfee38a1f75110f06882aeae7b`  
		Last Modified: Fri, 11 Dec 2026 01:09:26 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9822ebf543dd63727a98bdd89d80bd18d53b8aca00af4d583b84185fdb4b648b`  
		Last Modified: Fri, 11 Dec 2026 01:09:27 GMT  
		Size: 49.8 MB (49846702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b24799a9cbf17d3f0c9bb754afb106b7764d9bcc48c139c2bd2dd24f0deca24`  
		Last Modified: Fri, 11 Dec 2026 01:09:27 GMT  
		Size: 1.7 KB (1688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3830679d94ced8d67603bc2c1720793cb2ec667f3bf1aad6a17c9d99ff393549`  
		Last Modified: Fri, 11 Dec 2026 01:09:27 GMT  
		Size: 3.4 KB (3370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:d9c654dd8a4d5cbe1dc3a6c682a1e9785922785c46b3ad5368c1cca32fc5a38b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.4 KB (37421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a0ce9b725332ade1512346b8f7b2e448ffcb1bdbb6bba75bd52bc4d5f4dada5`

```dockerfile
```

-	Layers:
	-	`sha256:02d55862caae9d5f1955209f5dd915f59d0620095966babc3770b3d1667773d9`  
		Last Modified: Fri, 11 Dec 2026 01:09:25 GMT  
		Size: 37.4 KB (37421 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; riscv64

```console
$ docker pull docker@sha256:758d0d2045f251cb3d1558309b07db6d9f94ca68a98b6c0e70e249e29f4fdb1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.8 MB (109842071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ce72cae5a02b13b3e61a742d3a8a7e740eeaf39e5ade047f2a743b36687614d`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 06:48:32 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Sat, 12 Dec 2026 06:48:32 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Sat, 12 Dec 2026 06:48:33 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Sat, 12 Dec 2026 06:48:55 GMT
ENV DOCKER_VERSION=29.10.2
# Sat, 12 Dec 2026 06:48:55 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Sat, 12 Dec 2026 06:48:55 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Sat, 12 Dec 2026 06:49:05 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Sat, 12 Dec 2026 06:49:05 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Sat, 12 Dec 2026 06:49:11 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Sat, 12 Dec 2026 06:49:11 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Sat, 12 Dec 2026 06:49:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 12 Dec 2026 06:49:12 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Sat, 12 Dec 2026 06:49:12 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Sat, 12 Dec 2026 06:49:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 12 Dec 2026 06:49:12 GMT
CMD ["sh"]
# Sun, 13 Dec 2026 20:05:52 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Sun, 13 Dec 2026 20:05:56 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Sun, 13 Dec 2026 20:05:56 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Sun, 13 Dec 2026 20:06:20 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Sun, 13 Dec 2026 20:06:20 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Sun, 13 Dec 2026 20:06:20 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Sun, 13 Dec 2026 20:06:21 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Sun, 13 Dec 2026 20:06:21 GMT
VOLUME [/var/lib/docker]
# Sun, 13 Dec 2026 20:06:21 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Sun, 13 Dec 2026 20:06:21 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Sun, 13 Dec 2026 20:06:21 GMT
CMD []
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34b7c09752caf05e30d4694335332a3939d5db1d30371da460ea7ae6c267dded`  
		Last Modified: Sat, 12 Dec 2026 06:49:59 GMT  
		Size: 8.7 MB (8730769 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30796c9ceabae42f35d4a962240fbc7a29282e209f206a62450a7fdf38acc6e0`  
		Last Modified: Sat, 12 Dec 2026 06:49:55 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a9aadd0cdc9415758c9c79da4ccd9c3f3b8e2745e89139f3d8521927b477089`  
		Last Modified: Sat, 12 Dec 2026 06:49:59 GMT  
		Size: 10.7 MB (10707443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:194f3d80baa5642eedb362308c4d3dd6877e64b833aa00995287db2f699bd1b5`  
		Last Modified: Sat, 12 Dec 2026 06:50:02 GMT  
		Size: 22.7 MB (22734451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8996baca087afb65b33ca895127554e1006f8796b38e214c22846636ee7e19c`  
		Last Modified: Sat, 12 Dec 2026 06:50:01 GMT  
		Size: 11.3 MB (11285484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a68ae502ebf51f2daaf2f696e510f68f58ab2c7816585dff2373739f68f69c7b`  
		Last Modified: Sat, 12 Dec 2026 06:50:01 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ee02f3c82b64c78be54e4766b52f407eda7eb5d6235a282d1451b80f793df0`  
		Last Modified: Sat, 12 Dec 2026 06:50:01 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e5dfa11d52e7ebc60e8114122810a49bac46ef42f92c29f62ab42c6eceee848`  
		Last Modified: Sat, 12 Dec 2026 06:50:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8770a807ec85338e358373cab0d40c866336416568371838ef7c48b933f54d2d`  
		Last Modified: Sun, 13 Dec 2026 20:07:37 GMT  
		Size: 1.5 MB (1540424 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d5d9696027cff64ce1e7741e1e7c52f89f3f23c42750d4bbb717b9dd7effdee`  
		Last Modified: Sun, 13 Dec 2026 20:07:37 GMT  
		Size: 81.9 KB (81908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36b4253134f42808cf279446e83133c53698f7568a9bb15c79dbae7a0520dfa8`  
		Last Modified: Sun, 13 Dec 2026 20:07:37 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3841b014ad2c7e568484357f22a9abe1df9290a66f6496b56b4ef8275ec43ff7`  
		Last Modified: Sun, 13 Dec 2026 20:07:46 GMT  
		Size: 51.2 MB (51157355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc537273dbedc78c3bf51e16d20db00437c91d642ebd6b1ca6cadec20ba99d61`  
		Last Modified: Sun, 13 Dec 2026 20:07:38 GMT  
		Size: 1.7 KB (1693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0812b85181baa4ddffab1d556337b8f78417c1be8dec79ea7b216f91d99be64c`  
		Last Modified: Sun, 13 Dec 2026 20:07:39 GMT  
		Size: 3.4 KB (3373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:119623efd3902435123443148fd39f13f84e24ad84e399b8b44d27c86d567f12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.4 KB (37422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f58a4626e0b30d4161b5b63c8780f7182049862fd57740f4e44d56db997ff8b`

```dockerfile
```

-	Layers:
	-	`sha256:33fb3680f8bec19d6f6474238ce7cd48f27f6a2dc1bb0b1a0792ea0ad9ac88f8`  
		Last Modified: Sun, 13 Dec 2026 20:07:37 GMT  
		Size: 37.4 KB (37422 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; s390x

```console
$ docker pull docker@sha256:630ca4ca1a082ef5647c39d293fb1552031e824d92f4afa1a3ac642fe2c882d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.0 MB (112042494 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4692ecbf4e6ee0ecc0dfd392f03ae2d5fd0640ef557f11507c19ebf13a927dec`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:55:57 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:55:57 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:55:57 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:56:02 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:56:02 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:56:02 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:56:03 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:56:03 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:56:04 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:56:04 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:56:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:56:05 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:56:05 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:56:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:56:05 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:09:14 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:09:14 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:09:14 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:09:20 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:09:20 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:09:20 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:09:20 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:09:20 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:09:20 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:09:20 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:09:20 GMT
CMD []
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1becd6877c64751c6990d7bb547f7e2131e32dfcbcdc89b8cd2498dcf6dae83b`  
		Last Modified: Fri, 11 Dec 2026 00:56:15 GMT  
		Size: 8.9 MB (8862634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:085df7dd470983720f89838bdffccfecae085357dde758f7762b2be8e58dddcb`  
		Last Modified: Fri, 11 Dec 2026 00:56:14 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ab77e7930a16fdac6c5db40935cd38ad9f46e0a703d979a5e1a032be4012f03`  
		Last Modified: Fri, 11 Dec 2026 00:56:15 GMT  
		Size: 10.9 MB (10885884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9dfd2a3b5bb150707bc8710479a71c363a94c69bed5f5b4614fb4d45cd04f59`  
		Last Modified: Fri, 11 Dec 2026 00:56:15 GMT  
		Size: 23.2 MB (23166810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e66ad8c4ea1b7bf441b02453fb8e7f327e3943c527321c1e8a076e8e1d458558`  
		Last Modified: Fri, 11 Dec 2026 00:56:16 GMT  
		Size: 11.5 MB (11461131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c06081f1593386f5fe8a5fc8b7c6708c17436ead76b39b26bb38036d8502ecaf`  
		Last Modified: Fri, 11 Dec 2026 00:56:16 GMT  
		Size: 538.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7bc231dfc2d96119fad1ce84d37f8415585df2e092580900e51916b3459616b`  
		Last Modified: Fri, 11 Dec 2026 00:56:16 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3a3ea804c3ba30a9e3af1f27a14b19fd8e0f27d2e66eafe4f0e02164eccc1cc`  
		Last Modified: Fri, 11 Dec 2026 00:56:16 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a8eb1dabe0710f51a5e16b666474a8dfbabc2c6f16e0c08226fd3a9a7a3a34f`  
		Last Modified: Fri, 11 Dec 2026 01:09:35 GMT  
		Size: 1.7 MB (1665791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e49cbaaacd511428b160f070810e37ed9301f46e9f5079a94199d82cef916180`  
		Last Modified: Fri, 11 Dec 2026 01:09:34 GMT  
		Size: 84.4 KB (84394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c50f928d0d6e972cd0cf01400cad23abb31927a8b0f8a516dd85dd1dd84d5d`  
		Last Modified: Fri, 11 Dec 2026 01:09:34 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87f1a1de081c58ea651d2ef85445e5d223e01dab5bb265b4d1a7c2adcd0737bc`  
		Last Modified: Fri, 11 Dec 2026 01:09:36 GMT  
		Size: 52.2 MB (52178209 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0bf94e8da09519af61d8081c2db5ec660fb22443f434aba7fa96a4a77229e57`  
		Last Modified: Fri, 11 Dec 2026 01:09:35 GMT  
		Size: 1.7 KB (1687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:381e156f26895938b04658b38d540425b702ac500030b0369ffcf7e75467f591`  
		Last Modified: Fri, 11 Dec 2026 01:09:35 GMT  
		Size: 3.4 KB (3366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:968fb8dbbc2deb96c22c585675fe33946a9ec04a562486d5fdd8b95609a6b7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.3 KB (37332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a7c3a91e86135ab543df1f66220622847bd7af45bfb8411c0c9a4ee46a432df`

```dockerfile
```

-	Layers:
	-	`sha256:36b77c372410d3dba91b4e3ebf334efba0b78755f2630069cae92c13608e8ec0`  
		Last Modified: Fri, 11 Dec 2026 01:09:34 GMT  
		Size: 37.3 KB (37332 bytes)  
		MIME: application/vnd.in-toto+json
