## `docker:29-dind-rootless`

```console
$ docker pull docker@sha256:e56c5ebc87cf108b571f65b11955793eeeda593c7ef40565e368a222c28f9ad9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `docker:29-dind-rootless` - linux; amd64

```console
$ docker pull docker@sha256:24fc2980cf7bff010d111b5afe9c96a0fc8c0aa8423c4b8f5b0369a0465ad8e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.0 MB (132030481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87a9d9b0b75957054c87a4ad5c1e09d0c5610c967a10376b7d8e2fa39032c3a7`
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
# Wed, 16 Dec 2026 04:24:23 GMT
RUN apk add --no-cache iproute2 fuse-overlayfs slirp4netns # buildkit
# Wed, 16 Dec 2026 04:24:23 GMT
RUN mkdir /run/user && chmod 1777 /run/user # buildkit
# Wed, 16 Dec 2026 04:24:23 GMT
RUN set -eux; 	adduser -h /home/rootless -g 'Rootless' -D -u 1000 rootless; 	echo 'rootless:100000:65536' >> /etc/subuid; 	echo 'rootless:100000:65536' >> /etc/subgid # buildkit
# Wed, 16 Dec 2026 04:24:23 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-rootless-extras-29.10.2.tgz'; 			sha256='6d5c1ca19b94d47a7fe07af0156fb1a228728880d2a45baaa013afa39bf2d200'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-rootless-extras-29.10.2.tgz'; 			sha256='9cdadfde2a77c27308ed06d0b610e9ddaf8b21449cb38f99f674020de91fc932'; 			;; 		*) echo >&2 "error: unsupported 'rootless.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'rootless.tgz' "$url"; 		tar --extract 		--file rootless.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		'docker-rootless-extras/rootlesskit' 	; 	rm rootless.tgz; 		rootlesskit --version # buildkit
# Wed, 16 Dec 2026 04:24:23 GMT
RUN set -eux; 	mkdir -p /home/rootless/.local/share/docker; 	chown -R rootless:rootless /home/rootless/.local/share/docker # buildkit
# Wed, 16 Dec 2026 04:24:23 GMT
VOLUME [/home/rootless/.local/share/docker]
# Wed, 16 Dec 2026 04:24:23 GMT
USER rootless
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
	-	`sha256:3b191974188a510152419fdef1f16f6143d78b3ba0a2cac18b95a8874ebbcabb`  
		Last Modified: Wed, 16 Dec 2026 04:24:29 GMT  
		Size: 3.7 MB (3653636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f51fa5f4b8280932c3108409f2dcab188f5db94d2d193fd612ecdf51b4b4dc`  
		Last Modified: Wed, 16 Dec 2026 04:24:28 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16f764d3a623bc3b2b5dfa5ae40136b6cb48f81e03b7ece71c9ed3391b122cfe`  
		Last Modified: Wed, 16 Dec 2026 04:24:28 GMT  
		Size: 1.0 KB (1044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0becb1481135eb86efb2a1390403f430ce7bc7e78de74d22f92088882130f179`  
		Last Modified: Wed, 16 Dec 2026 04:24:29 GMT  
		Size: 12.9 MB (12905327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9abb140db6af3b59b41f055552556b5fd0b20ec7d0abe5921a5515369fd88c7`  
		Last Modified: Wed, 16 Dec 2026 04:24:29 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind-rootless` - unknown; unknown

```console
$ docker pull docker@sha256:116f6cba9fcb948d04e51d788f264b5adca10875fec9bcc029584a2a30a9ec0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.0 KB (30962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b45eb33e39b343f9ca428c322eb5f3ce975a531307ba33d97f8b323b53bffa83`

```dockerfile
```

-	Layers:
	-	`sha256:a8e3579a6b1c99b7f0f50011db75efd0c4ad0d75df8c61423e55da92a30ee817`  
		Last Modified: Wed, 16 Dec 2026 04:24:28 GMT  
		Size: 31.0 KB (30962 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-dind-rootless` - linux; arm64 variant v8

```console
$ docker pull docker@sha256:f2facee8700fd9d5387a5fbd64c126bd161ce853ed28f110fa7bd67738466757
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.2 MB (122212006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87ed0a8813ae3e5b957878c81e1b3cb033f47b3e7f6256c2a0c6ef2490e850d2`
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
# Wed, 16 Dec 2026 04:47:08 GMT
RUN apk add --no-cache iproute2 fuse-overlayfs slirp4netns # buildkit
# Wed, 16 Dec 2026 04:47:08 GMT
RUN mkdir /run/user && chmod 1777 /run/user # buildkit
# Wed, 16 Dec 2026 04:47:08 GMT
RUN set -eux; 	adduser -h /home/rootless -g 'Rootless' -D -u 1000 rootless; 	echo 'rootless:100000:65536' >> /etc/subuid; 	echo 'rootless:100000:65536' >> /etc/subgid # buildkit
# Wed, 16 Dec 2026 04:47:08 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-rootless-extras-29.10.2.tgz'; 			sha256='6d5c1ca19b94d47a7fe07af0156fb1a228728880d2a45baaa013afa39bf2d200'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-rootless-extras-29.10.2.tgz'; 			sha256='9cdadfde2a77c27308ed06d0b610e9ddaf8b21449cb38f99f674020de91fc932'; 			;; 		*) echo >&2 "error: unsupported 'rootless.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'rootless.tgz' "$url"; 		tar --extract 		--file rootless.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		'docker-rootless-extras/rootlesskit' 	; 	rm rootless.tgz; 		rootlesskit --version # buildkit
# Wed, 16 Dec 2026 04:47:09 GMT
RUN set -eux; 	mkdir -p /home/rootless/.local/share/docker; 	chown -R rootless:rootless /home/rootless/.local/share/docker # buildkit
# Wed, 16 Dec 2026 04:47:09 GMT
VOLUME [/home/rootless/.local/share/docker]
# Wed, 16 Dec 2026 04:47:09 GMT
USER rootless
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
	-	`sha256:b22e45132a67d22b321d683988e51d593760163dc25263b50c2afc0f1373874b`  
		Last Modified: Wed, 16 Dec 2026 04:47:14 GMT  
		Size: 3.6 MB (3621762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b52db7791e978e32ab108a5fcd6fc61fa2128af66aa3853ce53ee4d3c61a2dd4`  
		Last Modified: Wed, 16 Dec 2026 04:47:14 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6747eb8426978def774b83329e5d220f51702edb310a9e7185bae8ba251f49e`  
		Last Modified: Wed, 16 Dec 2026 04:47:14 GMT  
		Size: 1.0 KB (1046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c93c62117e44a6b64f00947b5820e5a24da92b5bed443dde4b663c39321574a1`  
		Last Modified: Wed, 16 Dec 2026 04:47:14 GMT  
		Size: 12.0 MB (11950666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa93c23e5df37564ae286976b8a8ada94f97466633ba6c8281241d2d1b708d19`  
		Last Modified: Wed, 16 Dec 2026 04:47:15 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-dind-rootless` - unknown; unknown

```console
$ docker pull docker@sha256:d8fa138bc63fccce8a781b1fb5b7cb417301f33ab19ccc6c91c8949542939927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.1 KB (31126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b28729c89904b42bcbbe52b3e4114710dec82cb2bc50318f4dd71fd060ed058`

```dockerfile
```

-	Layers:
	-	`sha256:8c899fc4352f6674fdfe3022a76f997ded5d9cfa2a77a6a67790c4ffaef2714a`  
		Last Modified: Wed, 16 Dec 2026 04:47:13 GMT  
		Size: 31.1 KB (31126 bytes)  
		MIME: application/vnd.in-toto+json
