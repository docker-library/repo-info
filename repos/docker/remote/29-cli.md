## `docker:29-cli`

```console
$ docker pull docker@sha256:cc8dfc3346c62e18fef4a763004e6a4a09edbe23c2796b5a531bc416fea27439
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

### `docker:29-cli` - linux; amd64

```console
$ docker pull docker@sha256:61fb9836f5a6413aaf22ca93313c6084e1ce054a9ca65d199540a3e689ec3ace
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.6 MB (59620910 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28b18190dafad1fb25c2c5fc4a4c1fb645cab810a3e3c3da8f47fff5d326c614`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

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

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:677ea51055f5912c37d4170f7cc019c9e3bab3e39c57f1f8f218134d377afac9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.0 KB (40986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe25e9f6e1dd3f146a73cec39a0468f338bf4b3438a5825bb82185f1a582738a`

```dockerfile
```

-	Layers:
	-	`sha256:431df6ef3968b8ed8002eaf865ba1d242c72aabf8b99fac2c0b3d0726b878bf7`  
		Last Modified: Wed, 16 Dec 2026 02:13:07 GMT  
		Size: 41.0 KB (40986 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; arm variant v6

```console
$ docker pull docker@sha256:e77b459c6f9c5d3db7de6c135b571ecef205d33889f325b34e6c545077f2f13f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.7 MB (56666766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5642f4e09d4d6f84df0dae4da1965d5d952f0358c3f9c19b6c2a2d44d412b5b6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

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

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:3e15e42688494b59719fa4a493492722e7aabc2de0601bcca57fbc72cc0227c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.1 KB (41149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b27db09b3bbbea80dd89a6fe0a9853c1b0f6f5ad1b30176d89c4d4d1ee8c6610`

```dockerfile
```

-	Layers:
	-	`sha256:7ad7daa496da10c75ee0b38e26a087b35a3bfb63c481b27178310edd743f83e4`  
		Last Modified: Wed, 16 Dec 2026 02:12:19 GMT  
		Size: 41.1 KB (41149 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; arm variant v7

```console
$ docker pull docker@sha256:01258d200b29a6a851332772b6b28378d885aadf4c6003e35c210398c4bb6b31
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55579999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33d00827f782013204812645119f50aecdb2e1d778e812bcb254e2329cf1cf8e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:12 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 02:14:12 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 02:14:12 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 02:14:16 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 02:14:16 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 02:14:16 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 02:14:19 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 02:14:19 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 02:14:21 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 02:14:21 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 02:14:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:14:21 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 02:14:21 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 02:14:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:21 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abd1493ac65a4c3f49a8101aafc938e62598c1169b8470388fd3227747c9cf41`  
		Last Modified: Wed, 16 Dec 2026 02:14:27 GMT  
		Size: 7.7 MB (7737515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37679205df08b7df1fab1dac011feee7d488a17b4e43d709677c01456cac16ae`  
		Last Modified: Wed, 16 Dec 2026 02:14:27 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a87f482cca127d51e17c4d60724d9abd704b4da142e4efdced6c134e03fe0822`  
		Last Modified: Wed, 16 Dec 2026 02:14:28 GMT  
		Size: 10.7 MB (10685390 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:154e7d69a8946e0a484432d88da8986a86a38ac56b8010f031a7f20543043c44`  
		Last Modified: Wed, 16 Dec 2026 02:14:28 GMT  
		Size: 22.6 MB (22631751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9b71dd9fae848314a340f2a66793d35572685886dfe0b0ee816a770929f5cb6`  
		Last Modified: Wed, 16 Dec 2026 02:14:28 GMT  
		Size: 11.2 MB (11236661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a5420365b02f5632cbd01b88edfe88df512d1792fffd4ebb5cca2d20b20b09`  
		Last Modified: Wed, 16 Dec 2026 02:14:29 GMT  
		Size: 534.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0bc037e627c4ee0c80b6e62e4551f2f5504b6c28b69c96aba4aec4a0cf150b6`  
		Last Modified: Wed, 16 Dec 2026 02:14:30 GMT  
		Size: 1.0 KB (1008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9292e4a6cf2b0ff8243e43af4eeb3d300a1d0861792b1835cbf07c455fd25244`  
		Last Modified: Wed, 16 Dec 2026 02:14:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:493580091688a5e0e4d76aa83394abeaa248b0ef9eee9a00d09a8c279dc53d92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 KB (41152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf4ecccd244d32ef77e9b342bf8250ddc00855aae4ffc05e24071c18612d2f1b`

```dockerfile
```

-	Layers:
	-	`sha256:a3a1de65434440e7bc81eb052c5ea228fdcbf95e8a384f5671a80da96d8ae291`  
		Last Modified: Wed, 16 Dec 2026 02:14:27 GMT  
		Size: 41.2 KB (41152 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; arm64 variant v8

```console
$ docker pull docker@sha256:3c8d65257deab4adba29dace7f57337ba1b612410b9adbfc540213765b6b277d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55504644 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc4277898c9c7efa6775f00bb855cda7e2420cabe84938486c5be9a033b02344`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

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

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:d60bc52391e97358e6afda07ed1328e51d4c475a13ef6ea48bb2415fc80bcb47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.2 KB (41192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4e7766db1c9e262f4465b75728139b8c166dd81eabb1d3fd0e9902196d5cb63`

```dockerfile
```

-	Layers:
	-	`sha256:cc1c46480e41a40567f08617b1bec316c7744c02ed38eef2b5903017b3793949`  
		Last Modified: Wed, 16 Dec 2026 02:13:01 GMT  
		Size: 41.2 KB (41192 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; ppc64le

```console
$ docker pull docker@sha256:fc35e92bbaf560ecc039e3879899231bf6ffb3288f11cdaec3425ef72869f8d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.7 MB (55666476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:744a4dca7ffbb60cfef04f1ec76a1fbde55dc774c04c8d8c587d2d03d817876d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:23:13 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 02:23:14 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 02:23:14 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 02:23:20 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 02:23:20 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 02:23:20 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 02:23:24 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 02:23:24 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 02:23:26 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 02:23:27 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 02:23:27 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:23:27 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 02:23:27 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 02:23:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:23:27 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c51dfa788f257856cf4070ec7b386b0cc5ce6cbc1cc6d3f15444a6fe43a9aa7`  
		Last Modified: Wed, 16 Dec 2026 02:23:39 GMT  
		Size: 9.0 MB (9034811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3199326e9c03519c07f8cfa71c64be6d981ad42d09dbecb3ffedd495831495a`  
		Last Modified: Wed, 16 Dec 2026 02:23:38 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4ce6a704fd4902c4893a5388a12c1ec7ef86d9e26dc06b1b7b3dbb67bcbdffb`  
		Last Modified: Wed, 16 Dec 2026 02:23:39 GMT  
		Size: 10.2 MB (10214521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ec42b4ef8d159706a44ea88799189714a2c2f4246839b90a73d07b9fe601a27`  
		Last Modified: Wed, 16 Dec 2026 02:23:39 GMT  
		Size: 21.8 MB (21776168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bdab20806ed8b70870184e5ac460fb2536937026f199b12b4fbbc4caf2c5cc9`  
		Last Modified: Wed, 16 Dec 2026 02:23:40 GMT  
		Size: 10.8 MB (10800234 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d3a30f8b5dd4d5845fe667678227e8345e2658e4f4baf4c56e71e575d02cc8`  
		Last Modified: Wed, 16 Dec 2026 02:23:40 GMT  
		Size: 539.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65b55986f138c31a75feef4a991b35b970017bbadde4c65a74ce6bd386e08650`  
		Last Modified: Wed, 16 Dec 2026 02:23:40 GMT  
		Size: 1.0 KB (1013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a008ff0afab614eb8572c59858627c0f23ba137f66efb69674dcb7445cde15ca`  
		Last Modified: Wed, 16 Dec 2026 02:23:41 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:d79a92489b8cbcc26ee99aabe18a068233de2a043a13d40de8602effb9fff75e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.0 KB (41048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6439a028c3128eca0d42c723ad7f193c178bc65027775868f1aba2c34c2edf7`

```dockerfile
```

-	Layers:
	-	`sha256:c1445a52016a3ba225800c74922f43c864966ac8f8167d32ac2ed9bf7415763e`  
		Last Modified: Wed, 16 Dec 2026 02:23:38 GMT  
		Size: 41.0 KB (41048 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; riscv64

```console
$ docker pull docker@sha256:7caca897c592818faa6d32d51cb66aca436048b1da5f339520882fdc4bf2ddb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.1 MB (57063591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5dd72ff64be2a5e14c310eaaa058a7e08441c7f9acc82fea069d4e9bfd120cbc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 13:31:36 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 13:31:37 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 13:31:37 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 13:31:59 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 13:31:59 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 13:31:59 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 13:32:10 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 13:32:10 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 13:32:17 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 13:32:17 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 13:32:17 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 13:32:17 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 13:32:17 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 13:32:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 13:32:17 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3b2c3271dd35478708477c1dbea0c46043245d8e0582010b6c2c08a1e76b6db`  
		Last Modified: Wed, 16 Dec 2026 13:33:04 GMT  
		Size: 8.7 MB (8734789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:388a7699aba4ea32b9edbcaa73be41a053853c3f90926662e3924d7209254412`  
		Last Modified: Wed, 16 Dec 2026 13:33:00 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c87baa5966dad6b62b76eb2a856cc086877117a74c39dbaa672b96571ea8bae`  
		Last Modified: Wed, 16 Dec 2026 13:33:05 GMT  
		Size: 10.7 MB (10707443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a9e56adcd1673f37f2a90e320161ef4bfe2ba1159e9a44a769a40e22408d2`  
		Last Modified: Wed, 16 Dec 2026 13:33:08 GMT  
		Size: 22.7 MB (22734451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:802a6795c4a9abfae6ec689d5708875bfe33d40b97ff454ffd29cdc72d3799e6`  
		Last Modified: Wed, 16 Dec 2026 13:33:07 GMT  
		Size: 11.3 MB (11285490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6466ced9cd41bb622e665c8facb422950e0c825ac4e163a7447ae23674fabaf1`  
		Last Modified: Wed, 16 Dec 2026 13:33:06 GMT  
		Size: 542.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7f2a34f9c26e4264bd309c3554e205c50fc9aa40c4378d8d4638bdeeb1789e0`  
		Last Modified: Wed, 16 Dec 2026 13:33:07 GMT  
		Size: 1.0 KB (1012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aaeed3df3d104a7f9b13424f3f50ba16044dca00bf1760326dd48fad7cee397`  
		Last Modified: Wed, 16 Dec 2026 13:33:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:44685a743e49110606381ec5c5d9443baf0f81b5b86cdda2289fd88e2ec0095a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.0 KB (41048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ad816312d73c3f80c6e48e3c5da1ae6332c92f73a5bbf5a50c43946fcc1d041`

```dockerfile
```

-	Layers:
	-	`sha256:99c9160628a009e194ef0f52bb0144a5749ed12f6a376bbba9fde616f28b11ad`  
		Last Modified: Wed, 16 Dec 2026 13:33:00 GMT  
		Size: 41.0 KB (41048 bytes)  
		MIME: application/vnd.in-toto+json

### `docker:29-cli` - linux; s390x

```console
$ docker pull docker@sha256:ca882453cbe2e971de5ec7f01f5bb7893ed9e5ad20a180725f68c4796f6b15b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.1 MB (58121424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:891cdc009b786acbdd51d15878fad045f7e6ac0d326818c4c402d8f751b012d8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["sh"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:18:50 GMT
RUN apk add --no-cache 		ca-certificates 		openssh-client 		git # buildkit
# Wed, 16 Dec 2026 03:18:50 GMT
RUN [ -e /etc/nsswitch.conf ] && grep '^hosts: files dns' /etc/nsswitch.conf # buildkit
# Wed, 16 Dec 2026 03:18:50 GMT
RUN set -eux; 	addgroup -g 2375 -S docker # buildkit
# Wed, 16 Dec 2026 03:18:54 GMT
ENV DOCKER_VERSION=29.10.2
# Wed, 16 Dec 2026 03:18:54 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://download.docker.com/linux/static/stable/x86_64/docker-29.10.2.tgz'; 			sha256='6813af07af22b513006ef8c5a06ce9de8e19342274fdd300999ebd11ef5501d9'; 			;; 		'armhf') 			url='https://download.docker.com/linux/static/stable/armel/docker-29.10.2.tgz'; 			sha256='77f1e66698b68933c5202bfa2150f6f5303b655f1d8c8da83683dc8fccc3d662'; 			;; 		'armv7') 			url='https://download.docker.com/linux/static/stable/armhf/docker-29.10.2.tgz'; 			sha256='603a42fb2bd472ce862bef545405a16fc4474dffe81fe3554cfaa23a9183cd70'; 			;; 		'aarch64') 			url='https://download.docker.com/linux/static/stable/aarch64/docker-29.10.2.tgz'; 			sha256='99b00c61e432feedd1c723fb95c9d8b639e7d46948d527346764f467611d205f'; 			;; 		'ppc64le') 			url='https://download.docker.com/linux/static/stable/ppc64le/docker-29.10.2.tgz'; 			sha256='c54f7dde4a6e9cac31e0ebf3bf02e3d4082428a4b6e067b037084139be636b45'; 			;; 		'riscv64') 			url='https://download.docker.com/linux/static/stable/riscv64/docker-29.10.2.tgz'; 			sha256='6fc5fecbf1ecaca96985dc84f361ae58a52c971d56f8c2b3ac9418de599ea153'; 			;; 		's390x') 			url='https://download.docker.com/linux/static/stable/s390x/docker-29.10.2.tgz'; 			sha256='6d30c8c1c221a0deb305c6958b7356c4c692cceb5a505345fd7f5f7fb3fd400b'; 			;; 		*) echo >&2 "error: unsupported 'docker.tgz' architecture ($apkArch)"; exit 1 ;; 	esac; 		wget -O 'docker.tgz' "$url"; 	echo "$sha256 *"'docker.tgz' | sha256sum -c -; 		tar --extract 		--file docker.tgz 		--strip-components 1 		--directory /usr/local/bin/ 		--no-same-owner 		'docker/docker' 	; 	rm docker.tgz; 		docker --version # buildkit
# Wed, 16 Dec 2026 03:18:54 GMT
ENV DOCKER_BUILDX_VERSION=0.39.1
# Wed, 16 Dec 2026 03:18:56 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-amd64'; 			sha256='903090816da68f8bc1a2ff5346dd163a5adacfce4548d003c75df42cd47a9bf4'; 			;; 		'armhf') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v6'; 			sha256='3675402568ec1a5b96792d6bde9ebdafb9d29e9681b7ff747e97d54c2198a735'; 			;; 		'armv7') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm-v7'; 			sha256='e6c51234507ef11ea661a8f714412a5eb9abeba586da73dca82ad89410f03b13'; 			;; 		'aarch64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-arm64'; 			sha256='05c88e0f9152825e609a1cdb391faf14d5f94d23d071eaecb87bae69d98da8b8'; 			;; 		'ppc64le') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-ppc64le'; 			sha256='69713727c669ca87660c2197a5b97389cbad189120ee405f801986e8459ef83b'; 			;; 		'riscv64') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-riscv64'; 			sha256='b0af9b8cf5e8e244ea4049b4ca897c77a0b8b0d78c1b1cd7b8324d451de71ed8'; 			;; 		's390x') 			url='https://github.com/docker/buildx/releases/download/v0.39.1/buildx-v0.39.1.linux-s390x'; 			sha256='f611aa33cd5290ad1e2ca6d5357a06123541643698d729392d05a20d527e526e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-buildx' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-buildx' "$url"; 	echo "$sha256 *"'docker-buildx' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-buildx'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-buildx' "$plugin"; 	chmod +x "$plugin"; 		docker buildx version # buildkit
# Wed, 16 Dec 2026 03:18:56 GMT
ENV DOCKER_COMPOSE_VERSION=5.8.1
# Wed, 16 Dec 2026 03:18:57 GMT
RUN set -eux; 		apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		'x86_64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64'; 			sha256='cf2713394ca63900da5d00e0be12045634cea93a504e1ab2f2ae24eed7f2d359'; 			;; 		'armhf') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv6'; 			sha256='bcd23bb30aa1743fd88600b9536dd042395ec148aa19abb6752f91e93894a4a0'; 			;; 		'armv7') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-armv7'; 			sha256='33e4ffe998e3aee4bedeac7d1a4546c8937ecf9d87aa377860efd1591c19245f'; 			;; 		'aarch64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-aarch64'; 			sha256='e169103deb35aa6633a78eca0a2a0658275d573dd689a33c839c71badfa00cce'; 			;; 		'ppc64le') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-ppc64le'; 			sha256='fc16a478948229883ef48c46347dd34ccf5d27475744c42d39f3e08182dece8c'; 			;; 		'riscv64') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-riscv64'; 			sha256='6b1021a5d4676ec4bc039926c1bfb4489fa986b74f385cf7d0baf76f71b5d2e2'; 			;; 		's390x') 			url='https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-s390x'; 			sha256='79ae688c1275925fa8931a58912b7bd7c25953c0b7d0b2382b219f8e40d7b62e'; 			;; 		*) echo >&2 "warning: unsupported 'docker-compose' architecture ($apkArch); skipping"; exit 0 ;; 	esac; 		wget -O 'docker-compose' "$url"; 	echo "$sha256 *"'docker-compose' | sha256sum -c -; 		plugin='/usr/local/libexec/docker/cli-plugins/docker-compose'; 	mkdir -p "$(dirname "$plugin")"; 	mv -vT 'docker-compose' "$plugin"; 	chmod +x "$plugin"; 		ln -sv "$plugin" /usr/local/bin/; 	docker-compose --version; 	docker compose version # buildkit
# Wed, 16 Dec 2026 03:18:57 GMT
COPY modprobe.sh /usr/local/bin/modprobe # buildkit
# Wed, 16 Dec 2026 03:18:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:18:57 GMT
ENV DOCKER_TLS_CERTDIR=/certs
# Wed, 16 Dec 2026 03:18:57 GMT
RUN mkdir /certs /certs/client && chmod 1777 /certs /certs/client # buildkit
# Wed, 16 Dec 2026 03:18:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:18:57 GMT
CMD ["sh"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:710ab26e44c874c6d6077975dbc75a8c70b530d1e5b5c8dace2e28ed5c540eb0`  
		Last Modified: Wed, 16 Dec 2026 03:19:08 GMT  
		Size: 8.9 MB (8872387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff70f7ad53746e0590d42ff77ceca684671cb0c7794529a793126086a17b6837`  
		Last Modified: Wed, 16 Dec 2026 03:19:07 GMT  
		Size: 464.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad08fff4d670fdc2226743d01ae389aec7603499c7ea82242031d6ad087c3f3f`  
		Last Modified: Wed, 16 Dec 2026 03:19:08 GMT  
		Size: 10.9 MB (10885882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91b5564d3f68c29b9b41ebadf28915a9fa440862e42732dcb530b60e11882a2b`  
		Last Modified: Wed, 16 Dec 2026 03:19:08 GMT  
		Size: 23.2 MB (23166819 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ac2d5b96562246ebed7654efb5cc60dab24e53a4b3c63599b9a33b3255162ee`  
		Last Modified: Wed, 16 Dec 2026 03:19:09 GMT  
		Size: 11.5 MB (11461130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18801bac430ab76bc06c91c60f099bbab08d8278de275d22242190faf228d84a`  
		Last Modified: Wed, 16 Dec 2026 03:19:09 GMT  
		Size: 537.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4ecd2740bd1c76ac257d60bf3d804d41aa667db0d67ed9d7d7dec0fe9461a`  
		Last Modified: Wed, 16 Dec 2026 03:19:09 GMT  
		Size: 1.0 KB (1011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbcae0f1fe3380a9b7240096008dc3e41cf3fcb1888719c2f92a93f08857e0f5`  
		Last Modified: Wed, 16 Dec 2026 03:19:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `docker:29-cli` - unknown; unknown

```console
$ docker pull docker@sha256:0a488604ca192b77c210a03a557c6af90f3700d5ecb9a37f670c53442c9ee89f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.0 KB (40986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45b75429e507b1e61b3e2d64df40226f29ca675fead4991370a87a795b3c1f8f`

```dockerfile
```

-	Layers:
	-	`sha256:5cee42bd115082f5b18133671ded4ae279a29e754cd1dd30f3ff759877b54413`  
		Last Modified: Wed, 16 Dec 2026 03:19:07 GMT  
		Size: 41.0 KB (40986 bytes)  
		MIME: application/vnd.in-toto+json
