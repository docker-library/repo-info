## `docker:29-dind`

```console
$ docker pull docker@sha256:4dda1d83098d4c558ba4699e172b396c85b8c1f93e2f7bd8ad58ab266d902b34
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
$ docker pull docker@sha256:726af61591f25803f346bf425b929b3bba2a8210f5956bfa78a53e658762902f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.5 MB (115457504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:08876b63e69fd9e51d597cd0ad55f76aa4ad49460bee4e70935553734c9378d4`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:42:27 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:42:27 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:42:27 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:42:30 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:42:30 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:42:30 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:42:31 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:42:31 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:42:32 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:42:32 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:42:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:42:32 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:42:32 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:42:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:42:32 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:10:42 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:10:42 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:10:42 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:10:45 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:10:46 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:10:46 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:10:46 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:10:46 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:10:46 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:10:46 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:10:46 GMT
CMD []
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49839ed887724c58e64b9dc6bf615654a28cd8576fcd5ff59001b1e5784028b9`  
		Last Modified: Fri, 11 Dec 2026 00:42:39 GMT  
		Size: 8.6 MB (8559126 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3f9df26c44764226f63d812164a73f2de8af6a509f3495c97160309c94cccbd`  
		Last Modified: Fri, 11 Dec 2026 00:42:39 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4526bb1805f94269c37378d615550b8e00562c7db3a50f46fd988b40abe1686`  
		Last Modified: Fri, 11 Dec 2026 00:42:39 GMT  
		Size: 11.3 MB (11275941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc45478df7a45ba3facb3aebab87442b6fb4a630a3eba3498ecbbff403b4c322`  
		Last Modified: Fri, 11 Dec 2026 00:42:39 GMT  
		Size: 24.1 MB (24051291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:610257904c8efcf32afe8da2f0eeca9b98d234c367c4b3220013f592a98e6a52`  
		Last Modified: Fri, 11 Dec 2026 00:42:40 GMT  
		Size: 11.8 MB (11849689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45a42b3a0eb4d3ae2261354b9799698971c70f97c1d78cc26f03b761e36870db`  
		Last Modified: Fri, 11 Dec 2026 00:42:40 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:428d7f1655d3da3fb69175d122faab80c1194b72445bc7199b85ad4a95b8eae4`  
		Last Modified: Fri, 11 Dec 2026 00:42:41 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbc4dabc74a392b0463a1cc98a2b22fd89f524311f334e2c8d001afe36cf4c76`  
		Last Modified: Fri, 11 Dec 2026 00:42:41 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d54651f19f016151f7838d809bb1fbc45ec47dd31930cbe215d699415e6883a0`  
		Last Modified: Fri, 11 Dec 2026 01:10:55 GMT  
		Size: 1.5 MB (1504874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4389a357ce6b9360f7ad3b6bbe4a383577080404d71322f1431d393b8287bb87`  
		Last Modified: Fri, 11 Dec 2026 01:10:55 GMT  
		Size: 81.1 KB (81076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87cf77994fb673026ce3c15124c38ce0b24755779f952bd0e89c2a7bebb987fa`  
		Last Modified: Fri, 11 Dec 2026 01:10:55 GMT  
		Size: 1.0 KB (1015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8298f41a47f49323103d8068d40602b19c9fa267a0673eafca119a119792538`  
		Last Modified: Fri, 11 Dec 2026 01:10:57 GMT  
		Size: 54.3 MB (54257193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:988f682016306bc77e832a02cd55e25d58c4abce49dc6ea4a1e8d12c46b382ea`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 1.7 KB (1688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c95ccccc84ab72f2bc62b43a2efab265069af48d90272f667ad4645189eb6fd1`  
		Last Modified: Fri, 11 Dec 2026 01:10:56 GMT  
		Size: 3.4 KB (3367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:670559d85cb8e9d3ab8250c96df05293cc7ab5fc0160c400e2f786dd93fb302d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.3 KB (37334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61f033135c11409efef8d80c55256690d58d1aee4c11e1122d888c88ac88e203`

```dockerfile
```

-	Layers:
	-	`sha256:525b1c2812d45fbf54c726be7ed136b70309327c356be7e1e8448e1b7d17e2ac`  
		Last Modified: Fri, 11 Dec 2026 01:10:55 GMT  
		Size: 37.3 KB (37334 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind` - linux; arm variant v6

```console
$ docker pull docker@sha256:04159f27d02b40120ac778085dcc0bd5fdc6e4ae5000fa0fc510a596484f261e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.2 MB (109185200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81d8cf878847b47d58aaa0872d804ef3263b95c0111aaa23fe006d4728cf9583`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:30:02 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:30:02 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:30:02 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:30:06 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:30:06 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:30:06 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:30:08 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:30:08 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:30:10 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:30:10 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:30:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:30:10 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:30:10 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:30:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:10 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:10:49 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:10:50 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:10:50 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:10:53 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:10:54 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:10:54 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:10:54 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:10:54 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:10:54 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:10:54 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:10:54 GMT
CMD []
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53f41a6e7db0b133619d3a74913b2a0b58c8b66905f60c046bc5863770b97330`  
		Last Modified: Fri, 11 Dec 2026 00:30:17 GMT  
		Size: 8.5 MB (8483825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4f8519f7423ba709651e512c18c12f9b733ec6d122bb4bac2dc7938aec959e3`  
		Last Modified: Fri, 11 Dec 2026 00:30:16 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9acaabeb8c71e2936f03ec4372314b1abbe4555a64a2fbcfc49386482f88abf3`  
		Last Modified: Fri, 11 Dec 2026 00:30:17 GMT  
		Size: 10.7 MB (10695895 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca09f1a0cafeb04a51c5136cd177fa480789842f10a551926188ad3d26cc917f`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 22.7 MB (22652634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6ee4dd401448ab61072f8ab5efa0ed30341333d48bb1e8a711796989e3f13ea`  
		Last Modified: Fri, 11 Dec 2026 00:30:18 GMT  
		Size: 11.2 MB (11247173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:243c50614c2bf9c733296efa95c526610f27272ea03dcfbaaab3806499d14e7c`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 536.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98cfe2b8b2e81db447902bff6353f784c3832696933811c946fb7d2ac2e2cd07`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63f3f1533a71dfb2300391586891d14145233240ee5b008290055a11622d0d89`  
		Last Modified: Fri, 11 Dec 2026 00:30:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f4997d5460b85f62d90af19e98055f3963da195a40e0ac86e075c6215bac7a5`  
		Last Modified: Fri, 11 Dec 2026 01:11:03 GMT  
		Size: 1.5 MB (1503258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:676b6d2186df9d578d7c72bca5a64b482b3b5206870d7a4fad94b3f030fae93b`  
		Last Modified: Fri, 11 Dec 2026 01:11:02 GMT  
		Size: 79.8 KB (79792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fe8e662e914aa6300e7732431e34c6250290a803ea134162042b3dc94f5bc93`  
		Last Modified: Fri, 11 Dec 2026 01:11:02 GMT  
		Size: 1.0 KB (1017 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42720e915fb94c0594a4dcdb6f8bd96754422279e2f488ab46aa2b1a8611654e`  
		Last Modified: Fri, 11 Dec 2026 01:11:04 GMT  
		Size: 50.9 MB (50936184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f186978d0ae080acd1e46baa6ae65e2933f26ea1055b4b131fb5661cc7b97779`  
		Last Modified: Fri, 11 Dec 2026 01:11:04 GMT  
		Size: 1.7 KB (1690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60ea62ef24a1415b788a6f92128d921fa9dd7ce176f3fc82c7d448f104aedfa2`  
		Last Modified: Fri, 11 Dec 2026 01:11:04 GMT  
		Size: 3.4 KB (3369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:a1d61e4a7c73a87b3877125f0b2b5bba8aca9ab33f0eed1935a4407e9c1fe1ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.5 KB (37514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cc5f1515f496a6de549a87739d0868b47c3cc4d968d67de98a9576bc6930d52`

```dockerfile
```

-	Layers:
	-	`sha256:6ba09056180937d7f8648128305b7ca486e0b9a4317cd1e09efc0143799e9e26`  
		Last Modified: Fri, 11 Dec 2026 01:11:02 GMT  
		Size: 37.5 KB (37514 bytes)  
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
$ docker pull docker@sha256:628781168b04d29095cfa721ab303d826d2088687a60922daba5823bbe2317b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **106.6 MB (106624082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6140da437a6b53f11f5e7a332d581693447da6fe6ddf86feadc0e483fd145a2`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 00:39:43 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Fri, 11 Dec 2026 00:39:43 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Fri, 11 Dec 2026 00:39:43 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Fri, 11 Dec 2026 00:39:45 GMT
ENV DOCKER_VERSION=29.10.2
# Fri, 11 Dec 2026 00:39:45 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Fri, 11 Dec 2026 00:39:45 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Fri, 11 Dec 2026 00:39:46 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Fri, 11 Dec 2026 00:39:46 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Fri, 11 Dec 2026 00:39:47 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Fri, 11 Dec 2026 00:39:47 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Fri, 11 Dec 2026 00:39:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 00:39:47 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Fri, 11 Dec 2026 00:39:47 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Fri, 11 Dec 2026 00:39:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 00:39:47 GMT
CMD ["sh"]
# Fri, 11 Dec 2026 01:10:18 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Fri, 11 Dec 2026 01:10:19 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Fri, 11 Dec 2026 01:10:19 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Fri, 11 Dec 2026 01:10:22 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Fri, 11 Dec 2026 01:10:22 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Fri, 11 Dec 2026 01:10:22 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Fri, 11 Dec 2026 01:10:22 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 01:10:22 GMT
VOLUME [/var/lib/docker]
# Fri, 11 Dec 2026 01:10:22 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Fri, 11 Dec 2026 01:10:22 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Fri, 11 Dec 2026 01:10:22 GMT
CMD []
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:911ec462be6c037c028e970d38cd2f3bec067270156e60221f90f5de196a3018`  
		Last Modified: Fri, 11 Dec 2026 00:39:54 GMT  
		Size: 8.6 MB (8622757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ef476445a0f43a0f58a21f807e2bba1ff08901822cb7d4e9faf6517ab2d6cc4`  
		Last Modified: Fri, 11 Dec 2026 00:39:53 GMT  
		Size: 463.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fc94eda7deb4f91cbdc2859b19d13ceed9073cf58c1cb38d50225fe66e5291d`  
		Last Modified: Fri, 11 Dec 2026 00:39:54 GMT  
		Size: 10.2 MB (10180781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51e34f8c024b710ea0203cdf5b5ddd5c582e3fd8c15f4cde0b0b8096b5c08ff2`  
		Last Modified: Fri, 11 Dec 2026 00:39:54 GMT  
		Size: 21.7 MB (21735605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fa0c78eb920f85a6f354fb7f2f1b88bfdb473c3fdfc0b3f6edb82beb78b3851`  
		Last Modified: Fri, 11 Dec 2026 00:39:54 GMT  
		Size: 10.7 MB (10743868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7de7aa519ac3623b406b0b13e7d7f7c7c5785fa8a34560f43a210dec7ada2a89`  
		Last Modified: Fri, 11 Dec 2026 00:39:55 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e73108578ba94b3b3b9bf1cef295553a6e803514caddeaf3baee0d0aad30689`  
		Last Modified: Fri, 11 Dec 2026 00:39:55 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c7ef5342076f128289f7f3625ec91caa1dab820fd7a8bc12c2736a9d1cdca5a`  
		Last Modified: Fri, 11 Dec 2026 00:39:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af09e7987624295de9d568dc6decee3d0e8f90e4312bc945a83027e26936c4c6`  
		Last Modified: Fri, 11 Dec 2026 01:10:31 GMT  
		Size: 1.8 MB (1750448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1b4708623590597e6ca537008f425008bc7e6ca584b1990d2bc4316f7c94e1`  
		Last Modified: Fri, 11 Dec 2026 01:10:31 GMT  
		Size: 90.4 KB (90411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb29c6f09bd868bc9f83eeeaf10065f59a7c8aab57a52e12876d71437002324c`  
		Last Modified: Fri, 11 Dec 2026 01:10:31 GMT  
		Size: 1.0 KB (1018 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:397349eb82fee7853cb764c4c2655b21d236ccd08e7655ae0d61f73ce6dbda1e`  
		Last Modified: Fri, 11 Dec 2026 01:10:33 GMT  
		Size: 49.3 MB (49286654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f1bd1b31feebf3e845de27f2d476407f2bf0867ed8377ab7dde1edf9d31f58b`  
		Last Modified: Fri, 11 Dec 2026 01:10:32 GMT  
		Size: 1.7 KB (1689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f8111db56a8fa37dd2593e5be27863003e85f9d895629a3c1303fa5bc845178`  
		Last Modified: Fri, 11 Dec 2026 01:10:32 GMT  
		Size: 3.4 KB (3368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:7de061fee16e3139aeb9aa063c07ddb13b9b63b61d09bef24ac7e62286a5847d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.6 KB (37570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10c726e881bab0f173a7d6b8c4f96bf9e0310bd7df126b5740631bc1f2ecb00a`

```dockerfile
```

-	Layers:
	-	`sha256:c9db8aa4920ebb6e743d76bfb3a8e24e4a4962980d43ede3d86d76324feb8cb0`  
		Last Modified: Fri, 11 Dec 2026 01:10:31 GMT  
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
$ docker pull docker@sha256:103197d722bb6b9b2df9c993f190894a39a78533a6f4dcaadb238680e54ba6d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.7 MB (111727914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a784c4fd0335f21215e856da8a97f4c5466918654c72a19df20c990680d6895f`
-	Entrypoint: `["dockerd-entrypoint.sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 25 Nov 2026 17:38:36 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 25 Nov 2026 17:38:36 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 25 Nov 2026 17:38:37 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 25 Nov 2026 17:39:06 GMT
ENV DOCKER_VERSION=29.10.1
# Wed, 25 Nov 2026 17:39:06 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 25 Nov 2026 17:39:06 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 25 Nov 2026 17:39:17 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 25 Nov 2026 17:39:17 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.0
# Wed, 25 Nov 2026 17:39:25 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-x86_64'; 			sha256='b8840f5008c447f41fce0a57ae3adeab42c89b1eb6e6012524bcabbfb4ffbaf6'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-armv6'; 			sha256='c88658466ae9a4dadae64e6a4ec125202212bd460934537bd482bcd5e313f57b'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-armv7'; 			sha256='a7a79755648b975b66df08b4bfbe12b29f113d5dd8c7cd5b6b53b69efff2f422'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-aarch64'; 			sha256='1a9c918b2fb49b9c87f0018c64b5abd0d30715155e98dc939779fbaee6c414d3'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-ppc64le'; 			sha256='921437ba1fe9b5f7e3146c74c4d6c56673881741561c71bc23106b1e45886b1d'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-riscv64'; 			sha256='0af052a262dcf3a28214c7c86442046fc5e50b698e838d1904395d7a5333b142'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.0/docker-compose-linux-s390x'; 			sha256='444af1a82eb51edd4a2aa5b1a209724f2acd19644e488fbd8c1dc8fd7d477f97'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 25 Nov 2026 17:39:25 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 25 Nov 2026 17:39:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 17:39:25 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 25 Nov 2026 17:39:26 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 25 Nov 2026 17:39:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 25 Nov 2026 17:39:26 GMT
CMD ["sh"]
# Sun, 29 Nov 2026 05:26:56 GMT
RUN set -eux; 	apk add --no-cache 		ip6tables 		iptables 		openssl 		pigz 		shadow-uidmap 		xz 	; # buildkit
# Sun, 29 Nov 2026 05:27:00 GMT
RUN set -eux; 	apk add --no-cache iptables-legacy; 	mkdir -p /usr/local/sbin/.iptables-legacy; 	for f in 		iptables 		iptables-save 		iptables-restore 		ip6tables 		ip6tables-save 		ip6tables-restore 	; do 		b="$(command -v "${f/tables/tables-legacy}")"; 		"$b" --version; 		ln -svT "$b" "/usr/local/sbin/.iptables-legacy/$f"; 	done; 	export PATH="/usr/local/sbin/.iptables-legacy:$PATH"; 	iptables --version | grep legacy # buildkit
# Sun, 29 Nov 2026 05:27:01 GMT
RUN set -eux; 	addgroup -S dockremap; 	adduser -S -G dockremap dockremap; 	echo 'dockremap:165536:65536' >> /etc/subuid; 	echo 'dockremap:165536:65536' >> /etc/subgid # buildkit
# Sun, 29 Nov 2026 05:27:23 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.1.tgz'; 			sha256='061642059fa7f2ed9b2f04a327a951cff4249585cf04b2661c2a6539197c9962'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.1.tgz'; 			sha256='0a5d05059d3d82099a35ec7326120f4789f43b1b238ecc318242b178b986f09c'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.1.tgz'; 			sha256='64e904668b30def335d933d5318b6310927a90a68570073d81741af78e71b1fd'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.1.tgz'; 			sha256='a38c8a9ef6d17bce07499bfd3a3688542274769dc3b4f75c06ea2705fe65053e'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.1.tgz'; 			sha256='431f36bea426544239e95019e85a1d491b1b4817fd393fc5258fb2f000577791'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.1.tgz'; 			sha256='f30e9d9f642feaf4bc175d8c114f4b0bd4fa0032f2352ffbc1d3269592b9c6bf'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.1.tgz'; 			sha256='c161754580a9e74a8af85a78b9ee7c79a5971676c28113b88f117cafd8036728'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		--exclude 'docker/docker' 		--exclude 'docker/containerd' 	; 	rm docker.tgz; 		dockerd --version; 	ctr --version; 	runc --version # buildkit
# Sun, 29 Nov 2026 05:27:24 GMT
ENV DIND_COMMIT=8d9e3502aba39127e4d12196dae16d306f76993d
# Sun, 29 Nov 2026 05:27:24 GMT
RUN set -eux; 	wget -O /usr/local/bin/dind "https://raw.githubusercontent.com/moby/moby/${DIND_COMMIT}/hack/dind"; 	chmod +x /usr/local/bin/dind # buildkit
# Sun, 29 Nov 2026 05:27:24 GMT
COPY dockerd-entrypoint.sh /usr/local/bin/ # buildkit
# Sun, 29 Nov 2026 05:27:24 GMT
VOLUME [/var/lib/docker]
# Sun, 29 Nov 2026 05:27:24 GMT
EXPOSE map[2375/tcp:{} 2376/tcp:{}]
# Sun, 29 Nov 2026 05:27:24 GMT
ENTRYPOINT ["dockerd-entrypoint.sh"]
# Sun, 29 Nov 2026 05:27:24 GMT
CMD []
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:824aa8606c2dcb8fe44adf52ae8de8ff5beb1b97ad196fe16d27dfd2f95c8633`  
		Last Modified: Wed, 25 Nov 2026 17:40:29 GMT  
		Size: 8.3 MB (8315718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:638fccbc80020e795b02162b6f8bf89f4c4afea48cd062fee04c2857a913beab`  
		Last Modified: Wed, 25 Nov 2026 17:40:25 GMT  
		Size: 456.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f37dd586ac0847a2c562986dd79813379af80ed6f41d6c477e3c5c8dbc25a89d`  
		Last Modified: Wed, 25 Nov 2026 17:40:30 GMT  
		Size: 10.7 MB (10696503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c1d6bbc6b55b54a413a060ea12e25a7a375bc463ec66cca98428d719e20ca66`  
		Last Modified: Wed, 25 Nov 2026 17:40:34 GMT  
		Size: 22.7 MB (22734452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2854e760f8f6a1fb6526086b1e4171d32694a31491e3f72daba13bceaad81bba`  
		Last Modified: Wed, 25 Nov 2026 17:40:33 GMT  
		Size: 11.4 MB (11410666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7718fa7dc265b293cc0c97a296aa0ad3070ab009de2e4ea18a09b04fe13a3d76`  
		Last Modified: Wed, 25 Nov 2026 17:40:31 GMT  
		Size: 540.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea6242815d7d79ac73e2fce06048c08dfad72169bbe1e1ed62c73e7743e1f60c`  
		Last Modified: Wed, 25 Nov 2026 17:40:32 GMT  
		Size: 1.0 KB (1014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:278c21aa53908b0cb33379a3fded867a94d19f0325ed9b9067d703cb6c2c9da8`  
		Last Modified: Wed, 25 Nov 2026 17:40:33 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3175fe0131fdac883266ba1130f788ac9805edfdf5aeedf7ab74af87df1a6238`  
		Last Modified: Sun, 29 Nov 2026 05:28:42 GMT  
		Size: 3.8 MB (3787303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d132ce96b8d17170f34a020e40807ff6c6a341026fee1b58c96645d250761b72`  
		Last Modified: Sun, 29 Nov 2026 05:28:42 GMT  
		Size: 81.9 KB (81866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d98b42f4f6cbc175d7516e9cbc59370f4463cd8fcee319ba51f82a37ccc2a99d`  
		Last Modified: Sun, 29 Nov 2026 05:28:42 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e403b0cccc8b0a3cbfbf73479dd9e82b3e36241d8f870a349c132cd8a27c5014`  
		Last Modified: Sun, 29 Nov 2026 05:28:50 GMT  
		Size: 51.1 MB (51112565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7229063fe395f97af4a10f1fee52a877968839528472510b95b4910aed1769e9`  
		Last Modified: Sun, 29 Nov 2026 05:28:43 GMT  
		Size: 1.7 KB (1691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc695dcdfd166db32176925ba46f96206433a6c5f546b82ee0fe89526ba5148c`  
		Last Modified: Sun, 29 Nov 2026 05:28:43 GMT  
		Size: 3.4 KB (3371 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind` - unknown; unknown

```console
$ docker pull docker@sha256:9ba6bf2cab703beafb3089b847955692099cbc292f69c480a8f9847cdaee65d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.4 KB (37422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6651b4c94ec631086638a1964c7ca088cf8eb18b58c883f0480b0ceb60fa494e`

```dockerfile
```

-	Layers:
	-	`sha256:9e1a0c405c50b13d5118dfa41f3fd2b789b2dbe34680be1b1c9c08caa405032e`  
		Last Modified: Sun, 29 Nov 2026 05:28:41 GMT  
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
